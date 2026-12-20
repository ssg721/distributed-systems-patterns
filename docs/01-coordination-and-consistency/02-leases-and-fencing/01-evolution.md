# How leases and fencing evolved

Distributed locks look simple on paper: one node asks for permission, does its work, and gives the lock back. Every step that turned that simple idea into leases, STONITH, and fencing tokens happened because a real failure broke the previous version.

## 1. Plain locks with no expiry

The most direct way to coordinate access to a shared resource is a central lock server. A client acquires the lock, performs its work, and sends a release message when it's done.

This works until the lock holder crashes, drops off the network, or hangs before sending the release. Because no other node can tell whether the holder is slow or dead, the lock stays held indefinitely and everything behind it stalls.

## 2. Leases (1989)

In 1989, Cary Gray and David Cheriton introduced **leases** in an SOSP paper on distributed file cache consistency. The same idea applies directly to locks and leadership.

Instead of granting a lock until further notice, the server grants it for a fixed duration—say, 10 seconds. If the holder crashes or disconnects, the server waits for the timer to expire and hands the lease to someone else. Permanent deadlocks become bounded downtime.

Notice what leases *don't* need: perfectly synchronized wall clocks across machines. They only rely on bounded clock drift—the assumption that one node's clock doesn't run dramatically faster or slower than the server's.

## 3. The pause problem

Leases handle crashes, but they rely on a fragile assumption: that the holder stops acting the moment its lease expires. Real processes don't always cooperate. Stop-the-world GC pauses, VM live migrations, kernel swapping, or stalled network queues can freeze a node without killing it.

A typical sequence looks like this:

1. Node A acquires a 10-second lease.
2. Node A hits a 15-second GC pause. Its threads stop; it has no idea time passed.
3. The lease expires, and the coordination service gives the lease to Node B.
4. Node B starts serving traffic and writing to shared storage.
5. Node A resumes mid-request, still convinced it holds the lease, and writes straight over Node B's state.

Checking *"is my lease still valid?"* right before calling the storage layer doesn't fix this. The pause can happen *between* the check and the write—a classic time-of-check to time-of-use race. As Martin Kleppmann documents in *Designing Data-Intensive Applications*, systems like Apache HBase ran into this exact bug before adding stronger guards.

## 4. Hardware fencing (STONITH)

High-availability clusters solved the paused-node problem before software fencing became common, using **STONITH** ("Shoot The Other Node In The Head").

When a new leader takes over, it cuts the old node off physically—power-cycling it through a remote management card (IPMI/iDRAC) or revoking its storage access with SCSI persistent reservations. A node that's powered off or fenced from the SAN genuinely cannot issue another write.

STONITH works, and it hasn't disappeared: Pacemaker-based HA clusters still depend on it, and Red Hat [does not support](https://access.redhat.com/node/109603) running Pacemaker with `stonith-enabled=false`. The limitation is operational. It requires dedicated fencing hardware for every node, which rules it out in environments where you don't control the underlying machines.

## 5. Monotonic fencing tokens

Modern coordination services—ZooKeeper, Chubby, etcd—solve the same problem in software with **fencing tokens**.

Every time the coordination service grants a lock or lease, it hands out a strictly increasing number (a transaction ID, `zxid`, or epoch). If Node A received token `5` and stalled, and Node B later takes over with token `6`, every write request carries its holder's token.

The storage layer keeps track of the highest token it has accepted. When Node A wakes up and sends a write tagged with token `5`, the storage layer has already seen `6` and rejects the write on the spot.

That splits the responsibility cleanly:

- **The lease** decides who *should* be acting (liveness).
- **The fencing token** ensures a stale holder *can't* corrupt state if it wakes up anyway (safety).

The one catch is non-negotiable: **the storage layer has to enforce the token.** If a client talks to a service that doesn't check and reject older tokens, the stale write still lands and you're right back to the pause problem.

| Mechanism | What it does | Failure mode it solves |
|-----------|--------------|------------------------|
| Plain locks | Grants exclusive access until released | Concurrent access by two nodes |
| Leases | Grants exclusive access for a fixed window | A crashed holder blocking everyone forever |
| Fencing tokens | Attaches an increasing number to every write | A paused/stale leader overwriting the current leader |

## Read the originals

1. [Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency](https://doi.org/10.1145/74850.74870), Gray and Cheriton, 1989. The paper that introduced leases.
2. *The Chubby Lock Service for Loosely-Coupled Distributed Systems*, Burrows, 2006. Covers sequencers, Chubby's version of fencing tokens.
3. [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), Kleppmann, 2016. Walks through the pause anomaly and fencing tokens step by step.
