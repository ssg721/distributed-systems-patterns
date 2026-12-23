# Consensus in real systems

Once you recognize the mechanisms from [Why consensus?](02-why-consensus.md)—majorities, terms, fencing, and a replayed log—you see them across almost every distributed infrastructure component. What stands out in production isn't *that* systems use consensus, but **how carefully they limit the amount of data that passes through it**.

---

## When data actually needs consensus

For any piece of state, the practical test is simple: **if two nodes briefly disagreed on this value, what breaks?**

- **Irreversible damage:** a job runs twice, funds move twice, two leaders overwrite each other, or an acknowledged write disappears. That state needs consensus (or a primitive built on it, like a lease).
- **Temporary drift:** a like counter lags, a feed is slightly stale, or a "last seen" timestamp trails by a few seconds. Eventual consistency is usually enough, and consensus just adds latency.

| State | Consequence of brief disagreement | Needs consensus? |
|-------|-----------------------------------|------------------|
| Which replica leads a shard | Split brain, diverging data | Yes |
| Which worker owns a job | Duplicate execution | Yes (usually via a lease) |
| Next free range of IDs | Duplicate IDs | Yes (once per range) |
| Like count on a post | Briefly off by a few | No |
| User's "last active" timestamp | Slightly stale value | No |

Every consensus write pays for a majority round trip plus a disk flush (~1 ms inside a datacenter; 100 ms+ across regions), serializes through one leader, and stalls if a majority is unreachable. Production systems contain that cost using three architectural patterns:

| Pattern | Core idea | Examples |
|---------|-----------|----------|
| **Separate control plane** | A small cluster holds only the critical metadata everything else depends on | etcd, ZooKeeper, Consul |
| **Consensus for metadata, cheaper replication for data** | Consensus decides leadership and epochs; bulk data copies more cheaply under those decisions | Kafka, HDFS |
| **Sharded consensus groups** | Data is partitioned into many small, independent consensus groups | CockroachDB, TiKV, Spanner, DynamoDB |

```mermaid
flowchart LR
    C[Clients] --> API[API servers]
    API --> A[Shard A]
    API --> B[Shard B]
    W[Workers / schedulers]
    subgraph CP["Control plane: a small consensus cluster"]
        N1((node 1)) --- N2((node 2)) --- N3((node 3))
    end
    API -.->|config, service discovery| N1
    A -.->|who leads shard A?| N2
    W -.->|lock / leader lease| N3
```

*Control-plane layout: the consensus cluster stays off the hot request path and is consulted only for coordination decisions.*

## Terminology mapping

The rules from [Why consensus?](02-why-consensus.md) appear under different names across systems:

| Mechanism | Production terminology |
|-----------|------------------------|
| Commit once a majority stores it | Quorum write, `w: "majority"`, `acks=all` with `min.insync.replicas` |
| Monotonic election number | Raft term, Kafka leader epoch, ZooKeeper epoch (inside `zxid`), HDFS epoch |
| Reject writes with older numbers | Fencing: Kafka leader epochs, HDFS JournalNode epochs, Chubby sequencers |
| Compare-and-set on a version | etcd `resourceVersion`, conditional writes |
| Leader serves reads locally for a bounded window | Leases: CockroachDB leaseholder, Spanner leader lease, DynamoDB leader lease |

---

## Pattern 1: Separate control plane

### etcd and Kubernetes

A Kubernetes cluster manages thousands of containers across many machines, with redundant control-plane components (API servers, schedulers, controllers) running in parallel. Two controllers acting on different versions of a Deployment would fight each other; two active schedulers would place the same pod twice.

All cluster state—pods, nodes, deployments, secrets—lives in **etcd**, a 3- or 5-node key-value store replicated with Raft. The rest of the control plane is stateless:

- **Every mutation is a Raft commit** acknowledged by an etcd majority.
- **Updates use compare-and-set.** Each object carries a `resourceVersion`, so conflicting controller writes fail with a conflict and retry—the same guard pattern as `last_applied = 41`.
- **Watches deliver one ordered stream.** Controllers subscribe from a revision and observe every state change in order with no gaps.
- **Leader election uses a lease.** Scheduler and controller-manager replicas compete for a `Lease` object in etcd and renew it periodically.
- **Control-plane outages don't halt workloads.** If etcd loses quorum, cluster mutations stop, but already-running containers keep serving traffic because the data plane doesn't depend on etcd per request.

*Design takeaway:* keep the consensus store small (gigabytes, not terabytes) and keep the data plane decoupled from it.

### ZooKeeper (HBase, HDFS, legacy Kafka)

Yahoo built **ZooKeeper** so Hadoop-era systems wouldn't each implement their own consensus layer. It maintains a small tree of **znodes** across 3 or 5 nodes using **Zab**, a leader-based protocol with numbered epochs.

Rather than exposing high-level locks directly, ZooKeeper gives you three primitives:

- **Ephemeral znodes** disappear when the owning client's session stops heartbeating.
- **Sequential znodes** receive monotonically increasing suffixes, letting waiters watch only their immediate predecessor (avoiding thundering herds when a lock releases).
- **Watches** push notifications when a znode changes.

Systems compose those primitives differently:

- **HBase** elects its active master via whoever creates the ephemeral `/hbase/master` node. RegionServers register ephemeral nodes so the master detects crashes and reassigns regions.
- **HDFS NameNode failover** uses an ephemeral lock znode to pick the active NameNode—*and* fences the old one at the storage layer. The edit log is written to a majority of **JournalNodes** tagged with an **epoch number**, so a paused NameNode that wakes up has its writes rejected.
- **Kafka** stored metadata in ZooKeeper until KRaft replaced it, and **ClickHouse** replaced ZooKeeper with ClickHouse Keeper (Raft-backed, ZooKeeper-compatible API).

*Design takeaway:* when evaluating a coordination tool, identify the exact primitive you need (ephemeral ownership, monotonic counter, watches)—and if a stale owner can still touch storage, fence it at the storage layer.

### Consul and Vault

Tracking heartbeats for thousands of service instances through Raft would saturate the consensus group with writes. **Consul** splits the work: 3 or 5 **servers** replicate the service catalog, health status, and KV store via Raft, while lightweight **agents** on every node run **gossip** (SWIM) for failure detection. Gossip flags dead nodes; servers commit the state change through Raft.

Consul also exposes explicit read consistency modes: *default* (leader read, fast, tiny staleness window during failover), *consistent* (leader confirms leadership with a majority first), and *stale* (any server answers). **Vault** can use Consul or its own integrated Raft storage backend.

*Design takeaway:* keep fast-changing, approximate membership checks out of consensus, and let callers choose read freshness when strict linearizability isn't required.

---

## Pattern 2: Consensus for metadata, cheaper replication for data

### Kafka (KRaft)

A busy Kafka cluster ingests millions of messages per second—far too high a rate for a single consensus group to handle for every byte. At the same time, two brokers thinking they lead the same partition would fork the log.

Kafka separates control from data:

```mermaid
flowchart TB
    subgraph CQ["Controller quorum: Raft over the metadata log"]
        C1((controller 1<br/>active)) --- C2((controller 2)) --- C3((controller 3))
    end
    subgraph BR["Brokers: partition data, ISR replication"]
        B1["Broker 1<br/>leader of P0"] -->|followers fetch| B2["Broker 2<br/>follower of P0"]
        B1 -->|followers fetch| B3["Broker 3<br/>follower of P0"]
    end
    CQ -.->|leaders, epochs, ISR| BR
```

- **A small controller quorum** (3 or 5 nodes) runs Raft over the metadata log: live brokers, partition assignments, leaders, and epochs. As of Kafka 4.0 (March 2025), KRaft is the only mode; ZooKeeper support was removed.
- **Partition data uses ISR (in-sync replica) replication.** With `acks=all` and `min.insync.replicas=2`, a write is acknowledged once every in-sync replica has persisted it.
- **Failover is fenced by leader epochs.** When a partition leader dies, the controller elects a replacement from the ISR and increments the partition's **leader epoch**. Requests from the old leader carry a stale epoch and are rejected.

ISR works without running Raft per message because the authoritative *membership* of the ISR and the current leader epoch are themselves decided by Raft.

*Design takeaway:* you don't need consensus on every byte. Put consensus on *who leads and which replicas are in sync*, and replicate bulk data more cheaply underneath.

---

## Pattern 3: Sharded consensus groups

### CockroachDB

A distributed SQL database promising serializable transactions and zone/region survivability has no cheap path for data: every write needs agreement. Putting terabytes behind one Raft leader doesn't scale.

CockroachDB splits data into **ranges** (512 MiB by default), each replicated as an independent 3-node Raft group. Large clusters run tens of thousands of groups with leaders spread evenly across nodes.

```mermaid
flowchart LR
    subgraph N1["Node 1"]
        A1["Range A ★"]
        B1["Range B"]
        C1["Range C"]
    end
    subgraph N2["Node 2"]
        A2["Range A"]
        B2["Range B ★"]
        C2["Range C"]
    end
    subgraph N3["Node 3"]
        A3["Range A"]
        B3["Range B"]
        C3["Range C ★"]
    end
    A1 -.-|Raft| A2
    A1 -.-|Raft| A3
    B2 -.-|Raft| B1
    B2 -.-|Raft| B3
    C3 -.-|Raft| C1
    C3 -.-|Raft| C2
```

*Each range is its own Raft group. ★ marks its leader and leaseholder.*

- **A leaseholder serves reads locally.** One replica per range (almost always the Raft leader) holds a lease, allowing it to serve consistent reads without a majority round trip on every read.
- **Cross-range transactions** store their commit record inside one of the ranges—meaning the transaction coordinator is itself Raft-replicated, avoiding classic 2PC coordinator failure.
- **Locality is configurable**, allowing replicas and leaseholders to be pinned to specific regions.
- **Per-group overhead is real.** Even idle Raft groups burn CPU and heartbeat bandwidth, bounding how many ranges a node can efficiently host.

*Design takeaway:* scale consensus horizontally with many small groups, use leases to take reads off the quorum path, and account for per-group CPU overhead.

### TiDB and TiKV

TiDB combines both patterns:

- **Data plane (TiKV):** partitions data into **Regions**, each its own Raft group.
- **Control plane (Placement Driver / PD):** tracks Region locations, balances load, and issues globally ordered timestamps for cross-Region 2PC transactions. PD embeds etcd, so its own state is Raft-replicated.

*Design takeaway:* combining sharded data-plane consensus with a consensus-backed metadata/timestamp service keeps architecture simple, though every distributed transaction depends on reaching the timestamp oracle.

### Google Spanner

Spanner runs globally distributed SQL transactions across zones and regions:

- **Paxos per split**, with long-lived leased leaders.
- **Majority placement dictates write latency.** Write latency is bounded by the round-trip time to the nearest majority of voting replicas, so placement policies control that floor.
- **2PC over Paxos groups.** Cross-split transactions use two-phase commit where every participant (and the coordinator) is a full Paxos group rather than a single machine, eliminating 2PC's blocking failure mode.
- **TrueTime.** GPS and atomic clocks bound clock uncertainty to a small interval. Spanner waits out that uncertainty before acknowledging a commit so commit timestamps preserve real-time order, enabling lock-free snapshot reads from up-to-date replicas.

*Design takeaway:* consensus makes each shard fault-tolerant; 2PC makes multi-shard transactions atomic. Together they solve what neither solves alone.

### Amazon DynamoDB

Despite its reputation for high availability, DynamoDB uses consensus inside every partition (documented in AWS's 2022 USENIX ATC paper):

- Each partition has **3 replicas across availability zones** running **Multi-Paxos**.
- Only the leader handles writes and strongly consistent reads; writes commit once logged on 2 of 3 replicas.
- The leader renews a lease. **Eventually consistent reads** can hit any replica at half the read cost.
- Before triggering an election, a replica checks with peers to confirm *they* also lost contact with the leader—reducing unnecessary failovers during single-link "gray" failures.

*Design takeaway:* even extreme-scale KV stores rely on per-partition consensus, exposing read-consistency tiers explicitly to callers.

---

## Why the write acknowledgment rule matters

Using a consensus protocol for elections doesn't automatically make writes durable. Durability depends on **when the server sends OK to the client**.

### MongoDB replica sets

A typical 3-node replica set runs a Raft-inspired election protocol over its **oplog**. Durability is controlled by the client's **write concern**:

- `w: 1` acknowledges as soon as the *primary* writes the entry. If the primary fails before secondaries copy it, the new primary lacks that write, and when the old primary rejoins it **rolls the write back**.
- `w: "majority"` waits until a majority persists the entry, surviving any single failover. (This is the implicit default on modern deployments without arbiters.)

Read concerns (`"majority"`, `"linearizable"`) apply the same tradeoff to reads.

### Redis with Sentinel

Redis replicates asynchronously from primary to replicas. **Sentinel** processes use quorum agreement to detect a dead primary and elect one Sentinel to perform failover—but data replication itself never waits for a majority. Writes acknowledged by the old primary before replication are lost on failover, and a partitioned primary can accept writes that get discarded later (`min-replicas-to-write` shrinks the window but doesn't close it).

*Design takeaway:* agreeing on who leads does not protect un-replicated writes. Fine for a cache; unacceptable for a ledger.

---

## Leaderless quorums (avoiding consensus): Cassandra and Dynamo

Cassandra and Amazon's original Dynamo are designed to stay writable across regions and partitions without a single leader. Any replica accepts writes, and consistency is tuned per request with **quorum reads and writes (`R + W > N`)**:

- With `N = 3` replicas, setting both read and write consistency to `QUORUM` (`R = 2, W = 2`) guarantees `R + W > N`, so reads overlap with the latest write quorum.
- **Read repair and hinted handoff** heal lagging replicas in the background: if a read sees different versions across replicas, it returns the newest timestamp and pushes it to stale replicas. Under **sloppy quorums**, nodes temporarily store writes for unreachable peers ("hinted handoff")—preserving write availability at the cost of breaking the `R + W > N` overlap guarantee until hints replay.
- **Conflicts resolve by last-write-wins (LWW)** timestamps rather than a single ordered log. Putting every write through a leader and majority round trip would sacrifice the write availability Cassandra is chosen for—at the cost of concurrent writes potentially silently overwriting each other under clock skew.

For the few operations that require strict uniqueness (e.g., claiming a username), Cassandra exposes **lightweight transactions** (`INSERT ... IF NOT EXISTS`, `UPDATE ... IF`) backed by Paxos on that partition. They take multiple round trips and are used selectively.

*Design takeaway:* use leaderless `R + W > N` quorums when write availability matters more than total ordering, and pay for consensus only where invariants require it.

---

## Summary of tradeoffs

| Pattern / lesson | Seen in |
|------------------|---------|
| Keep the consensus store small; decouple the data plane | Kubernetes/etcd, ZooKeeper users |
| Use consensus for leadership and epochs; replicate bulk data cheaply | Kafka, HDFS |
| Fence stale leaders at storage, not only in the election | HDFS JournalNodes, Kafka leader epochs |
| Scale out with many small consensus groups | CockroachDB, TiKV, Spanner, DynamoDB |
| Use leader leases for local consistent reads | CockroachDB, Spanner, DynamoDB |
| Durability depends on the ack rule, not just the election protocol | MongoDB, Redis |
| Combine consensus with 2PC for cross-shard atomicity | Spanner, CockroachDB, TiDB |
| Default to eventual consistency; run consensus only when uniqueness matters | Cassandra, Consul |

---

## Check your understanding

1. etcd loses quorum. Which parts of Kubernetes keep running, and which stop? Why?
2. Kafka replicates partition data via ISR and metadata via Raft. What breaks if controller metadata used ISR instead?
3. Trace step by step how a MongoDB write acknowledged with `w: 1` is lost on failover, and what changes with `w: "majority"`.
4. Raft already guarantees one leader per term. Why does CockroachDB still require a *lease* before serving local reads?
5. Suppose your service requires that only one worker executes each job. Which primitive from this page fits, and what happens if that worker hits a 30-second GC pause?
