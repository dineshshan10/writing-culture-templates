> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# ADR-0007: Use Iceberg for shared tables
Date: [YYYY-MM-DD]
Status: Accepted
Deciders: [Decider name], [Platform engineer]

## Context
Shared tables are read by four teams and written by two pipelines. Delta
lacked the partition evolution we need for the events table, and its
time-travel semantics differ from what our backfill tooling assumes. The
warehouse team already runs Iceberg for two tables. The decision affects
every shared table, so it is expensive to reverse.

## Decision
We will use Apache Iceberg as the table format for all shared tables.
New shared tables are created as Iceberg. Existing shared tables migrate
on their next scheduled change, not in a big bang.

## Alternatives considered
Stay on Delta: rejected, partition evolution and time travel keep biting us.
Hudi: rejected, stronger for streaming upserts we do not have, and nobody
on the team has run it.

## Consequences
Good: partition evolution without rewrites; snapshot-based time travel our
backfill tooling already understands; one format for all shared tables.
Bad: the team must learn Iceberg maintenance (compaction, snapshot expiry);
our oldest Spark job needs a version bump before it can read Iceberg.
Watch: table sizes after six months; whether compaction keeps up.

## Revisit if
Iceberg maintenance costs more than one day a week, or a second team asks
for a format we cannot serve.
