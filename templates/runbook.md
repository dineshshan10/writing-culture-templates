# Runbook: [Alert name, exactly as it appears in the notification]
Owner: [team or person]
Last verified: YYYY-MM-DD (by: [name], how: drill / real incident)
Severity: [when this is SEV-1 / SEV-2 / SEV-3]
Linked from: [alert names]

## Symptom
[What you see that means you are in the right runbook.]

## First 5 minutes
1. What changed? [deploys, config, flags, upstream status — one link or command]
2. [Fastest check, with the expected healthy result]
3. [Next check]

## Diagnosis
- If [signal A] → Mitigation 1
- If [signal B] → Mitigation 2
- If nothing matches → Escalate

## Mitigation 1: [Cause]
1. [Exact command]
2. [Verification after this step]
Risk: [what this can make worse] — Stop if: [condition] → Escalate

## Escalate
Page: [role] — Channel: [channel]
Say: symptom, start time, what you tried, current state.

## Verify
[Signals that show it is resolved, with thresholds.]

## After
[Timeline, ticket for the real fix, update this runbook.]
