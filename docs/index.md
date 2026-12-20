---
hide:
  - navigation
  - toc
---

<div class="dsp-hero" markdown>

<div class="dsp-hero__text" markdown>

<p class="dsp-eyebrow">Open-source engineering notes</p>

# Distributed Systems Patterns

<p class="dsp-lead">Understand the core patterns behind distributed systems by starting with simple designs, watching where they fail, and working out the fix.</p>

[Start reading :lucide-arrow-right:](01-coordination-and-consistency/01-consensus/01-evolution.md){ .md-button .md-button--primary }
[Browse roadmap](#roadmap){ .md-button }

</div>

<div class="dsp-hero__art" aria-hidden="true">
<svg viewBox="0 0 320 280" role="img" xmlns="http://www.w3.org/2000/svg">
  <g class="dsp-links">
    <line x1="160" y1="56" x2="262" y2="124"/>
    <line x1="160" y1="56" x2="224" y2="226"/>
    <line x1="160" y1="56" x2="96" y2="226"/>
    <line class="dsp-link--cut" x1="160" y1="56" x2="58" y2="124"/>
  </g>
  <g class="dsp-beats">
    <line x1="160" y1="56" x2="262" y2="124"/>
    <line x1="160" y1="56" x2="224" y2="226"/>
    <line x1="160" y1="56" x2="96" y2="226"/>
  </g>
  <line class="dsp-partition" x1="84" y1="48" x2="126" y2="112"/>
  <g class="dsp-node dsp-node--leader"><circle cx="160" cy="56" r="26"/><text x="160" y="61">L</text></g>
  <g class="dsp-node dsp-node--ack"><circle cx="262" cy="124" r="22"/><text x="262" y="129">✓</text></g>
  <g class="dsp-node dsp-node--ack"><circle cx="224" cy="226" r="22"/><text x="224" y="231">✓</text></g>
  <g class="dsp-node"><circle cx="96" cy="226" r="22"/><text x="96" y="231">·</text></g>
  <g class="dsp-node dsp-node--down"><circle cx="58" cy="124" r="22"/><text x="58" y="129">✕</text></g>
  <text class="dsp-caption" x="160" y="272">3 of 5 agree, so the write commits</text>
</svg>
</div>

</div>

<p class="dsp-section-lead">In most system design material, patterns like consensus, sharding, and rate limiting show up as finished diagrams. You see the end result, not the bugs and dead ends that forced engineers to build them that way.</p>

<p class="dsp-section-lead">None of these ideas were invented cleanly on a whiteboard. They exist because simpler designs kept losing writes, double-charging customers, or silently diverging under partial failure. Walking through those failures is the fastest way to actually remember how the patterns work.</p>

<div class="dsp-compare" markdown>

<div class="dsp-compare__card" markdown>

<p class="dsp-compare__label">The usual way</p>

Pick an app — "Design WhatsApp", "Design Uber" — and walk through it end to end.

Useful practice, but there are hundreds of prompts, and memorizing full architectures doesn't transfer well when the next problem looks slightly different.

</div>

<div class="dsp-compare__card dsp-compare__card--ours" markdown>

<p class="dsp-compare__label">The approach here</p>

Focus on the recurring **hard problems** underneath those architectures. Understand why naive designs fail, how the pattern fixes them, and where real systems use it in practice.

Once you recognize the problem, it transfers to whatever you're designing next.

</div>

</div>

### Every system has only a few hard parts

Most of a real system is routine engineering: APIs, schemas, background workers, CRUD screens. Only a handful of problems are genuinely hard, and those are usually the ones that determine whether the system survives production. They also repeat across products that look nothing alike—payments, schedulers, databases, API gateways, and collaborative editors all run into the same underlying failure modes.

Most topics follow a loose structure—we adapt it whenever a subject calls for something different:

1. **The problem.** What actually breaks, and why the obvious fixes don't hold up.
2. **The software.** Which production systems solve this, and where the pattern sits inside them — so you know what to reach for instead of rebuilding it.
3. **The reuse.** How to recognize the same constraint in your own designs.

### Before you start

If you've built a backend service and worked with a relational database, you have the context you need. The topics don't require reading strictly in order, though Part 1 (especially consensus) gives useful context for everything that follows.

## The roadmap { #roadmap }

<p class="dsp-section-lead">Six areas, ordered roughly from low-level coordination up to user-facing collaboration.</p>

<div class="dsp-parts" markdown>

<div class="dsp-part dsp-part--1" markdown>

<div class="dsp-part__head" markdown="span">:lucide-handshake:{ .dsp-part__icon } <span class="dsp-part__num">Part 1</span> <span class="dsp-status dsp-status--live">In progress</span></div>

### [Coordination and consistency](01-coordination-and-consistency/README.md)

Keeping multiple machines in agreement when nodes crash and the network drops, delays, or reorders messages.

<p class="dsp-chips" markdown="span">[Consensus](01-coordination-and-consistency/01-consensus/01-evolution.md){ .dsp-chip .dsp-chip--done } [Leases and fencing tokens](01-coordination-and-consistency/02-leases-and-fencing/01-evolution.md){ .dsp-chip .dsp-chip--next } <span class="dsp-chip">Quorum reads and writes</span> <span class="dsp-chip">Logical clocks</span> <span class="dsp-chip">Two-phase commit vs sagas</span> <span class="dsp-chip">Transactional outbox and CDC</span> <span class="dsp-chip">Idempotency keys</span></p>

</div>

<div class="dsp-part dsp-part--2" markdown>

<div class="dsp-part__head" markdown="span">:lucide-database:{ .dsp-part__icon } <span class="dsp-part__num">Part 2</span> <span class="dsp-status">Planned</span></div>

### Data distribution and storage

Splitting data across machines, replicating it safely, and laying it out on disk so reads and writes stay fast.

<p class="dsp-chips" markdown="span"><span class="dsp-chip">Consistent hashing</span> <span class="dsp-chip">Sharding</span> <span class="dsp-chip">Replication models</span> <span class="dsp-chip">LSM trees vs B-trees</span> <span class="dsp-chip">Event sourcing</span> <span class="dsp-chip">Unique ID generation</span></p>

</div>

<div class="dsp-part dsp-part--3" markdown>

<div class="dsp-part__head" markdown="span">:lucide-dices:{ .dsp-part__icon } <span class="dsp-part__num">Part 3</span> <span class="dsp-status">Planned</span></div>

### Probabilistic and specialized data structures

Trading exactness for memory and speed when answering narrow questions at scale.

<p class="dsp-chips" markdown="span"><span class="dsp-chip">Bloom filters</span> <span class="dsp-chip">HyperLogLog</span> <span class="dsp-chip">Count-Min Sketch</span> <span class="dsp-chip">Merkle trees</span> <span class="dsp-chip">Geohashes and quadtrees</span> <span class="dsp-chip">Inverted indexes</span></p>

</div>

<div class="dsp-part dsp-part--4" markdown>

<div class="dsp-part__head" markdown="span">:lucide-gauge:{ .dsp-part__icon } <span class="dsp-part__num">Part 4</span> <span class="dsp-status">Planned</span></div>

### Reliability and traffic control

Keeping a slow dependency or a traffic spike from triggering a cascading outage.

<p class="dsp-chips" markdown="span"><span class="dsp-chip">Rate limiting</span> <span class="dsp-chip">Circuit breakers and retries</span> <span class="dsp-chip">Backpressure</span> <span class="dsp-chip">Gossip</span> <span class="dsp-chip">Caching</span></p>

</div>

<div class="dsp-part dsp-part--5" markdown>

<div class="dsp-part__head" markdown="span">:lucide-radio:{ .dsp-part__icon } <span class="dsp-part__num">Part 5</span> <span class="dsp-status">Planned</span></div>

### Real-time and messaging

Moving events across services with low latency, clear delivery guarantees, and proper failure handling.

<p class="dsp-chips" markdown="span"><span class="dsp-chip">Fan-out</span> <span class="dsp-chip">WebSockets and SSE</span> <span class="dsp-chip">Queues and dead-letter queues</span> <span class="dsp-chip">Delayed jobs</span></p>

</div>

<div class="dsp-part dsp-part--6" markdown>

<div class="dsp-part__head" markdown="span">:lucide-users-round:{ .dsp-part__icon } <span class="dsp-part__num">Part 6</span> <span class="dsp-status">Planned</span></div>

### Collaboration

Merging concurrent edits across clients—including offline edits—without losing work or diverging.

<p class="dsp-chips" markdown="span"><span class="dsp-chip">CRDTs vs operational transformation</span></p>

</div>

</div>

<p class="dsp-legend"><span class="dsp-chip dsp-chip--done">Available</span> <span class="dsp-chip dsp-chip--next">Coming next</span> <span class="dsp-chip">Planned</span></p>

<div class="dsp-cta" markdown>

Consensus is the best starting point—most of the later patterns either build on it or work around it.

[Start with consensus :lucide-arrow-right:](01-coordination-and-consistency/01-consensus/01-evolution.md){ .md-button .md-button--primary }
[:fontawesome-brands-github: View on GitHub](https://github.com/ssg721/distributed-systems-patterns){ .md-button }

</div>
