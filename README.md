# Distributed Systems Patterns

Understand the core patterns behind distributed systems by starting with simple designs, watching where they fail, and working out the fix.

**Read it online:** https://ssg721.github.io/distributed-systems-patterns/

Each pattern starts with a simple design that fails, walks through the obvious fixes and why they fall apart, and derives the actual mechanism step by step. From there, it looks at how production systems like etcd, Kafka, Spanner, and CockroachDB use it.

## Contents

**Part 1: Coordination and consistency**

- **Consensus**
    1. [How consensus evolved: Paxos, PBFT, Raft](docs/01-coordination-and-consistency/01-consensus/01-evolution.md)
    2. [Why consensus? A story](docs/01-coordination-and-consistency/01-consensus/02-why-consensus.md)
    3. [Consensus in real systems](docs/01-coordination-and-consistency/01-consensus/03-real-world-systems.md)
- **Leases and fencing tokens**
    1. [How leases and fencing evolved](docs/01-coordination-and-consistency/02-leases-and-fencing/01-evolution.md)
    2. Why leases and fencing tokens? A story *(coming next)*
    3. Leases and fencing in real systems *(coming next)*
- Quorum reads and writes *(planned)*
- Logical clocks *(planned)*
- Two-phase commit vs sagas *(planned)*
- Transactional outbox and CDC *(planned)*
- Idempotency keys *(planned)*

The full roadmap is on the [home page](docs/index.md).

## Running the site locally

The site is built with [Zensical](https://zensical.org) from the Markdown in `docs/`, configured in `zensical.toml`. Zensical needs Python 3.11 or newer.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

Then open http://localhost:8000.

## Publishing

Every push to `main` builds the site and publishes it to GitHub Pages through `.github/workflows/deploy.yml`.
