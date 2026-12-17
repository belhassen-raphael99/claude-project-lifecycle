# Integration: <external system>

One file per external system. Check every fact in the official documentation and note the link and date.

| Field | Value |
|---|---|
| Purpose, features that use it | IDs |
| Owner of the account, who pays | |
| Contact on the other side | |
| Documentation checked | Link, version, date |
| Connection | API / webhook / file / manual |
| Authentication | Method, scopes (least privilege), expiry and renewal |
| Secret | Name and storage place, never the value |
| Test environment | What it can and cannot reproduce |
| Limits | Rate, quota, size |
| Cost | Plan, unit price, estimate at the planned volume |
| Legal | Data location, processor agreement, consent, platform rules |

## Data exchanged

| Direction | Trigger | Our field | Their field | Transformation | Personal data? |
|---|---|---|---|---|---|

Source of truth when both sides differ:

## Calls

| Operation | Request | Success | Errors to handle | Timeout |
|---|---|---|---|---|

## When it fails

| Case | What the system does | What the user sees |
|---|---|---|
| Unavailable or too slow | | |
| Refused (expired access, missing right) | | |
| Limit reached | | |
| Same event received twice | | |
| Events out of order or lost | | |

How the organisation works without it:

## Setup
Steps, in order, and who does each one. How to disconnect and what happens to the data.

## Adding another connector of the same kind
What is common, what is specific, files and settings to touch.

## Acceptance criteria

| ID | Given | When | Then |
|---|---|---|---|
