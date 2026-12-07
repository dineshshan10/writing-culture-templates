> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# Design doc: Backfill pipeline for the customer_orders grain change
Status: Approved
Author: [Author name]
Decider: [Decider name]
Reviewers: [Mart owner], [Analytics reviewer]
Decision date: [YYYY-MM-DD]

## Summary (BLUF)
A one-off backfill that rebuilds customer_orders at order-line grain for the
last 24 months, then cuts over. It reuses the existing nightly pipeline
shape, runs over one weekend, and keeps the old table read-only for two weeks.

## Context
RFC ([decision date]) decided the grain change: one row per order line, revenue defined
once as SUM(qty * unit_price) over delivered lines. The four order-grain
dashboards move to the new order-level view first ([Analytics reviewer], by [YYYY-MM-DD]).

## Goals and non-goals
Goals: 24 months of history at line grain; zero downtime for readers; a
rollback that takes under an hour.
Non-goals: restating numbers older than 24 months; changing the order service;
real-time backfill.

## Design
Overview: a dated backfill DAG, backfill_customer_orders, with three steps:
extract order lines from the source, apply the line-status rules, write to
customer_orders_v2, then swap the view.
Contracts and data model: target table customer_orders_v2, one row per order
line, columns order_id, order_line_id, customer_id, order_date, product_id,
qty, unit_price, line_status. Grain: one row per order line, keyed on
(order_id, order_line_id). Revenue: SUM(qty * unit_price) where line_status
= delivered.
Error and edge states: late-arriving lines land in the next run and restate
that day; cancelled lines keep their row with line_status = cancelled, never
deleted; a line with no matching order goes to a quarantine table and pages
the owner.
Rollout and rollback: run Saturday 02:00, validate row counts and revenue
against the old table within 0.5 percent, swap the view, keep the old table
read-only for two weeks. Rollback: point the view back at the old table.
Cost: about $400 of warehouse compute for the full backfill; $60 a month
ongoing, same as today.
Testing: backfill 7 days first, compare revenue to the old table line by
line; a 1 percent sample checked by hand.

## Alternatives considered
Backfill in place on the live table: rejected, readers would see partial
history mid-run. Rebuild from the raw event log instead of the source:
rejected, the log only goes back 13 months.

## Open questions
- Quarantine threshold: page on 1 failed line or 100? — Owner: [Author name] —
  Due: [YYYY-MM-DD]

## Decision (filled in by the decider)
Approved — Decider: [Decider name] — Date: [YYYY-MM-DD]
