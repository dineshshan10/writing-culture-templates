> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# Runbook: Nightly pipeline failed — customer_orders stale
Owner: Data platform on-call
Last verified: [YYYY-MM-DD] (by: [Name], how: real incident)
Severity: SEV-2 if the 07:00 freshness check fails; SEV-3 before that
Linked from: alert "customer_orders freshness breached", alert "nightly DAG failed"

## Symptom
The customer_orders freshness check is red, or the nightly DAG shows failed.
Dashboards reading customer_orders show yesterday's numbers.

## First 5 minutes
1. What changed? Check the last 24 hours of deploys and config changes:
   airflow dags list-runs -d nightly_customer_orders --limit 5
   Expected: the last run failed at the extract step, not the load step.
2. Check the source database is reachable:
   psql $SOURCE_DSN -c "SELECT 1;"
   Expected: 1. If it times out, the source is down, not the pipeline.
3. Check the last successful run time in the orchestrator UI.

## Diagnosis
- If the extract step failed with a connection error → Mitigation 1
- If the load step failed with a schema error → Mitigation 2
- If nothing matches → Escalate

## Mitigation 1: Source unreachable, retry the extract
1. airflow dags trigger nightly_customer_orders --conf '{"step": "extract"}'
2. Watch the extract step turn green, then the freshness check within 30 minutes.
Risk: none, the extract is idempotent. Stop if: the retry fails twice → Escalate.

## Mitigation 2: Schema changed upstream
1. Diff the source schema against the contract:
   dbt run --select customer_orders --full-refresh --dry-run
2. Do NOT force the load. A forced load writes bad rows into the shared mart.
Risk: a forced load corrupts downstream numbers. Stop if: the diff shows a
renamed or dropped column → Escalate to the mart owner.

## Escalate
Page: data platform lead — Channel: #data-oncall
Say: symptom, start time, what you tried, current state.

## Verify
Freshness check green, and row count within 5 percent of the 30-day median.

## After
Paste the timeline into the incident thread. File a ticket for the real fix.
Update this runbook if any step was wrong.
