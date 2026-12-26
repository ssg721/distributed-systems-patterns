# Why consensus?

A single Postgres instance is a single point of failure. If the process crashes, writes stop. If the disk dies, data is gone. To survive hardware failures, we need **multiple copies of the same data on different machines**.

- **Sharding** splits data across machines (e.g., users A–M on one node, N–Z on another). That helps with capacity and throughput, not fault tolerance: if shard 7 dies, everyone on shard 7 is unavailable.
- **Replication** stores copies of the *same* data on multiple machines. That is what survives a node failure.

Production databases do both: shard for scale, then replicate each shard. This page focuses on replication—how multiple copies of the same data stay in agreement.

Suppose User A sends ₹100 to User B, backed by Postgres. The requirement is straightforward: **any transfer we confirm to the client is never lost and never applied twice, even when machines crash, freeze, or drop packets.**

---

## Attempt 1: Write to every replica, undo on failure

Run three Postgres instances: DB1, DB2, and DB3. On each transfer, the app server commits to all three. If all three succeed, return OK. If any fails, roll back the others. Add a circuit breaker so a dead node doesn't stall requests indefinitely.

Now trace a partial failure: DB1 commits, DB2 commits, DB3 times out. The app server tries to roll back DB1 and DB2.

```mermaid
sequenceDiagram
    participant App as App server
    participant DB1
    participant DB2
    participant DB3
    App->>DB1: COMMIT transfer
    DB1-->>App: OK
    App->>DB2: COMMIT transfer
    DB2-->>App: OK
    App->>DB3: COMMIT transfer
    Note over App,DB3: no reply, timeout
    Note over DB1,DB2: already committed, "rollback" is now a new undo transaction
    Note over DB3: committed or not? nobody knows
```

### Why it fails

- **You can't roll back a committed transaction.** DB1 and DB2 already committed. Undo means issuing a *new* compensating transaction. Between the commit and the undo, other readers can observe the transferred funds, and the compensating transaction itself can fail.
- **A timeout is ambiguous.** DB3 might never have received the request, might have crashed before committing, might have committed and crashed before replying, or might simply be slow. From the app server's perspective, those are indistinguishable. If DB3 actually committed, undoing DB1 and DB2 leaves the replicas permanently diverged.
- **The coordinator can crash.** If the app server dies after DB1 commits and before contacting DB2, nothing records that the operation is half-finished.
- **Availability drops.** Requiring *all* replicas means any single failure halts writes—three nodes are now less available than one. Skipping the unreachable DB3 via a circuit breaker creates a lagging replica with no clear reconciliation path.

**Takeaways:** Requiring every replica hurts availability without guaranteeing agreement. A timeout means *"unknown"*, not *"failed"*.

This resembles **two-phase commit (2PC)**, which adds a `prepare` phase so all participants promise they can commit before anyone does. That eliminates half-committed states, but 2PC still requires every participant to be reachable and blocks if the coordinator dies mid-protocol. See [Comparison with 2PC](#comparison-with-2pc) below.

---

## Attempt 2: Primary, standby, and an external kill switch

Instead of writing to three databases from the app server, use standard primary–standby replication: one **primary** handles all writes and streams changes to a **standby**. One writer guarantees a single order of writes. If the primary fails, promote the standby.

To stop the old primary from accepting writes after failover, add a kill switch:

- the new primary sends the old one a stop message;
- the old primary periodically checks a flag in shared storage;
- the load balancer (NLB) drops the old primary from its target pool.

Now trace a long pause: the primary is mid-way through transfer #1 when it hits a 30-second stop-the-world GC pause. Heartbeats stop. The standby concludes the primary is dead and promotes itself. NLB health checks fail and shift traffic to the new primary.

Then the old primary wakes up. It resumes mid-request, writes transfer #1 to its local disk, and replies OK to the client. The new primary never saw transfer #1.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Old primary
    participant S as Standby
    participant LB as NLB
    C->>P: transfer 1 (request in flight)
    Note over P: GC pause, frozen for 30 s
    S->>P: heartbeat?
    Note over S: no answer, "primary is dead"
    S->>S: promote myself
    LB->>S: health check fails on P, route traffic to S
    Note over P: wakes up mid-request
    P->>P: write transfer 1 to local disk
    P-->>C: "done"
    Note over S: never saw transfer 1
```

### Why it fails

- **You can't distinguish dead from slow.** A missed heartbeat looks the same whether the primary crashed, paused, or suffered a partition between itself and the standby. In the partition case, both nodes actively serve writes—classic **split brain**.
- **Every external kill switch races the paused node.**
  - *Stop message:* the standby promoted itself precisely because it couldn't reach the primary. If the stop message *does* arrive, the primary wasn't unreachable after all.
  - *Flag in shared storage:* writes slip through between checks, and keeping the flag itself replicated and consistent just recreates the original problem.
  - *Load balancer:* health checks lag by seconds, in-flight requests are already inside the old primary, and once the paused node recovers it passes health checks and rejoins the pool. An NLB tries to stop routing to unhealthy targets; it never guarantees mutual exclusion.
- **A paused process won't re-check its status on wakeup.** It simply finishes the instruction it was executing.
- **Two nodes can't give you both safety and availability.** With asynchronous replication, failover can drop acknowledged writes. With synchronous replication to one standby, a standby outage blocks all writes.

**Takeaways:** A node cannot know on its own that it has been replaced. Blocking traffic *before* it reaches a stale leader always leaves a race window. Leadership has to be decided by something fault-tolerant—and enforced where writes land.

---

## Attempt 3: Offload durability to a shared log

Make the app servers stateless. Every transfer is appended to a **write-ahead log (WAL)** on a distributed file system that "guarantees durability and availability". Once an entry is in the log, it's considered committed, and Postgres simply replays it. Use that same storage to coordinate leadership.

Now suppose two stateless app servers receive concurrent transfers for Account A, which holds ₹100: Server X gets "A → B (₹100)" and Server Y gets "A → C (₹100)". Both append to the shared log at the same time.

### Why it fails

A distributed file system is just another cluster of machines with disks, facing the exact same questions:

- **When is an append durable?** On one replica (single point of failure) or all replicas (Attempt 1 again)?
- **In what order?** X and Y append concurrently; every node in the storage layer must agree on which entry is first, or balances diverge.
- **What happens during a partition?** Keep accepting writes and reconcile later, or halt?

Using the storage layer to elect a leader is circular—the storage layer needs its own consensus on ordering.

**Takeaways:** Pushing coordination into another box ("use a reliable distributed X") doesn't solve the problem; it just relocates it. Eventually, some group of machines has to agree on its own.

---

## Building the solution, one rule at a time

What's missing is **a small group of nodes that can agree on a single ordered log, tolerate failures, and never lose a committed entry**. Each rule below closes one of the failure modes from Attempts 1–3.

---

## Rule 1: Commit once a majority stores the entry

With three log nodes, waiting for all three breaks on one crash (Attempt 1), and trusting one loses data (Attempt 2). The middle ground is a **majority**: an entry is committed once 2 of 3 nodes store it.

Any two groups of 2 out of 3—`{1, 2}` and `{2, 3}`, or `{1, 3}` and `{1, 2}`—share at least one node. **Any two majorities overlap.** If entry #42 was written to a majority and some node later fails, any surviving majority still contains at least one node holding #42.

- For `n` nodes, a majority is `floor(n/2) + 1`.
- Surviving `f` crash failures requires `2f + 1` nodes (3 survives 1; 5 survives 2).
- Adding a 4th node buys no extra fault tolerance over 3—the majority jumps from 2 to 3, so both still tolerate only 1 failure.
- Tradeoff: if a majority is unreachable, writes stop. For financial state, halting beats diverging.

---

## Rule 2: Elect a leader by majority vote, with numbered terms

Attempt 3 showed why multiple uncoordinated writers can't safely order a log. So we designate one leader—and instead of relying on an external kill switch, the nodes elect it themselves:

1. The leader sends periodic heartbeats. If a follower hears nothing within a randomized timeout (say, 150–300 ms), it assumes the leader failed.
2. That follower becomes a **candidate**, increments the election number (the **term**), votes for itself, and requests votes from peers.
3. Each node casts **at most one vote per term**, persisted to disk so a restart can't cause a double vote.
4. A candidate with a majority wins. Because majorities overlap and no node votes twice in a term, **at most one leader can be elected per term**.
5. Randomized timeouts break split-vote ties quickly on the next round.

### Preventing stale candidates from winning

Suppose Node 1 leads, replicates entry #42 to Node 2 (so #42 is committed and acknowledged to the client), and then dies permanently. Node 3 never received #42.

If Node 3 wins the next election, its log becomes authoritative and #42 vanishes. Add one voting rule: **reject vote requests from any candidate whose log is less up-to-date than yours.**

```mermaid
sequenceDiagram
    participant N2 as Node 2 (has entry 42)
    participant N3 as Node 3 (missing entry 42)
    Note over N2,N3: Node 1, the old leader, is dead
    N3->>N2: vote for me in term 6? my last entry is 41
    N2-->>N3: no, my log is ahead of yours
    Note over N3: 1 vote of 3, not a majority
    N2->>N3: vote for me in term 7? my last entry is 42
    N3-->>N2: yes
    Note over N2: 2 votes of 3, leader for term 7, entry 42 survives
```

Majority overlap guarantees that any winning majority includes at least one voter holding every committed entry. The up-to-date rule ensures that voter blocks any candidate missing it.

### What elections still don't prevent

Election rules don't stop a paused node from waking up and *thinking* it's still leader. They guarantee **at most one leader per term**, not **at most one node believing it leads at any instant**. The next rules make a stale leader harmless.

---

## Rule 3: The log is the source of truth; the database replays it

The leader appends each incoming transfer to its log and replicates it. Once a majority stores the entry, it is committed. Every replica then **applies** committed entries to its database **in strict log order**, and the leader responds to the client after applying.

Revisit the concurrent double-spend from Attempt 3. Account A has ₹100, and the log holds:

- `#42`: A sends ₹100 to B
- `#43`: A sends ₹100 to C

Both entries are committed. Every replica applies `#42` (A drops to ₹0), then applies `#43`, sees insufficient funds, and rejects it. Because every node processes the exact same sequence with identical logic, they all agree on the outcome without extra coordination.

Two requirements follow:

- **Application must be deterministic.** Timeouts, wall-clock timestamps, or random numbers can't be computed during replay—the leader resolves them *before* appending to the log.
- **Committed entries are never removed or mutated.** The log records *commands*, not outcomes (`#43` stays in the log even though it was rejected). Old prefixes can be compacted into snapshots, never rewritten. Uncommitted entries from a deposed leader can be overwritten because no client was told they succeeded.

---

## Rule 4: Make apply idempotent with a sequence number

If a node commits `#42` to Postgres and crashes before recording that `#42` was applied, the next leader replays `#42` and A pays twice. The root cause is updating two separate places—Postgres and an external "applied" flag—without atomicity.

Store the watermark **inside the same Postgres transaction** as the balance update. Because the log is strictly ordered, a single integer suffices:

```sql
CREATE TABLE apply_state (
  id           int PRIMARY KEY,   -- always 1
  last_applied bigint NOT NULL
);
```

Start applying `#42` with a compare-and-set:

```sql
UPDATE apply_state SET last_applied = 42
 WHERE id = 1 AND last_applied = 41;
```

If 0 rows update, `#42` was already applied or is out of order—roll back and return "already applied". On failover, a new leader reads `last_applied` and replays everything after it.

### Statement order matters

In Postgres under `READ COMMITTED`, two transactions updating the *same row* serialize on that row's lock; once the first commits, the second re-evaluates its `WHERE` clause against the new row value.

If you update balances first and check `apply_state` last, two concurrent appliers can both execute `balance - 100` before the second one's guard returns 0 rows. Put the `apply_state` update **first**: the second transaction blocks on row `id = 1`, sees `last_applied = 42`, matches 0 rows, and rolls back before touching any account balance.

---

## Rule 5: Fence stale leaders at the storage layer

Rules 1–4 protect the log and idempotent replay, but Postgres itself sits outside the consensus group. A paused leader that wakes up can still send writes straight to Postgres.

Storing the current leader's **node name** in the database isn't enough:

> X leads in term 5 and freezes. Y wins term 6 and writes `"Y"`. Y crashes. X wins term 7 and writes `"X"`. Then X's paused process from term 5 wakes up and sends its stale write, tagged `"X"`.

The name matches, so the write succeeds. The node identity didn't change; the **term** did.

### Using the term as a fencing token

Attach the writer's term to every Postgres write. Postgres stores the highest term seen and:

- **accepts** writes with `term >= stored_term` (advancing `stored_term` if higher);
- **rejects** writes with `term < stored_term`.

This single check handles:

- paused leaders from older terms (`5 < 7` → rejected);
- reordered network packets (`6 < 7` → rejected);
- leader handoff without a separate notification step (the new leader's first write advances the term).

```mermaid
sequenceDiagram
    participant Xold as X, term 5 (frozen)
    participant Y as Y, term 6
    participant Xnew as X again, term 7
    participant PG as Postgres
    Y->>PG: apply entry 50 with term 6
    PG-->>Y: OK, highest term is now 6
    Xnew->>PG: apply entry 51 with term 7
    PG-->>Xnew: OK, highest term is now 7
    Note over Xold: wakes up
    Xold->>PG: apply entry 50 with term 5
    PG-->>Xold: rejected, 5 is older than 7
```

### Combined apply transaction

```sql
ALTER TABLE apply_state ADD COLUMN term bigint NOT NULL DEFAULT 0;
```

A leader in term 9 applies entry `#42`:

```sql
BEGIN;

-- 1. Guard first: claim entry 42 for term 9.
UPDATE apply_state
   SET last_applied = 42,
       term         = 9
 WHERE id = 1
   AND last_applied = 41   -- must be the very next entry
   AND term <= 9;          -- reject stale leaders
-- 0 rows updated → ROLLBACK (duplicate, out of order, or stale term).

-- 2. Apply the entry.
UPDATE accounts SET balance = balance - 100
 WHERE id = 'A' AND balance >= 100;
-- 1 row updated → credit B:
UPDATE accounts SET balance = balance + 100 WHERE id = 'B';
-- 0 rows updated → insufficient funds; skip the credit but still COMMIT the guard.

COMMIT;
```

One window remains: until the new leader's first write reaches Postgres, `stored_term` still holds the old term, so the old leader could still submit writes. For *already committed* entries, Rule 4 makes that harmless. It only becomes dangerous if the old leader can still append *new* entries to the log.

---

## Rule 6: Fence the log as well

Apply the same term check to every log append. Each append carries the leader's term; any follower that has already seen a higher term rejects the append and replies with its newer term, causing the stale leader to step down.

Because a majority has already moved to the newer term, a stale leader can never replicate a new entry to a majority and therefore can never commit it. The new leader overwrites any uncommitted leftovers on minority followers.

The term now guards both boundaries: stale appends are rejected by the log, and stale applies are rejected by Postgres.

---

## Splitting safety and liveness

Distributed protocols separate two distinct guarantees:

- **Safety:** nothing wrong ever happens (no lost committed writes, no divergent logs, no double-applied transfers).
- **Liveness:** progress eventually happens (after a failure, the cluster recovers and continues serving transfers).

Trying to make leader election itself guarantee safety requires a perfect election—impossible when nodes can pause indefinitely. Instead:

> **Elections provide liveness** (someone is always trying to make progress).
> **Majorities and monotonic terms provide safety** (stale leaders cannot commit to the log or overwrite storage).

Two nodes can briefly believe they are leader at the same time without corrupting anything.

### Leases: serving fast reads without a majority round trip

Wait—if a paused leader can still *think* it's the leader, what happens on **reads**? If the old leader answers a read from its own stale state, the client sees stale data (violating linearizability).

To prevent that without paying for a majority round trip on every read, consensus systems use **leader leases**:

- Followers promise not to elect a new leader for a fixed lease window (say, 5 seconds), assuming bounded clock drift.
- While its lease is valid, the leader can serve consistent reads **locally** with zero network round trips.
- If the leader pauses past its lease, it stops serving local reads; meanwhile, fencing tokens (Rules 5–6) still block any stale writes it might have in flight.

---

## Mapping these rules to Raft

| Mechanism we derived | Failure it prevents | Raft equivalent |
|---|---|---|
| Commit on majority storage | Single-node loss; all-nodes halt | Majority replication, commit index |
| Majority vote, one vote per term | Racing external kill switches | `RequestVote` |
| Monotonic election number | Node-name reuse across elections | Term |
| Reject votes from lagging candidates | Losing committed entries on failover | Log up-to-date election restriction |
| Single ordered log replayed in order | Concurrent writers diverging | Replicated state machine |
| Deterministic apply logic | Replica state drift | Deterministic state machine |
| `last_applied` inside the DB transaction | Duplicate apply after crash | `lastApplied`, idempotent apply |
| Followers reject stale-term appends | Stale leader committing new entries | Term check on `AppendEntries` |
| Storage rejects stale-term writes | Stale leader mutating Postgres | Fencing token |
| Heartbeats and randomized timeouts | Detecting dead leaders, breaking ties | Heartbeats, randomized election timeout |

Full Raft adds a few more details this walkthrough omitted—checking the previous log index/term on every append to detect gaps, only committing entries from the current term by counting replicas, log compaction snapshots, and joint-consensus membership changes. See the [Raft paper](https://raft.github.io/raft.pdf) and [How consensus evolved](01-evolution.md).

---

## Comparison with 2PC

Paxos's first phase is even called "prepare", which makes it look similar to two-phase commit (2PC). They solve different problems:

- **2PC provides atomic commit** across nodes holding *different* data (e.g., Account A on shard 1, Account B on shard 2). Every participant must vote yes; a single no aborts. If the coordinator crashes after prepare, participants remain blocked holding locks.
- **Consensus provides agreement on one ordered history** across replicas of the *same* data. A majority suffices, and another node can safely take over if the leader fails.

Jim Gray and Leslie Lamport showed that 2PC is the degenerate case of Paxos Commit that tolerates zero failures. Systems like Spanner and CockroachDB compose the two: each shard is a consensus group, and cross-shard transactions run 2PC *across* those groups so neither coordinator nor participant crashes block progress.

---

## Quorum reads and writes (R + W > N) vs. consensus

Consensus uses majority overlap (`2f + 1` nodes) to agree on a single ordered log. **Leaderless databases** (like Dynamo and Cassandra) use the *same* overlap math without a leader or a log:

- With `N` replicas, every write waits for `W` acknowledgments and every read queries `R` replicas, choosing `R + W > N` (for example, `N = 3, W = 2, R = 2`).
- Because `R + W > N`, any read quorum overlaps any write quorum in at least one node, so the reader sees the latest written version.

The catch is that **`R + W > N` does not give you consensus**:

- **No total order.** Without a leader and monotonic terms, two clients can write concurrently to different `W` subsets (`{1, 2}` and `{2, 3}`). Replicas end up with different values and no agreed order—forcing the system to pick a winner with last-write-wins timestamps (risking silent data loss under clock skew) or return conflicting siblings via [vector clocks](../02-logical-clocks/01-logical-clocks.md#vector-clocks-one-number-per-machine).
- **Stale reads during read repair.** A read that sees one new value and one old value returns the newer one and repairs the lagging replica in the background, but until that repair finishes, a subsequent read might still hit a stale quorum if `R + W <= N` or under **sloppy quorums** (writing to fallback nodes during a partition).

Use leaderless `R + W > N` quorums when write availability across partitions matters more than strict ordering; use consensus when you need a single agreed history.

---

## Check your understanding

1. Why does a 4th node add no fault tolerance over 3? What does a 5th node add?
2. Two nodes simultaneously believe they are leader. Trace why neither can corrupt the log.
3. In Rule 4, what breaks if `last_applied` is updated in a separate store outside the Postgres transaction?
4. A client's transfer request times out. Did it succeed? How does the client retry safely? (Rule 4 protects the server; the client still needs an idempotency key.)
5. A node returns after being offline for an hour. What does it need to catch up, and how does it get it?
6. Give a concrete example of non-deterministic apply logic that would cause two replicas to diverge.
7. A new leader has won term 9 but hasn't written to Postgres yet. What can the old term 7 leader still do during that window, and why is it harmless?

---

## Next

- [Consensus in real systems](03-real-world-systems.md): how etcd, ZooKeeper, Kafka, Spanner, CockroachDB, and Cassandra apply these rules.
- [How consensus evolved](01-evolution.md): how Paxos, PBFT, Raft, and leases/fencing arrived here.
- The [Raft paper](https://raft.github.io/raft.pdf), sections 5 and 6.
