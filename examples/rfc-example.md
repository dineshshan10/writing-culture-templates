> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# RFC: Change the grain of customer_orders from one row per order to one row per order line
Status: Decided
Author: [Author name]
Decider: [Decider name]
Reviewers: Analytics ([Reviewer name]), Finance ([Reviewer name]), Platform ([Reviewer name])
Decision date: [YYYY-MM-DD]
Created: [YYYY-MM-DD]

## Recommendation (BLUF)
Change the grain of customer_orders to one row per order line, and ship a thin
order-level view on top for the dashboards that need it. Decide by [decision
date], so the January finance close reads the new grain.

## Problem
Three teams compute revenue three ways. Finance sums order_total from
customer_orders. Analytics sums qty * unit_price from order_lines joined to
orders. The two numbers differ by 2 to 4 percent every month, because
order_total is written at order time and never restated when a line is
cancelled. Every month-end ends in a reconciliation meeting. The mart is the
shared source of truth, and its grain is the thing everyone disagrees about.

## Goals and non-goals
Goals: one definition of revenue, readable from the mart without a join;
cancellations restated in the same place they are recorded.
Non-goals: changing the order service schema; changing finance's close process;
backfilling more than 24 months of history.

## Proposal
One row per order line. Columns: order_id, order_line_id, customer_id,
order_date, product_id, qty, unit_price, line_status. Revenue is defined once:
SUM(qty * unit_price) over lines where line_status = delivered. A view,
customer_orders_order_level, aggregates to one row per order for the four
dashboards that read order grain today. Backfill 24 months, costed at roughly
$400 in warehouse compute, run over one weekend with the old table kept
read-only for two weeks as a rollback.

## Alternatives
1. Keep order grain and fix order_total on cancellation: cheaper now, but every
   future consumer must know order_total is a snapshot, not a sum. The
   disagreement moves, it does not end.
2. Keep both tables and reconcile monthly: the status quo with a meeting
   attached. Costs four hours a month forever.
3. Do nothing: finance and analytics keep publishing different revenue
   numbers. The next audit asks which one is right, and we will not have
   an answer.

## Risks and open questions
- The four order-grain dashboards must move to the view before cutover —
  Owner: [Reviewer name] — Due: [YYYY-MM-DD]
- Backfill cost if history is messier than sampled — Owner: [Reviewer name] —
  Due: [YYYY-MM-DD]

## Decision (filled in by the decider, not the author)
Decided: Approved
Decider: [Decider name] — Date: [YYYY-MM-DD]
Rationale: One definition of revenue, readable without a join, is worth a
one-weekend backfill. The view protects the four dashboards.
Dissent: [Finance reviewer] wanted order grain kept for the close. Revisit if the
view and the mart disagree by more than 0.5 percent in the first close.
