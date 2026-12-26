# Part 1: Coordination and consistency

How multiple machines stay consistent when nodes can crash and the network can drop, delay, or reorder messages.

## Topics in order

| # | Pattern | Core problem | Builds on |
|---|---------|--------------|-----------|
| 01 | [Consensus, leases, and quorums](01-consensus/01-evolution.md) | Agreeing on an ordered history, bounding ownership with leases/fencing, and trading off leaderless `R + W > N` quorums | — |
| 02 | [Logical clocks](02-logical-clocks/01-logical-clocks.md) | Ordering events and detecting conflicts without trusting wall clocks | — |
| 03 | Two-phase commit vs sagas | Atomic changes across multiple services or databases | 01, 02 |
| 04 | Transactional outbox and CDC | Updating a database *and* publishing an event reliably | 03 |
| 05 | Idempotency keys | Making retries safe | 04 |

Consensus comes first because almost everything else here either builds on it (leases, lock services, metadata stores) or deliberately works around it (leaderless quorums, sagas).

## Consensus, leases, and quorums

1. [How consensus evolved](01-consensus/01-evolution.md): Paxos, PBFT, Raft, leases, and fencing tokens—and the core mental model behind all of them.
2. [Why consensus?](01-consensus/02-why-consensus.md): deriving the core rules (majorities, terms, fencing, leases, and `R + W > N` quorums) from three failed bank-transfer designs.
3. [Consensus in real systems](01-consensus/03-real-world-systems.md): how etcd, ZooKeeper, Kafka, CockroachDB, Spanner, DynamoDB, and Cassandra use (or avoid) consensus.

## Logical clocks

1. [Logical clocks](02-logical-clocks/01-logical-clocks.md): why timestamps give the wrong order, what "happened before" means, and how Lamport clocks, vector clocks, and hybrid logical clocks work, on one page.
