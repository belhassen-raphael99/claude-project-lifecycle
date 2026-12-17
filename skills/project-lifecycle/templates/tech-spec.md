# Technical specification

If the user has their own engineering or security checklist, apply it and link the result here.

## 1. Stack

| Part | Technology | Exact version | Checked on (source) | Why, and what was rejected |
|---|---|---|---|---|

## 2. Components and connections
One context diagram (users and external systems) and one component diagram (apps, database, jobs, storage). Mark the trust boundaries.

| From | To | Protocol | What travels | Authentication |
|---|---|---|---|---|

## 3. Critical flows
One sequence per flow where an error is expensive (sign-in, payment, signature, sending…), failure path included.

## 4. Data model

### <table>
Purpose, estimated rows after one year.

| Column | Type | Required | Default | Constraint | Meaning, allowed values |
|---|---|---|---|---|---|

- Keys and relations, with what happens on delete:
- Indexes, and the query each one serves:
- History or audit:

## 5. Access rules
Enforced on the server or in the database, not only on screen.

| Table or operation | Role | Read | Create | Update | Delete | Condition |
|---|---|---|---|---|---|---|

## 6. Operations (server actions, API, webhooks)

| Name | Called by | Input and validation | Output | Errors | Who may call it | Safe to repeat? |
|---|---|---|---|---|---|---|

## 7. Environments

| Environment | Location | Data | External systems | Who deploys, how |
|---|---|---|---|---|
| Development | | Fake | | |
| QA | | Anonymised copy | | |
| Production | | Real | | |

## 8. Secrets
Names and places only. Never a value.

| Name | Used by | Stored in | Environments | Owner | Renewal |
|---|---|---|---|---|---|

## 9. Data protection

| Data | Personal or sensitive? | Purpose and legal basis | Location | Who accesses it | Kept for | Deleted how |
|---|---|---|---|---|---|---|

## 10. Threats

| Threat | Where | Severity | Countermeasure | Test ID |
|---|---|---|---|---|

Consider: impersonation, tampering, denial of an action, data leak, overload, privilege escalation, injected instructions (AI).

## 11. Running it
Logs, alerts and who receives them, backups, restore test, what to do when the system is down.
