# Shadowcut

Shadowcut finds the places where an app would behave differently after moving from PostgreSQL to Spanner's PostgreSQL interface, before the switch happens.

## Motivation

Spanner's PostgreSQL interface accepts the same SQL as Postgres, so a migration looks like it should "just work." But Spanner is a different system underneath. Some queries quietly return different rows, sort them in a different order, use a different time zone, or fail outright. Existing tools check whether the schema and data moved correctly. They don't check whether the *app* still behaves the same.

## What it does

Shadowcut answers one question: **will my app behave the same on Spanner, and if not, where and why?**

## An example

A page lists Wikipedia articles A to Z. On Postgres, a title starting with **Ö** sorts next to **O**. On Spanner, it sorts **after Z**. Both results are valid SQL output, so nothing errors, but users see a different list. Shadowcut catches this before migration, confirms it with live traffic, and labels the cause as a collation difference.

## How it works

```mermaid
flowchart LR
    App[App] --> Proxy[Shadow proxy]
    Proxy -->|serves reads| PG[(PostgreSQL)]
    Proxy -.->|same query, in background| SP[(Spanner)]
    PG -->|CDC| SP
    Proxy --> Cmp[Compare + classify<br/>root cause]
    Cmp --> Gate{GO / NO-GO}
```

- **Scan (before migration):** reads the schema and the app's SQL and flags risky patterns, each with an explanation and a suggested fix.
- **Shadow (during migration):** a proxy serves reads from Postgres as usual, runs the same query on Spanner in the background, compares the results, and classifies every mismatch by root cause (collation, ties, time zone, unsupported syntax, and more).
- **Gate (at switch time):** combines the evidence into a GO / NO-GO decision. Cutover and rollback are both crash-safe.
- **Explain (optional):** describes each mismatch in plain language and suggests a SQL rewrite when one exists.

## Results

Tested locally against the Spanner emulator with live Wikipedia edits as the source data:

- The scanner caught **every** real hazard in the test set (recall 1.00).
- Across 7 fault scenarios, including a crash mid-cutover, **0 writes were lost** and **0 were applied twice**.
- Most differences turned out to be boring and fixable once named: sorting, ties in "top N" lists, time zones, and unsupported syntax.

Full method and numbers: [docs/EXPERIMENTS.md](docs/EXPERIMENTS.md).

## Quick start

```bash
cp .env.example .env     # set WIKI_UA_CONTACT
./scripts/up.sh          # starts Postgres, the Spanner emulator, Kafka, and live ingest

go run ./cmd/shadowcut scan                 # readiness report
go run ./cmd/shadowcut shadow proxy         # shadow reads
go run ./cmd/shadowcut gate                 # GO / NO-GO
```

**Stack:** Go, PostgreSQL 16, Spanner (PGAdapter + emulator), Debezium, Kafka, Docker, Terraform.

## Limitations

- It only sees the queries it's shown. Code paths that never run are invisible.
- All results come from the Spanner emulator, not real Spanner, which can behave differently (for example, no realistic latency or hotspots).

More: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/LIMITATIONS.md](docs/LIMITATIONS.md) · [docs/HAZARDS.md](docs/HAZARDS.md) · [docs/DECISIONS.md](docs/DECISIONS.md)
