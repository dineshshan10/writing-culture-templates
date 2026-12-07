> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# orders-pipeline
Nightly pipeline that builds the customer_orders mart. Owned by the data
platform team, read by analytics and finance.

## What it does
Reads orders and order lines from the source database, applies the
line-status rules, and writes customer_orders at one row per order line.
Runs nightly at 02:00 UTC. Revenue is defined once here: SUM(qty *
unit_price) over lines where line_status = delivered.

## How to run it
dbt build --select customer_orders
dbt test --select customer_orders
Verify: the freshness check in the orchestrator UI turns green, and the row
count is within 5 percent of the 30-day median.

## Layout
models/marts/customer_orders.sql — the mart, one row per order line.
models/staging/stg_orders.sql — source orders, cleaned.
models/staging/stg_order_lines.sql — source order lines, cleaned.
tests/ — the revenue reconciliation test lives here.
docs/adr/ — decisions, including ADR-0007 (Iceberg for shared tables).

## Configuration
Set SOURCE_DSN and WAREHOUSE_DSN in the environment. The contract for the
source tables lives in data-contracts/orders.yml. No secrets in this repo.

## Ownership
Owner: data platform team — On-call: #data-oncall — Last reviewed: [YYYY-MM-DD]

## Known limits
History older than 24 months is not backfilled. Late-arriving lines restate
the day they belong to, so yesterday's numbers can move by up to 0.5 percent.
