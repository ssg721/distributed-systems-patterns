# Logical clocks

> **Two events happen on two different machines. Did the first one influence the second, or are they independent?** The time on each machine cannot answer this reliably. A logical clock can.

A **physical clock** counts seconds. A **logical clock** counts events. This page starts with a group chat where physical clocks give the wrong order, defines what the right order means, and then builds two logical clocks: the **Lamport clock** and the **vector clock**. After that, it looks at how real systems use them, and when you do not need them at all.

---

## The problem: a reply that arrives before the question

Asha, Bala and Chitra are in a group chat. Every phone sends its messages directly to the other phones.

1. Asha sends `m1`: "Dinner at 8?"
2. Bala reads it and replies with `m2`: "Make it 9."
3. The network delivers `m2` to Chitra quickly, but `m1` is delayed.

```mermaid
sequenceDiagram
    participant A as Asha
    participant B as Bala
    participant C as Chitra
    A->>B: m1: "Dinner at 8?"
    B->>C: m2: "Make it 9."
    A->>C: m1 arrives late
    Note over C: sees the reply first,<br/>then the question
```

Chitra sees "Make it 9." before "Dinner at 8?". The network did nothing unusual. Two messages from two different senders can arrive in any order.

Once both messages have arrived, Chitra's phone should at least show them in the correct order. How can it find that order?

### Attempt 1: Put the time on each message

Each phone adds its own clock time to every message it sends. Chitra's phone sorts by that time.

Now suppose Asha's phone runs 2 minutes fast:

| Message | Real time | Time shown on the sender's phone |
|---|---|---|
| `m1` from Asha: "Dinner at 8?" | 7:00 pm | **7:02 pm** |
| `m2` from Bala: "Make it 9." | 7:01 pm | **7:01 pm** |

After sorting, the reply comes first again. Bala wrote `m2` *because* he had read `m1`, but the timestamps say `m2` is older.

**What we learned:** the times came from two different clocks, so comparing them does not tell us the order.

### Attempt 2: Synchronise the clocks

Computers correct their clocks over the network using **NTP** (Network Time Protocol). A machine asks a time server for the time, measures how long the reply took, and estimates its own error.

This makes the error smaller. It does not make it zero:

- The estimate assumes that the request and the reply took equally long. When they did not, the result is wrong, and the machine cannot tell.
- Between two checks, every clock runs slightly fast or slightly slow.
- A correction can move a clock **backwards**, so even one machine can give a later event an earlier time.

A few milliseconds may not matter between two people typing. It matters between two servers, because one server can receive a message and act on it within a millisecond.

**What we learned:** better synchronisation makes wrong orders rarer. It never rules them out.

### Attempt 3: Let one central server number the messages

Send every message to one server, which gives them numbers 1, 2, 3 and so on. Now the order is clear, and nobody compares clocks.

This is a good design, and many real systems use it. But it has a cost:

- Every message must reach that server. If it is unreachable, nobody can send.
- A user in Mumbai waits for a server in Virginia, even when the other person is also in Mumbai.
- To survive a crash, the server needs replicas that agree on the numbering. That is [consensus](../01-consensus/02-why-consensus.md).

**What we learned:** one place that numbers everything gives a correct order, but every event must go through it. The rest of this page asks what we can do **without** such a place.

---

## What does "the correct order" mean?

We said that `m1` must come before `m2`. The reason is not the time on a clock. The reason is that **Bala had already received `m1` when he sent `m2`**, so `m1` could have influenced `m2`.

Leslie Lamport turned this into a definition in 1978. An **event** is one step on one machine: sending a message, receiving a message, or doing some local work. Event `a` **happens before** event `b`, written `a → b`, if any one of these is true:

1. **Same machine:** `a` and `b` are on the same machine, and `a` came first.
2. **Message:** `a` is the sending of a message, and `b` is the receiving of that same message.
3. **Chain:** there is some event `c` such that `a → c` and `c → b`.

If neither `a → b` nor `b → a` is true, the two events are **concurrent**, written `a ∥ b`.

!!! note "Concurrent does not mean at the same time"
    Two events can be an hour apart and still be concurrent. It only means that no chain of messages connects them, so neither could have influenced the other.

Let us add one more message to the chat. Before receiving anything, Chitra sends `m3`: "Who is bringing the cake?" The others receive it later, so we leave those arrivals out.

```mermaid
sequenceDiagram
    participant A as Asha
    participant B as Bala
    participant C as Chitra
    Note over A: a1: writes a draft
    Note over C: c1: sends m3
    Note over A: a2: sends m1
    A->>B: m1
    Note over B: b1: receives m1
    Note over B: b2: sends m2
    B->>C: m2
    Note over C: c2: receives m2
    A->>C: m1 (delayed)
    Note over C: c3: receives m1
```

From the three rules:

- `a1 → a2`, `b1 → b2` and `c1 → c2 → c3`, because each pair is on the same phone.
- `a2 → b1` and `b2 → c2`, because of the messages `m1` and `m2`.
- `a2 → b2`, because of the chain `a2 → b1 → b2`. This is the fact we need: the question comes before the reply.
- `a2 ∥ c1`. Asha's question and Chitra's cake message are independent. Neither person had seen the other's message.

So happens-before does not put every pair of events in order. Such an order is called a **partial order**. An order that covers every pair is called a **total order**.

This definition uses no clock at all. What we need now is a cheap way for machines to calculate it.

---

## Lamport clocks: one number that travels with the message

**First idea: each phone counts its own events.** This is not enough. Asha's counter may be at 57 while Bala's is at 3. Bala's reply gets the number 4, which is lower than the question's number.

**The fix: send the counter with every message, and make the receiver jump past it.** This gives three rules. Each machine keeps one number `t`, starting at 0:

1. **On any local event:** `t = t + 1`.
2. **On sending a message:** `t = t + 1`, and attach `t` to the message.
3. **On receiving a message that carries `t_msg`:** `t = max(t, t_msg) + 1`.

Rule 3 does the main work. If Asha's message carries 57, Bala's counter becomes 58, and his reply gets 59.

### The same chat with Lamport clocks

| Event | What happens | Calculation | Lamport time |
|---|---|---|---|
| `a1` | Asha writes a draft | 0 + 1 | **1** |
| `a2` | Asha sends `m1`, carrying 2 | 1 + 1 | **2** |
| `b1` | Bala receives `m1` | max(0, 2) + 1 | **3** |
| `b2` | Bala sends `m2`, carrying 4 | 3 + 1 | **4** |
| `c1` | Chitra sends `m3`, carrying 1 | 0 + 1 | **1** |
| `c2` | Chitra receives `m2` | max(1, 4) + 1 | **5** |
| `c3` | Chitra receives `m1` | max(5, 2) + 1 | **6** |

Chitra received `m2` (number 4) first and `m1` (number 2) later. Sorting by number puts the question before the reply. No phone looked at the time.

**The guarantee:** if `a → b`, then `L(a) < L(b)`, where `L` is the Lamport time. An effect always gets a bigger number than its cause.

### Making it a total order

Events `a1` and `c1` both have the number 1. To break ties, add the machine's name and compare the pair `(number, name)`: `(1, A)` comes before `(1, C)`.

Now every pair of events has an order, and every machine that sorts the same events gets the same list. Paxos builds its proposal numbers in the same way, using [`(counter, node_id)`](../01-consensus/01-evolution.md#how-it-actually-works).

### What a Lamport clock cannot tell you

Look at `c1` with number 1 and `a2` with number 2. The smaller number is not the cause of the larger one. Those two events are concurrent.

So the guarantee works in one direction only:

- If `a → b`, then `L(a) < L(b)`. **True.**
- If `L(a) < L(b)`, then `a → b`. **Not true.** They may be concurrent.

Sorting a chat does not need more than this. The next example does.

---

## Where one number is not enough: the shared cart

Riya and her brother share a food delivery cart. The cart is stored on two servers, Mumbai and Delhi. Both servers accept changes, and they copy changes to each other in the background.

The cart has `{dosa}`, and both servers have it. Then the link between the two cities slows down:

- Riya adds paneer through Mumbai. Mumbai now has `{dosa, paneer}`.
- Her brother adds naan through Delhi. Delhi now has `{dosa, naan}`.

When the servers sync, each one receives a cart that differs from its own. Suppose they compare Lamport times and keep the larger one. This policy is called **last writer wins (LWW)**. Both servers end up with the same cart, but either the paneer or the naan is gone, and nobody is told.

Neither person made a mistake, and neither had seen the other's change. The correct answer here is not "this one is newer". It is "**these two are concurrent, so do not throw either away**". One number cannot say that.

---

## Vector clocks: one number per machine

A Lamport clock mixes everybody's events into one number. A **vector clock** keeps them separate: one counter for each machine. Read it as "how many events from each machine I know about".

Each machine keeps a list `V`, with one entry per machine, all starting at 0:

1. **On any local event:** add 1 to **your own** entry.
2. **On sending:** add 1 to your own entry, and attach the whole list to the message.
3. **On receiving:** for every entry, keep the larger of yours and the message's. Then add 1 to your own entry.

### The same chat with vector clocks

The entries are in the order `[Asha, Bala, Chitra]`.

| Event | What happens | Vector |
|---|---|---|
| `a1` | Asha writes a draft | `[1, 0, 0]` |
| `a2` | Asha sends `m1` | `[2, 0, 0]` |
| `b1` | Bala receives `m1` | `[2, 1, 0]` |
| `b2` | Bala sends `m2` | `[2, 2, 0]` |
| `c1` | Chitra sends `m3` | `[0, 0, 1]` |
| `c2` | Chitra receives `m2` | `[2, 2, 2]` |
| `c3` | Chitra receives `m1` | `[2, 2, 3]` |

Look at `c2`. Chitra has not received anything from Asha yet, but her vector already says 2 for Asha. Bala's message carried that knowledge. Her phone can tell that Bala's reply depends on something from Asha.

### How to compare two vectors

Compare entry by entry:

- **Every entry of `X` is less than or equal to the same entry of `Y`, and at least one is smaller:** `X` happened before `Y`.
- **`X` is larger in one entry and `Y` is larger in another:** they are concurrent.

| Compare | Entry by entry | Result |
|---|---|---|
| `a2 = [2, 0, 0]` and `b2 = [2, 2, 0]` | 2 = 2, 0 < 2, 0 = 0 | `a2 → b2`: the question came before the reply |
| `a2 = [2, 0, 0]` and `c1 = [0, 0, 1]` | 2 > 0, 0 = 0, 0 < 1 | `a2 ∥ c1`: independent |

This time the guarantee works in both directions: `V(a) < V(b)` **exactly when** `a → b`.

### Fixing the cart

For stored data, we count **changes to one item** instead of all events, with one entry per server that accepts writes. This variation is called a **version vector**, and the comparison rule is the same. The entries here are `[Mumbai, Delhi]`.

| Step | Cart | Version |
|---|---|---|
| Starting cart, on both servers | `{dosa}` | `[1, 0]` |
| Riya adds paneer through Mumbai | `{dosa, paneer}` | `[2, 0]` |
| Her brother adds naan through Delhi | `{dosa, naan}` | `[1, 1]` |

`[2, 0]` is larger in the first entry, and `[1, 1]` is larger in the second. The versions are concurrent, so the servers keep both. The two values are called **siblings**.

The next time someone opens the cart, the app receives both siblings and merges them into `{dosa, paneer, naan}`. It saves the result through Mumbai with version `[3, 1]`. That is larger than both `[2, 0]` and `[1, 1]`, so it safely replaces them.

```mermaid
flowchart TB
    S["{dosa}<br/>[1, 0]"] --> P["{dosa, paneer}<br/>[2, 0]"]
    S --> N["{dosa, naan}<br/>[1, 1]"]
    P --> M["{dosa, paneer, naan}<br/>[3, 1]"]
    N --> M
```

Two details matter here:

- **The app must send back the version it read.** That is how the server knows what the user had seen. Without it, the server cannot tell an update from a conflict.
- **The clock finds the conflict. It does not solve it.** Merging is a decision for the application. For a cart, combining the items is reasonable, although a removed item can come back. For a bank balance, no simple merge is correct, so use [consensus](../01-consensus/02-why-consensus.md) and avoid the conflict.

### What it costs

A vector needs one entry for each machine that writes. With 3 servers, that is small. With one entry for each phone and crores of users, the vector can become larger than the data itself. So real systems keep one entry per server, or remove old entries.

??? info "One entry per server has its own problem"
    Suppose two users read the same version, and both save through Mumbai. The Mumbai entry counts both writes, but a plain version vector cannot record that the second user had not seen the first user's write. The system must then either lose one write or keep false siblings that pile up. **Dotted version vectors** (2010) fix this by also storing, for each value, exactly which write created it.

---

## Hybrid logical clocks: when you also need the real time

Lamport and vector clocks do not know what "7 pm" means. A database often needs that, for example to answer "show all balances as they were at 7:00 pm".

A **hybrid logical clock (HLC)** combines both ideas. Each timestamp is a pair `(l, c)`:

- `l` is the largest physical time this machine has seen so far, from its own clock or from any message.
- `c` is a small counter, used when `l` did not move forward.

It is a Lamport clock that follows the real time. Suppose server B's clock is 5 ms behind server A's:

| Event | Server's own clock (ms) | HLC `(l, c)` |
|---|---|---|
| A sends a message | 100 | `(100, 0)` |
| B receives it | 95 | `(100, 1)`: B's clock is behind, so keep 100 and add 1 to the counter |
| B sends a reply | 96 | `(100, 2)` |
| B does some work later | 103 | `(103, 0)`: B's clock has passed 100, so the counter starts again |

With plain clocks, B's reply would get 96, which is before the message it answers. With the HLC, the order is correct, and the value stays close to the real time. How close depends on how well the clocks are synchronised. The timestamp also stays small: the 2014 paper fits it in 64 bits, with 48 for the time and 16 for the counter.

What it gives up: like a Lamport clock, it **cannot detect concurrent events**.

---

## The limit: messages the system cannot see

Riya places an order, then phones her brother and says "I have ordered, now apply the coupon". He taps the button on his own phone, which uses a different server.

For the two people, the order is obvious. For the system, no message connects the two events, so it treats them as concurrent. The coupon may get the lower number. Lamport described this same problem, with a phone call, in the 1978 paper.

No logical clock can fix this, because it only knows about the messages it travels on. There are three ways out:

- **Pass the timestamp along.** For example, Riya's order gives her a link that includes its timestamp, and her brother's request carries it.
- **Use one central place** that numbers everything, and pay for the trip to it.
- **Use physical clocks with a known maximum error, and wait out that error.** Google Spanner does this.

---

## Where real systems use them

### One number, to reject or to sort

- **Raft terms.** Servers exchange their term number whenever they communicate, and a server with a smaller term moves up to the larger one. The Raft paper itself says that terms act as a logical clock. This is how an old leader finds out that it has been replaced.
- **Automerge** (a library for documents edited by many people, even offline). Every edit has an ID made of a counter and an actor ID. The larger counter wins, and ties are broken by actor ID. This is a Lamport timestamp, so all devices settle on the same result without a server.

### One number per server, to detect conflicts

- **Amazon Dynamo (2007).** The shopping cart is the example in its paper. A read returns the value with a *context*, which contains its vector clock, and the next write must send that context back. When the vector grows too long (the paper suggests about 10 entries), the oldest entry is removed. The paper also reports that during a 24-hour period, 99.94% of requests saw exactly one version. Conflicts were rare, but the system still had to handle them.
- **Riak** followed the same design, and added dotted version vectors in version 2.0.

!!! warning "Dynamo and DynamoDB are different systems"
    Amazon **DynamoDB**, the AWS service, does not use Dynamo's vector clocks. Each partition has one leader that orders the writes. See [Consensus in real systems](../01-consensus/03-real-world-systems.md#amazon-dynamodb).

### Time and counter together, to read a snapshot

- **CockroachDB** gives transactions HLC timestamps. When a read finds a value with a timestamp slightly ahead of its own, it cannot tell whether that value was written before or after the read began. The range of doubt is the maximum clock offset, 500 ms by default. If a node's clock differs from at least half of the other nodes by 80% of that limit, the node shuts itself down.
- **MongoDB** uses a *cluster time*, made of 32 bits for seconds and 32 bits for a counter. Every message carries the largest cluster time the sender knows. If you write to one server and then read from another, your session sends the time of your write, and the second server waits until it has caught up to that point.

### Paying for the real order instead

- **Google Spanner** uses GPS and atomic clocks in its data centres. Its clock returns a range, not a single time. In the 2012 paper, the possible error was between about 1 and 7 ms. Before confirming a commit, Spanner waits until that doubt has passed. This handles even the phone call example.
- **TiDB** asks one central service, the *timestamp oracle*, for every transaction's timestamp. Its value also has a time part and a counter part, but one service gives out all of them.

### Not using a logical clock

- **Cassandra** resolves conflicts by last writer wins, using physical timestamps. A write is then a single step, with no need to read the old version first. The cost is that concurrent writes to the same column are lost silently, and a machine whose clock is ahead can win when it should not. Because timestamps are kept for each column, two people changing *different* columns of a row do not conflict.
- **Kafka** gives each message in a partition a position number, called an offset. One leader per partition assigns it, so no clock is needed. There is no order across partitions.
- **A single Postgres primary** has one place that decides the order. The next section explains this.

---

## If clocks are so unreliable, why do `created_at` and `updated_at` work?

They are not perfectly accurate. They are good enough on one Postgres primary, for two reasons:

- **One clock.** With `DEFAULT now()`, every value comes from the same server. If its clock is 200 ms wrong, it is wrong by about the same amount for every row.
- **The timestamp does not decide anything.** When two transactions update the same row, a row lock makes the second one wait. The write-ahead log (the ordered record of all changes) fixes the order for replicas. The timestamp is only a label for people to read.

The same columns give wrong answers when we start using them to decide order:

- `now()` in Postgres is the time when the **transaction started**, not when it committed. If A starts first, B starts second and commits, and A then updates the same row, `updated_at` moves **backwards**.
- For the same reason, a job that runs `WHERE updated_at > last_seen` can miss a row whose transaction started earlier but committed after the job ran.
- After a failover, the new primary has its own clock.

To detect that someone else has changed a row, use a version number:

```sql
UPDATE orders
   SET address = 'Office', version = 8
 WHERE id = 1
   AND version = 7;   -- 0 rows updated means someone else changed it first
```

That `version` column is a small logical clock. It counts changes to one row and ignores the time.

---

## Choosing the right one

Start with the question you need to answer:

| What you need | Use | What it cannot do |
|---|---|---|
| Show people when something happened | Physical time | Decide which change came first across machines |
| One order that everyone agrees on, with causes before effects | Lamport clock with a node ID | Tell you whether two events were concurrent |
| Detect that two changes conflict | Vector clock or version vector | Stay small when there are many writers |
| Correct cause and effect, close to real time | Hybrid logical clock | Detect conflicts |
| The true real-time order, including phone calls | One central service, or clocks with a known error | Work without extra waiting |
| Order within one row, one partition or one database | A version number or the log position | Order anything outside it |

---

## Three things to remember

1. **Order comes from messages, not from time.** `a` happened before `b` only if information could have travelled from `a` to `b`. Everything else is concurrent.
2. **A Lamport clock orders everything but hides conflicts. A vector clock shows conflicts but costs one number per writer.**
3. **First check whether you need a logical clock.** If one machine already decides the order, use its order.

---

## Think it through

1. In the chat, Asha now receives Chitra's `m3` after sending `m1`, and then replies to it. Work out the Lamport and vector times of both new events. Which earlier events happened before her reply?
2. Two events have the Lamport times 10 and 11. What can you say for certain about them? What can you never conclude?
3. An app keeps notes that can be edited on a phone and a laptop while offline. You use last writer wins with Lamport clocks. The phone makes 50 small edits, and the laptop makes one important edit. Which one is likely to survive, and why?
4. In the cart example, the app forgets to send back the version it read. What can the server still detect, and what can it no longer detect?
5. A server's clock jumps one hour ahead for a moment, and then NTP corrects it. What happens to the HLC values of that server, and of the servers it talks to? How would you limit the damage?
6. Your service writes orders to a single Postgres primary, and somebody suggests adding vector clocks. What would you ask before agreeing?

---

## How the ideas arrived

| Year | What appeared | What it added |
|---|---|---|
| 1978 | Lamport, *Time, Clocks, and the Ordering of Events* | Happens-before, and one counter that respects it |
| 1983 | Parker and others, *Detection of Mutual Inconsistency* | Version vectors, to find conflicting copies of a file |
| 1988 | Fidge and Mattern, independently | Vector clocks, which capture happens-before exactly |
| 2007 | Amazon Dynamo | Version tracking in a large shopping cart system |
| 2010 | Dotted version vectors | Correct tracking when many clients write through one server |
| 2012 | Google Spanner | Physical clocks with a known error |
| 2014 | Hybrid logical clocks | Cause and effect in a timestamp close to real time |

## Read the originals

The order of this page, from the chat problem to happens-before, Lamport clocks and vector clocks, follows Martin Kleppmann's Cambridge lecture on logical time. It is the best next step if you prefer a video.

1. [Distributed Systems 4.1: Logical time](https://www.youtube.com/watch?v=x-D8iFU1d-o) (video), with the [lecture notes](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf), sections 3.3 and 4.1. Kleppmann.
2. [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), Lamport, 1978.
3. [Detection of Mutual Inconsistency in Distributed Systems](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2016/Papers/parker83detection.pdf), Parker and others, 1983.
4. [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf), 2007. Section 4.4 covers versions, and section 6.3 has the 99.94% figure.
5. [Spanner: Google's Globally-Distributed Database](https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf), 2012.
6. [Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases](https://cse.buffalo.edu/tech-reports/2014-04.pdf), Kulkarni and others, 2014. The HLC paper.

Sources for the systems above: [Raft paper](https://raft.github.io/raft.pdf) (section 5.1), [Automerge format](https://automerge.org/automerge-binary-format-spec/), [Riak causal context](https://docs.riak.com/riak/kv/2.2.3/learn/concepts/causal-context), [CockroachDB clock management](https://www.cockroachlabs.com/blog/clock-management-cockroachdb/) and [operational FAQs](https://docs.cockroachlabs.com/docs/stable/operational-faqs), [a review of the MongoDB cluster time paper](https://muratbuffalo.blogspot.com/2024/04/implementation-of-cluster-wide-logical.html), [TiDB timestamp oracle](https://docs.pingcap.com/tidb/dev/tso/), [Cassandra architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo).
