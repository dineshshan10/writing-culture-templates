# Data contract: [dataset name]
Version: [semver]
Owner: [team] — Contact: [channel or handle]
Consumers: [known downstream models, dashboards, services]
Status: Draft | Active | Deprecated

## Schema
| Column | Type | Nullable | Description |
|---|---|---|---|
| | | | |

## Semantics
[What each meaningful column means, in business terms. Units, timezones,
allowed values.]

## Quality rules
- [Rule as a testable assertion, e.g. order_id is never null and unique.]

## Freshness SLA
Cadence: [daily / hourly / continuous]
Max staleness: [after this, consumers should treat the data as broken]
Source column: [the timestamp freshness is measured on]

## Volume bounds
Expected rows per day: [min to max under normal operation]

## Change policy
Breaking (needs a version bump and notice): remove column, rename column,
narrow a type, tighten an allowed-values list.
Non-breaking: add a nullable column, add an allowed value.

## Runbook
[Link to the runbook for this dataset.]
