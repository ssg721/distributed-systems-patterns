# How consensus evolved: Paxos, PBFT, Raft

> **How do several machines agree on one value when some of them may fail?** Each protocol on this page answers a slightly different version of that question.

You don't need to know any of these algorithms beforehand. This page gives you the arc of how they evolved: what problem each protocol solved, what it left open, and where it shows up in real systems today. If you'd rather build the intuition from a concrete bank-transfer example first, read [Why consensus?](02-why-consensus.md).

## The timeline at a glance

| Year | What happened | The question it answered |
|------|---------------|--------------------------|
| 1989–98 | **Paxos** is written, ignored, then published | How do we agree safely when machines crash? |
| 1989 | **Leases** (Gray & Cheriton) | How do we grant exclusive ownership without permanent deadlocks? |
| 1999 | **PBFT** | How do we agree when machines can lie, fast enough to use? |
| 2006–11 | Chubby, *Paxos Made Live*, ZooKeeper | What does it take to actually run this in production? |
| 2014 | **Raft** | Can consensus be straightforward to understand and implement? |
| 2014–19 | Tendermint, HotStuff | Can Byzantine agreement scale for blockchains? |

## The core mental model

Every consensus protocol is built on **two core mechanisms** plus **solutions to three recurring problems**:

1. **Quorums (overlapping majorities).** Once you replicate state across multiple machines to survive failures, a network partition can split the cluster. Requiring a majority (`2f + 1` nodes to survive `f` crashes) ensures at most one side of a partition can elect a leader or commit writes—because any two majorities overlap in at least one node.
2. **Fencing tokens (monotonic numbers).** Quorums alone don't stop a paused or partitioned old leader from waking up and firing off stale writes. Protocols attach a monotonically increasing number (a *ballot*, *term*, *view*, or *epoch*) to every leadership round and write so followers and storage reject anything from an older leader.

With those two in place, every protocol still has to solve three more problems:

- **Safe state handoff.** A node with stale data must not become leader and overwrite committed writes. Protocols enforce this during handoff—either by forcing a new proposer to adopt the highest already-accepted value (Paxos), or by rejecting votes for candidates whose logs are behind (Raft).
- **Liveness (avoiding infinite loops).** Two proposers or candidates can keep outbidding each other forever, stalling progress. Protocols separate safety from liveness and use a stable leader plus randomized timeouts to break ties and keep moving.
- **Handling liars (Byzantine faults).** Paxos and Raft assume nodes only crash or pause. When compromised or buggy nodes can send conflicting answers to different peers, protocols like PBFT, Tendermint, and HotStuff raise the cluster requirement from `2f + 1` to `3f + 1` and authenticate messages.


## Paxos: the safe core (1989–2001)

### The question

Machines crash and restart; messages get lost, delayed, or duplicated; nobody lies. Can a group still agree on a single value and never contradict itself, no matter how badly timed the failures are?

### How it happened

In the late 1980s, researchers at DEC's Systems Research Center built a fault-tolerant file system called Echo. They claimed their protocol stayed consistent through arbitrary crash failures as long as a majority of nodes stayed up. Leslie Lamport tried to prove them wrong by showing that consensus in an asynchronous network couldn't work—and ended up discovering a protocol that did.

Lamport then wrote it up as a fictional archaeology paper about the parliament of an imaginary Greek island called Paxos, where legislators wandered in and out of the chamber and passed notes through unreliable messengers. He submitted it in 1990; reviewers found the allegory baffling and asked him to strip out the fiction. Lamport refused, so the paper sat unpublished until 1998 (though it circulated internally as a DEC tech report from 1989).

When engineers still struggled to extract the actual algorithm from *The Part-Time Parliament*, Lamport gave in and published *Paxos Made Simple* in 2001—no legislators, no island, just the protocol.

### How it actually works

Paxos splits the job into two logical roles (in practice, the same machines usually play both):

- **Acceptors** are the cluster nodes that store and vote on values—here, `N1`, `N2`, and `N3`.
- **Proposers** are the coordinators trying to get a value chosen on behalf of a client. For example, two app servers or leader candidates, `P1` and `P2`, each receive a client request and try to write their value into the same **slot** (one numbered position in a log, like entry `#1`: `"A sends ₹100 to B"`). Here, `P1` wants `X` and `P2` wants `Y`.

**The protocol, step by step**

To get one value chosen for one slot, a proposer talks to the acceptors in two rounds. A value is **chosen** once a majority of acceptors (2 out of 3 here) have accepted it under the same proposal number.

- **Round 1, Prepare** (steps 1 and 2): ask for permission, and find out what already happened.
- **Round 2, Accept** (steps 3 to 5): get the value stored.

The exact sequence is:

1. **The proposer picks a proposal number `n`** that it has never used before, and sends `Prepare(n)` to a majority of acceptors (in practice, usually to all of them). It does not send its value yet.
2. **Each acceptor compares `n` with the highest number it has already promised.**
    - If `n` is higher, it replies with a **promise**: "I will not accept any proposal numbered below `n`." If it has already accepted a proposal, it also sends back that proposal's number and value.
    - Otherwise, it ignores the request or replies with a rejection.
3. **The proposer waits for promises from a majority, picks the value, and sends `Accept(n, value)` to the acceptors.** It picks the value like this:
    - If any reply carried an already accepted value, it must use the one with the highest proposal number.
    - If no reply carried a value, it is free to use its own.
4. **Each acceptor accepts `(n, value)`, unless it has promised a number higher than `n` in the meantime.** If it accepts, it stores the pair and replies "accepted".
5. **Once a majority has accepted, the value is chosen.** The proposer sees this from the replies, and tells the client and the other nodes.

If the proposer cannot get a majority in either round, it goes back to step 1 with a higher number. Acceptors write each promise and each accepted value to disk *before* replying, so a restart does not make them forget.

With no competition, a full run looks like this:

```mermaid
sequenceDiagram
    participant P1 as P1 (wants X)
    participant N1
    participant N2
    participant N3
    Note over P1,N3: Round 1: Prepare
    P1->>N1: Prepare(1)
    P1->>N2: Prepare(1)
    P1->>N3: Prepare(1)
    N1-->>P1: promise (nothing yet)
    N2-->>P1: promise (nothing yet)
    N3-->>P1: promise (nothing yet)
    Note over P1: Majority promised, no earlier value, so use X
    Note over P1,N3: Round 2: Accept
    P1->>N1: Accept(1, X)
    P1->>N2: Accept(1, X)
    P1->>N3: Accept(1, X)
    N1-->>P1: accepted
    N2-->>P1: accepted
    Note over P1: Majority accepted, X is chosen
    N3-->>P1: accepted
```

The rest of this section explains why each part is needed: why there are two rounds, where the numbers come from, and why a proposer may have to give up its own value.

**Why one round fails**

Suppose we skip the Prepare round. Both proposers simply send their value and declare victory on 2 votes (a majority).

1. `P1` reaches `N1` and `N2` → both record `X`. `X` has a majority, so `P1` considers it **chosen**.
2. A moment later, `P2` reaches `N2` and `N3` → both overwrite their slot with `Y`. `Y` also has a majority, so `P2` considers it **chosen**.

Now the cluster has contradicted itself. `P1` thinks the answer is `X`; `P2` thinks it's `Y`.

**How proposers number their attempts without coordinating**

Every proposal needs a unique number `n` so acceptors can compare "newer" vs. "older". If proposers had to coordinate just to pick the next number, we'd be back to square one.

They don't. Instead, **each proposer gets its own disjoint set of numbers** by pairing a local counter with its unique ID: `(counter, node_id)`. For example, with 2 proposers, `P1` uses `(1, 1), (2, 1), (3, 1)...` (or simply odd numbers `1, 3, 5...`) and `P2` uses `(1, 2), (2, 2), (3, 2)...` (even numbers `2, 4, 6...`).

- Two proposers can **never** pick the same number.
- Numbers don't need to be consecutive (`1` can be followed by `4` or `100`—gaps don't matter at all).
- If a proposer tries `n = 1` and an acceptor rejects it because it already saw `n = 6`, the acceptor replies with `6`. The proposer simply bumps its counter above `6` and tries again.

**The two rules that make it safe**

With unique proposal numbers in place, Paxos prevents overwrites using two rules. You have already seen both in the steps above:

1. **Before proposing a value, ask a majority what they already accepted** (steps 2 and 3).
   If *any* node in that majority has already accepted a value, **you must drop your own value and propose the one with the highest proposal number you heard back.**
2. **Make that same majority promise to ignore any older proposal `< n`** (steps 2 and 4).
   Otherwise, a delayed message from `P1` could slip in *after* `P2` checked and change the outcome behind `P2`'s back.

Now replay the race with those two rules:

```mermaid
sequenceDiagram
    participant P1 as P1 (wants X, n=1)
    participant N1
    participant N2
    participant N3
    participant P2 as P2 (wants Y, n=2)
    P1->>N1: Prepare(1)
    P1->>N2: Prepare(1)
    N1-->>P1: promise (nothing yet)
    N2-->>P1: promise (nothing yet)
    P1->>N1: Accept(1, X)
    P1->>N2: Accept(1, X)
    Note over N1,N2: X is chosen (majority: N1, N2)
    P2->>N2: Prepare(2)
    P2->>N3: Prepare(2)
    N2-->>P2: promise (already accepted 1: X)
    N3-->>P2: promise (nothing yet)
    Note over P2: Must drop Y and adopt X!
    P2->>N2: Accept(2, X)
    P2->>N3: Accept(2, X)
    Note over N1,N3: All 3 agree on X
```

`P2` didn't have to talk to `N1` at all. Because any two majorities out of 3 share at least one node (`N2` here), `P2` is **mathematically guaranteed** to hit someone who already saw `X`—and Rule 1 forces `P2` to carry `X` forward instead of overwriting it.

**Wait—then what happens to `Y`?**

Basic Paxos decides **one slot forever**. Once `X` is chosen for **slot 1**, no proposal number—even `n = 1,000,000`—is ever allowed to overwrite slot 1 with `Y`. Instead, `P2` finishes helping slot 1 converge on `X`, and then retries `Y` in **slot 2** (a fresh, independent instance of Paxos). Each entry in a replicated log is its own Paxos instance.

*(What if `P2`'s `Prepare(2)` reached `N2` *before* `P1`'s `Accept(1, X)` arrived? Then Rule 2 kicks in: `N2` already promised to ignore anything `< 2`, so it rejects `P1`'s late `Accept(1, X)`. `X` was never chosen, and `P2` safely locks in `Y`.)*

**From one value to a whole log (Multi-Paxos)**

Running `Prepare` + `Accept` for every single write costs two round trips. Multi-Paxos keeps a stable leader: the leader runs `Prepare` **once** to claim authority over the log, then skips straight to `Accept` for every incoming write—one round trip in the steady state.

### What it got right

Safety never depends on timing. Proposers can collide, messages can arrive out of order, and nodes can crash mid-round, yet Paxos will still never choose two different values. Contention only hurts liveness (two proposers endlessly outbidding each other with higher numbers), which production systems avoid by keeping a single stable leader.

### What it left open

The paper solved agreement on *one value*. Everything else a real system needs—replicating a log, electing and replacing a leader, changing cluster membership, taking snapshots, handling client retries—was left to whoever implemented it. Every team filled those gaps differently.

### Where you find it

DEC used Paxos in Petal and Frangipani. Google built Chubby, Megastore, and Spanner on it. Amazon DynamoDB runs Multi-Paxos inside every partition, and Apache Cassandra uses Paxos for lightweight transactions.

!!! info "The protocol that got there first: Viewstamped Replication"
    In 1988, a year before Paxos was written up, Brian Oki and Barbara Liskov at MIT published **Viewstamped Replication (VR)**. It was framed as a primary-backup system: a primary executes requests, backups follow it, and time is split into numbered *views*, each with one primary. When a primary fails, a view change picks a new one. Under the hood it solves essentially the same problem as Paxos, discovered independently. Paxos got the fame, but VR is the closer ancestor of Raft, and Liskov's later work on Byzantine faults (PBFT) grew directly out of it.

---

## PBFT: when machines can lie (1999)

### The question

Paxos assumes a faulty node stops or stalls. What if it misbehaves instead—a bug sends corrupted data, a bit flips in memory, or an attacker takes over a machine and sends *different* answers to different peers? That's a **Byzantine** fault. Earlier solutions to the Byzantine Generals problem either relied on tight timing bounds (which an attacker can break) or were too slow for real workloads.

### The story

In 1999, Miguel Castro and Barbara Liskov published **Practical Byzantine Fault Tolerance (PBFT)**. "Practical" was the point: it was the first Byzantine protocol that stayed safe on an asynchronous network like the internet and ran fast enough to use. Their prototype, a Byzantine-tolerant version of NFS, was only about 3% slower than standard unreplicated NFS.

### Why it needs 3f + 1 machines

Crash-tolerant protocols need `2f + 1` nodes to survive `f` failures. PBFT needs `3f + 1`:

- With `n` nodes and up to `f` faulty, you can only wait for `n − f` replies—the missing `f` might simply be slow honest nodes.
- Among the `n − f` replies you *did* receive, up to `f` might come from lying nodes.
- For honest replies to outnumber the liars, you need `n − f − f > f`, which simplifies to **`n > 3f`**.

Tolerating one liar takes 4 machines; tolerating two takes 7.

### How it works

PBFT follows VR's structure. A **primary** (the leader of the current numbered view) assigns each request a sequence number. Replicas then run three rounds—*pre-prepare*, *prepare*, and *commit*—waiting for `2f + 1` matching messages at each stage. Any two subsets of `2f + 1` out of `3f + 1` overlap in at least `f + 1` nodes, so the overlap always contains at least one honest node. Messages are authenticated so a faulty node can't forge another's vote. If the primary stalls or gets caught contradicting itself, replicas run a **view change** to replace it.

### What it left open

Every replica broadcasts to every other replica, so message overhead grows as $O(n^2)$—and even worse during a view change. That's manageable at 4 or 7 nodes, painful at hundreds. More importantly, most companies don't need Byzantine tolerance at all: machines inside your own datacenter are trusted, so crash tolerance is cheaper in both hardware and latency.

### Where you find it

PBFT ended up mattering most where trust genuinely *is* split between organizations: blockchains. **Tendermint** (2014, now maintained as CometBFT) adapted PBFT-style voting to proof-of-stake chains like Cosmos. **HotStuff** (2019) reduced communication overhead to linear in cluster size even across leader changes, becoming the basis for Facebook's Libra project (LibraBFT, later DiemBFT) and successors like Aptos. Bitcoin took a completely different route: open, anonymous membership with probabilistic agreement via proof of work rather than voting rounds.

---

## Paxos meets production (2006–2011)

### The question

Paxos was proven correct. Could teams actually build and operate it?

### The story

In 2006, Google published **Chubby**, a lock service backed by a five-node Paxos cell that GFS and Bigtable relied on to elect their masters. The following year, the Chubby team published ***Paxos Made Live***, an unusually candid account of the gap between paper and production. A page of pseudocode had expanded into thousands of lines of C++. They had to solve disk corruption, master leases, dynamic membership changes, snapshots, and fault-injection testing—every one of them outside the original paper, and no longer covered by its formal proof.

At Yahoo, the team building **ZooKeeper** (later used across Hadoop and by Kafka) skipped Paxos entirely and designed **Zab**, a primary-backup atomic broadcast protocol built around numbered *epochs*. It mapped more cleanly onto ZooKeeper's model of streaming state changes from a single primary.

### What it left open

By the early 2010s, consensus was clearly load-bearing infrastructure, yet every serious implementation was a custom extension of a terse paper. It was hard to teach, hard to verify, and easy to get subtly wrong.

---

## Leases, STONITH, and fencing tokens

Consensus decides *who* leads inside the cluster, but leaders and lock holders also touch **external storage**—a database, an object store, or a shared disk. That boundary created its own evolution:

1. **Plain locks with no expiry.** A central lock server grants a lock until the client releases it. If the holder crashes or drops off the network, the lock stays held forever and everything behind it deadlocks.
2. **Leases (1989).** Cary Gray and David Cheriton introduced **leases** for distributed file caches: grant ownership for a fixed window (say, 10 seconds). If the holder crashes, the server waits for the timer to expire and hands the lease to someone else. Leases don't need synchronized wall clocks—only bounded clock drift.
3. **The pause problem.** Leases handle crashes, not pauses. A stop-the-world GC pause, VM migration, or stalled network queue can freeze Node A for 15 seconds while its 10-second lease expires. Node B takes over, then Node A wakes up mid-request and overwrites Node B's state. Checking *"is my lease still valid?"* right before writing doesn't help—the pause can happen *between* the check and the write (a time-of-check to time-of-use race that bit systems like Apache HBase).
4. **Hardware fencing (STONITH).** High-availability clusters solved this physically with *Shoot The Other Node In The Head*: power-cycling the old node via IPMI/iDRAC or revoking SAN access with SCSI persistent reservations. It works (Pacemaker still relies on it), but requires dedicated hardware you don't have in cloud VMs.
5. **Monotonic fencing tokens.** Services like Chubby (sequencers), ZooKeeper (`zxid`), and Raft (terms) solve this in software: every time a lock or leadership round is granted, the service issues a strictly increasing number. Every write carries that token, and **the storage layer rejects any write with a token older than the highest it has seen**.

| Mechanism | What it does | Failure mode it solves |
|-----------|--------------|------------------------|
| Plain locks | Exclusive access until released | Concurrent access by two nodes |
| Leases | Exclusive access for a fixed window | A crashed holder blocking everyone forever |
| Fencing tokens | Attaches an increasing number to every write | A paused/stale leader overwriting the current leader |

This splits responsibility cleanly: **the lease** decides who *should* be acting (liveness), while **the fencing token** ensures a stale holder *can't* corrupt state if it wakes up anyway (safety). The one non-negotiable requirement is that storage itself must check and reject older tokens.

---

## Raft: designing for clarity (2014)

### The question

Could a consensus protocol match Multi-Paxos in safety and performance while being **understandable enough to implement directly from the paper**?

At Stanford, Diego Ongaro and John Ousterhout made understandability their primary design criterion—an unusual move for a systems paper. *In Search of an Understandable Consensus Algorithm* won Best Paper at USENIX ATC 2014. They even measured the claim: in a study of 43 students who learned both algorithms, 33 answered questions about Raft more accurately than Paxos.

### How it differs

Raft gives you the same guarantees as Multi-Paxos. The difference is structural:

- **Clear decomposition.** The protocol splits cleanly into **leader election**, **log replication**, and **safety**, so you can reason about each piece separately.
- **A strong leader.** Log entries only flow one way—from leader to followers.
- **Fewer edge states.** Logs have no gaps. Time is divided into numbered **terms**, with at most one leader per term, and randomized election timeouts resolve split votes quickly.
- **Complete spec.** The paper includes membership changes, log compaction, and client interaction—the exact gaps *Paxos Made Live* had to invent on its own.

If you've read [Why consensus?](02-why-consensus.md), you've already seen every core piece: majority commit, terms, rejecting votes for candidates with older logs, and dropping messages from stale terms.

### Where you find it

Raft became the default for new systems. etcd adopted it before the paper was even finalized, which means Raft runs under every Kubernetes cluster. It also powers Consul, Vault, CockroachDB, TiKV/TiDB, ClickHouse Keeper, and Kafka's KRaft mode (which fully replaced ZooKeeper in Kafka 4.0, March 2025). MongoDB's replica-set elections use a Raft-inspired protocol too.

### What it left open

Raft didn't make consensus *safer*; it made it *buildable*. The underlying tradeoffs remain: all writes go through a single leader, and every commit pays a majority round trip. Large databases work around that by sharding data into thousands of small Raft groups, covered in [Consensus in real systems](03-real-world-systems.md).

---

## Where it went next

Work continues along two branches.

**Crash-tolerant (trusted machines).** *EPaxos* (2013) removes the single-leader bottleneck so any replica can commit non-conflicting commands. *Flexible Paxos* (2016) showed that election quorums and replication quorums only need to intersect *each other*, not every majority with every other—letting you trade recovery speed for faster writes. In practice, though, the dominant architecture is still many small Raft or Paxos groups, one per shard.

**Byzantine-tolerant (untrusted machines).** Mostly driven by blockchains: Tendermint and HotStuff above, plus newer designs that pipeline rounds and rotate leaders frequently.

```mermaid
flowchart LR
    SMR["State machine replication<br/>(1978)"] --> VR["Viewstamped Replication<br/>(1988)"]
    SMR --> PX["Paxos<br/>(1989, published 1998)"]
    BG["Byzantine Generals<br/>(1982)"] --> PBFT
    VR --> PBFT["PBFT<br/>(1999)"]
    PX --> MP["Multi-Paxos<br/>Chubby, Spanner, DynamoDB"]
    PX --> ZAB["Zab<br/>ZooKeeper (2011)"]
    VR --> RAFT["Raft<br/>(2014)"]
    MP --> RAFT
    PX --> EP["EPaxos, Flexible Paxos"]
    PBFT --> TM["Tendermint<br/>(2014)"]
    PBFT --> HS["HotStuff<br/>(2019)"]
```

*Arrows show the most direct influences, not every lineage. Most protocols borrowed ideas from several predecessors.*

---

## Side by side

| | Fault model | Machines to survive `f` faults | Leader? | Known for | Where you'll meet it |
|---|---|---|---|---|---|
| **Paxos / Multi-Paxos** | Crash | `2f + 1` | Optional in Paxos; stable leader in Multi-Paxos | First widely known safe core; terse specification | Chubby, Spanner, DynamoDB, Cassandra LWT |
| **Viewstamped Replication** | Crash | `2f + 1` | Yes (primary per view) | Published first; full system design | Mainly as Raft's ancestor |
| **Zab** | Crash | `2f + 1` | Yes (per epoch) | Ordered stream of state changes from a primary | ZooKeeper |
| **Raft** | Crash | `2f + 1` | Yes (per term) | Designed to be understood and implemented | etcd, Consul, CockroachDB, TiKV, Kafka |
| **PBFT** | Byzantine | `3f + 1` | Yes (primary per view) | First practical Byzantine protocol | Research systems; ancestor of blockchain BFT |
| **HotStuff** | Byzantine | `3f + 1` | Yes, rotating | Linear communication across leader changes | Diem/Aptos family of blockchains |

---

## Three things to remember

1. **Every protocol makes the same tradeoff.** The 1985 FLP impossibility result (Fischer, Lynch, and Paterson) proves that asynchronous consensus can't guarantee termination. So protocols guarantee safety unconditionally and make progress when the network behaves.
2. **Crash vs. Byzantine is the big fork.** Trusted machines use crash-tolerant consensus (`2f + 1` nodes, simple majorities). Untrusted machines need Byzantine tolerance (`3f + 1` nodes, two-thirds quorums) at a much higher cost.
3. **Raft's contribution was clarity, not safety.** It took the core ideas proven by Paxos and VR and organized them into something engineers could actually build from scratch.

---

## Read the originals

1. [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf), Ongaro and Ousterhout, 2014.
2. [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf), Lamport, 2001. Short, and much easier to read than the original.
3. *Paxos Made Live: An Engineering Perspective*, Chandra, Griesemer, and Redstone, 2007. What production actually adds.
4. [Practical Byzantine Fault Tolerance](https://pmg.csail.mit.edu/papers/osdi99.pdf), Castro and Liskov, 1999.
5. *Viewstamped Replication Revisited*, Liskov and Cowling, 2012. VR, rewritten clearly.
6. *The Part-Time Parliament*, Lamport, 1998. The original, mostly for historical context.
7. [Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency](https://doi.org/10.1145/74850.74870), Gray and Cheriton, 1989. The paper that introduced leases.
8. *The Chubby Lock Service for Loosely-Coupled Distributed Systems*, Burrows, 2006. Covers sequencers, Chubby's version of fencing tokens.
9. [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), Kleppmann, 2016. Walks through the pause anomaly and fencing tokens step by step.
