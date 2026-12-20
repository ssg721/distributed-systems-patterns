# Part 1: Coordination and consistency

How multiple machines stay consistent when nodes can crash and the network can drop, delay, or reorder messages.

## Topics in order

| # | Pattern | Core problem | Builds on |
|---|---------|--------------|-----------|
| 01 | [Consensus (Paxos, PBFT, Raft)](01-consensus/01-evolution.md) | Agreeing on a single ordered history across replicas | — |
| 02 | [Leases and fencing tokens](02-leases-and-fencing/01-evolution.md) | Exclusive ownership, and blocking a stale owner that didn't notice it lost it | 01 |
| 03 | Quorum reads and writes | Consistency without a single leader | 01 (majority overlap) |
| 04 | Logical clocks | Ordering events and detecting conflicts without trusting wall clocks | — |
| 05 | Two-phase commit vs sagas | Atomic changes across multiple services or databases | 01, 04 |
| 06 | Transactional outbox and CDC | Updating a database *and* publishing an event reliably | 05 |
| 07 | Idempotency keys | Making retries safe | 06 |

Consensus comes first because almost everything else here either builds on it (leases, lock services, metadata stores) or deliberately works around it (leaderless quorums, sagas).

## Consensus

1. [How consensus evolved](01-consensus/01-evolution.md): Paxos, PBFT, and Raft, and the problem each one solved.
2. [Why consensus?](01-consensus/02-why-consensus.md): deriving the core rules from three failed bank-transfer designs.
3. [Consensus in real systems](01-consensus/03-real-world-systems.md): how etcd, ZooKeeper, Kafka, CockroachDB, Spanner, and others use it.

## Leases and fencing tokens

1. [How leases and fencing evolved](02-leases-and-fencing/01-evolution.md): from plain locks to leases, STONITH, and fencing tokens.
2. Why leases and fencing tokens? *(coming next)*
3. Leases and fencing in real systems *(coming next)*
