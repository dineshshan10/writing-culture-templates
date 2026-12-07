> Illustrative example. Names, dates, and ticket numbers are placeholders. Replace them with real values before use.

# Postmortem: Revenue dashboard showed zero all morning
Status: Final
Severity: SEV-2
Incident window (UTC): [YYYY-MM-DD HH:MM] to [YYYY-MM-DD HH:MM]
Owner: [Owner name] — Incident commander: [Incident commander name] — Scribe: [Scribe name]
Review meeting: [YYYY-MM-DD]

## Summary
A column was renamed on a Friday. The pipeline stayed green all weekend
while the revenue dashboard sat at zero. Nothing had failed at the table
level, because the table still existed and still loaded. The dashboard was
fixed on Monday morning by pointing it at the new column name.

## Impact
The revenue dashboard showed zero from Friday afternoon to Monday morning.
No revenue was lost, the underlying data was fine, but every reader of the
dashboard saw zero for three days. Finance delayed the weekly report by a day.

## Timeline (UTC, from monitoring and logs, not memory)
- [YYYY-MM-DD HH:MM] — Column renamed in the source system (deploy log).
- [YYYY-MM-DD HH:MM] — Loader added the new column; the old column stopped
  receiving values. No alert fired (loader log).
- [YYYY-MM-DD HH:MM] — First dashboard refresh after the rename showed zero
  (dashboard history).
- [YYYY-MM-DD HH:MM] — A downstream reader reported the zero in chat, the first
  human to notice (chat log).
- [YYYY-MM-DD HH:MM] — Dashboard pointed at the new column. Resolved.

## Contributing factors
- The loader maps columns by name and keeps the old column when a rename
  happens, so the old column survived full of nulls instead of failing.
- No check watched whether a column was still receiving values; every check
  watched the table.
- Lineage was table-level, so the rename was invisible to it.
- No alert on the metric itself: revenue at zero is a failure, not a value.

## Detection
A human, three days later. Monitoring never fired, because the pipeline was
green and the query succeeded. The query summed nulls to zero, which is a
valid answer to a wrong question.

## Resolution
Pointed the dashboard at the new column. Temporary: the old column is still
in the table and will be dropped in a separate change.

## What went well
The underlying data was never wrong; the fix was a one-line change once
found. The loader logs made the cause obvious in minutes.

## What slowed us down
Nobody owned the dashboard as a product, so nobody was watching it. The
incident was found by a reader, not by any system.

## Where we got lucky
The rename happened on a Friday with no month-end close that weekend. A
close would have published the zero.

## Action items (3 to 5 max)
| Action | Type | Owner | Due | Ticket |
|---|---|---|---|---|
| Add a null-rate check on the revenue column | Detect | [Name] | [YYYY-MM-DD] | [ticket] |
| Add a revenue-equals-zero alert on the dashboard | Detect | [Name] | [YYYY-MM-DD] | [ticket] |
| Add column-level lineage for the top 10 metrics | Prevent | [Name] | [YYYY-MM-DD] | [ticket] |
| Assign a named owner to each shared dashboard | Process | [Name] | [YYYY-MM-DD] | [ticket] |
