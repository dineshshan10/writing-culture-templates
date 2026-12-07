> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# Data contract: shared events table (events)
Version: 1.2.0
Owner: events team — Contact: #events-oncall
Consumers: funnel dashboard, onboarding model, billing reconciliation
Status: Active

## Schema
| Column | Type | Nullable | Description |
|---|---|---|---|
| event_id | string | no | Globally unique event identifier. |
| event_type | string | no | One of signup, purchase, cancel. |
| event_ts | timestamp | no | UTC, ISO 8601. When the event happened. |
| user_id | string | no | The user the event belongs to. |
| amount_cents | integer | yes | Null unless event_type is purchase. |
| currency | string | yes | ISO-4217, three uppercase letters. |

## Semantics
One row per event, never per user and never per session. event_ts is the
time the event happened, not the time it was ingested. amount_cents is in
minor units: 100 means one dollar, not one hundred dollars.

## Quality rules
- event_id is never null and unique.
- event_type is always one of signup, purchase, cancel.
- event_ts is never in the future.
- amount_cents is zero or positive when present.

## Freshness SLA
Cadence: continuous, events land within 5 minutes of occurring.
Max staleness: 15 minutes. After that, consumers should treat the data as
broken and page #events-oncall.
Source column: event_ts.

## Volume bounds
Expected rows per day: 1,000,000 to 10,000,000 under normal operation.

## Change policy
Breaking (needs a version bump and notice): remove a column, rename a column,
narrow a type, remove an allowed event_type.
Non-breaking: add a nullable column, add an allowed event_type.

## Runbook
Runbook: events pipeline stale (linked from the freshness alert).
