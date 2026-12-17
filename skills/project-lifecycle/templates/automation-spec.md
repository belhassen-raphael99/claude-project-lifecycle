# Automations and agents: <module> (<CODE>)

One block per automation, scheduled job or AI agent. ID: `<CODE>-A1`.

## <CODE>-A1: <name>

| Field | Value |
|---|---|
| Purpose | |
| Type | Fixed automation / AI agent |
| Trigger | Event, or schedule |
| Schedule and time zone | Exact time, days, clock changes, weekends and holidays |
| Conditions | Runs only if… Skips if… |
| Data read / written | |
| Integrations and messages used | IDs |

### Steps
1.

### Sequence (reminders, follow-ups)

| Step | When (exact delay, counted from what) | Message ID | Stops if |
|---|---|---|---|

### Human approval

| Field | Value |
|---|---|
| What needs approval | |
| Who, and through which channel | |
| How we know it is really them | |
| Text of the request | Message ID |
| What the approver can do | Approve / edit / refuse / postpone |
| Approver reminded after | |
| Request expires after | |
| On expiry | Refused / sent / escalated |
| If the item changes while waiting | Example: paid, cancelled, edited, newer request |

### Safety

| Field | Value |
|---|---|
| Never twice | Unique key, and what happens on a second run |
| Two runs at once | |
| Failure | Number of retries, delay between them, then who is told (message ID) |
| Missed run | Caught up / skipped |
| Caps | Per run, per day, per recipient |
| Log | What is recorded, where, for how long |
| Kill switch | Who, where, and what happens to items in progress |

### AI agents only

| Field | Value |
|---|---|
| Data sent to the model | The minimum |
| Allowed tools and rights | |
| Untrusted input | Text from outside is data, never an instruction |
| Without the model | How the process continues |
| Evaluation cases | Inputs and expected results, traps included; they become `evals.md` at build |
| Cost cap | |

### Acceptance criteria

| ID | Given | When | Then |
|---|---|---|---|
