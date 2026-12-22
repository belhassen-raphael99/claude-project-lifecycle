# Test plan

Written from the approved version of the spec: ____ (version or date).

## Frame

| Field | Value |
|---|---|
| Test environment | Never production. What differs from production |
| Test data | Source, who prepares it, how it is reset between runs |
| Levels covered | Feature (one action) / process (several features in a row) / module / whole application |
| Techniques | Values at the limits, valid and invalid values, quick wide check after each delivery, free exploration |
| Start when | |
| Stop when | Example: one critical defect, or __ failed scenarios |

## Defect severity

| Level | Meaning |
|---|---|
| 1. Critical | Blocking: the action cannot be done |
| 2. High | The work continues through a workaround |
| 3. Medium | The work continues, with a nuisance |
| 4. Low | No effect on the work |

## Go-live threshold
Open defects of level 1: 0. Of level 2: __. Of levels 3 and 4: ≤ __ %.

## Delivery tests: coverage
One line per acceptance criterion and per non-functional requirement. Each business rule is tested below, at and above its limit. The verdict is pass, fail or not run, never "maybe".

| Test | Requirement ID | Type (automated / manual) | Result | Defect and severity |
|---|---|---|---|---|

Requirement IDs without a test:

## Detailed scenarios
For Must features, rules with a limit, and everything a person tests by hand. An automated test is its own script: its coverage line is enough.

### <CODE>-TS1: <scenario name>

| Field | Value |
|---|---|
| Requirement IDs | |
| Level and technique | |
| Starting state and data | |
| Related scenarios | |
| Result | Pass / fail |

One action per step. The expected result is exact: the text shown, the value stored.

| Step | Action | Expected result | Actual result | Status (pass / fail / not run) | Severity | Reproducible (Y / N) | Priority (high / medium / low) |
|---|---|---|---|---|---|---|---|

## Non-functional tests

| Requirement ID | Subject (performance, security, usability, reliability…) | Scenario and steps | Tool | Expected measure | Measured | Verdict |
|---|---|---|---|---|---|---|

## User acceptance tests (UAT)

Testers trained on:

| Business scenario | Requirement IDs | Tester | Pass / fail | Note |
|---|---|---|---|---|

## AI: evaluation set
See `evals.md`. Last run: date, score, regressions.

## Release decision
Go / No Go, decided by, on. Open defects accepted, with the reason:
