# Writing Culture Templates

Seven copyable templates for the docs a data team actually writes. Each template forces the decision: recommendation first, decider named, date named, non-goals written, alternatives with honest trade-offs.

AI made long docs cheap, so length no longer signals thought. A 20-page doc with no decider and no date is slop, however polished it reads. These templates are the fix.

## The seven templates

| Template | What it decides or records | When to write it |
|---|---|---|
| [RFC](templates/rfc.md) | Proposes what to decide and why, on something reasonable engineers could disagree on | Before a contested, cross-team, or expensive-to-reverse decision |
| [Design doc](templates/design-doc.md) | Describes how to build something already decided | After the decision, before implementation |
| [ADR](templates/adr.md) | Records one decision, permanently, next to the code | When a decision is accepted |
| [Runbook](templates/runbook.md) | The exact steps to diagnose and fix a known failure, at 3 AM, by someone tired | Before the failure happens, one per alert or known failure mode |
| [Postmortem](templates/postmortem.md) | What happened, why the system allowed it, and what changes so it does not repeat | After an incident, within days, while logs are fresh |
| [README](templates/readme.md) | What this repo or pipeline is, how to run it, and who owns it | With the repo, kept current as the system changes |
| [Data contract](templates/data-contract.md) | The producer's promise to consumers: schema, meaning, quality, freshness, ownership | Before a dataset gains its second consumer |

Keep the three decision artifacts separate: the RFC decides, the design doc describes how to build, the ADR records the decision forever. Conflating them is the most common failure.

## How to use them

1. Copy the template for the doc you need.
2. Fill it in order, top to bottom. Do not delete sections that do not apply: mark them not applicable, so a reviewer can see you considered them instead of wondering whether you forgot.
3. Ship the draft at 70 percent. Circulate when the recommendation, the decider, the date, and the alternatives are in place, and let review improve the rest. A doc polished for months is procrastination with better formatting.

## Examples

The [examples](examples/) folder holds one filled example per template, so you can see what good looks like instead of being told about it. The examples are illustrative: names, dates, and ticket numbers are placeholders. Replace them with real values before use.

- [RFC example: change the grain of a shared mart](examples/rfc-example.md)
- [Design doc example: backfill pipeline](examples/design-doc-example.md)
- [ADR example: use Iceberg for shared tables](examples/adr-example.md)
- [Runbook example: nightly pipeline failed](examples/runbook-example.md)
- [Postmortem example: revenue dashboard showed zero](examples/postmortem-example.md)
- [README example: orders pipeline](examples/readme-example.md)
- [Data contract example: shared events table](examples/data-contract-example.md)

## The one-minute slop test

Run this on any doc before you circulate it.

- A decider is named in the header. A person, not "the team".
- A decision date is named. A date, not "soon".
- The recommendation is in the first two lines. A reader who stops there still knows what you want.
- Non-goals are written down, including one a reviewer would otherwise ask about.
- At least two real alternatives, including "do nothing", with honest trade-offs.
- Every open question has a named owner and a date.

If any box is unchecked, the doc is not ready to circulate.

## Further reading

- The study behind these templates: [Writing Culture in Practice](https://muse.ai/s/writing-culture-in-practice-xkxy6x0xyxzxaxx4xwxu/ljkSinYZD5qTpS9a6qnMUJo6YZgfeykbsJw1gbI_EXE)
- Medium article: [link to be added after publish]
