# Specification

Whole-project view. The detail lives in `02-tech-spec.md`, `modules/<module>/` and `integrations/`.

## 1. SMART goals and KPIs
The KPI is the client's business result, not the quality of the product.

| Goal | KPI | Current value | Target | Date | How it is measured |
|---|---|---|---|---|---|

## 2. Does it need AI?

| Need | Automation / chatbot / agent / human | Why |
|---|---|---|

## 3. Off-the-shelf or custom

Estimated coverage of the need by an existing product: __ %
Decision:

### Gap analysis (if off-the-shelf)

| Requirement | Covered natively | Gap | Solution |
|---|---|---|---|

## 4. HLD: main processes
One flow per process, from trigger to result, with who acts at each step.

## 5. Modules
A feature is one function: one action, one result. A process chains several features. A module groups the processes of one business area. Never list a single feature as a module.

| Code | Module | Process served | Priority (Must / Important / Nice to have) | Release | Depends on |
|---|---|---|---|---|---|

### Roles and permissions

| Role | Module | Sees | Creates and changes | Approves | Never |
|---|---|---|---|---|---|

### Rules common to all modules
IDs: `ALL-R1`.

### External systems

| System | Purpose | Modules | Spec file |
|---|---|---|---|

## 6. Non-functional requirements
A number always goes with a precise action and a volume: "the monthly sales report, on 50,000 orders, opens in under 3 s", never "the system is fast".

| ID | Subject | Requirement | Condition (action, volume, device) | How it is tested |
|---|---|---|---|---|
| NFR-1 | Performance | | | |
| NFR-2 | Volume after one year | | | |
| NFR-3 | Security | Target level of a recognised standard (for example OWASP ASVS) | | |
| NFR-4 | Privacy | Applicable law, retention, location | | |
| NFR-5 | Availability, accepted data loss, recovery time | | | |
| NFR-6 | Accessibility | Target level (for example WCAG 2.2 AA) | | |
| NFR-7 | Languages, reading direction, currencies, time zone | | | |
| NFR-8 | Devices and browsers | | | |
| NFR-9 | Monthly running cost | | | |

## 7. Glossary

| Term | Meaning for this client |
|---|---|

## 8. SOW

### Included

### Not included

### What the client provides, and when

| Item | Owner | Date |
|---|---|---|

## 9. Client review
Approved version: ____ (version or date). Build and tests use this version only.

| Round | Date | Document | Comments | Approved by, on |
|---|---|---|---|---|
