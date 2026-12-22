# Features: <module> (<CODE>)

One block per feature. Write "N/A: reason" where a section does not apply; never leave it empty.
IDs: feature `<CODE>-F1`, rule `<CODE>-R1`, acceptance criterion `<CODE>-F1-AC1`. Never reuse or renumber an ID: a merged or dropped requirement keeps its line, marked "retired, see <ID>".

## <CODE>-F1: <feature name>

| Field | Value |
|---|---|
| Need, in the client's words | |
| What it becomes | Process, data, screen, report, interface |
| Priority | Must / Important / Nice to have |
| Actors and permission needed | |
| Trigger | |
| Starting state | What must already be true |
| Data read / written | Tables of `02-tech-spec.md` |
| Screens, automations, integrations, messages | IDs |

### Behaviour, step by step
One action per step.

1. The actor does…
2. The system…

Result:

### States and transitions

| From | Event | Condition | To | Who may trigger it |
|---|---|---|---|---|

Not allowed:

### Business rules
One sentence per rule: "When <event>, the system…", "While <state>, the system…", "If <problem>, then the system…". Every threshold, delay, amount and rounding is a number. A missing mandatory field is validation (screen spec), not a business rule.

| ID | Rule | Value, and who can change it | Below the limit | At the limit | Above the limit |
|---|---|---|---|---|---|

### Edge cases and errors
Go through all of them: nothing to show, duplicate, two people at once, stopped halfway, retried, too late or never answered, cancelled, permission missing, external system down, very large volume, time zone and public holidays.

| Situation | What the system does | What the user sees (screen, message or text ID) |
|---|---|---|

### Acceptance criteria
One behaviour each, in business language. At least one success, one refusal, and the limits of every rule. A refusal, or the check of what an action recorded, is a criterion of this feature, not a new feature.

| ID | Given | When | Then | Covers |
|---|---|---|---|---|

## Reports of the module
IDs: `<CODE>-P1`.

| ID | Question it answers | Columns (source or formula) | Filters and sorting | Who sees it | Export |
|---|---|---|---|---|---|
