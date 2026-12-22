---
name: project-lifecycle
description: Runs a large software or AI project end to end through a strict lifecycle (initiation and build-ready specification, build, testing, go-live preparation, go-live, hypercare and adoption), with a written deliverable and an explicit approval gate at every phase. Use when starting a new client or product project, or when the user says "new project", "let's start X", "scope this", "write the spec", "detail this module", "is it ready to build", "work plan", "go live", "ship to production", or before moving from one phase to the next. Do not use for an isolated bug fix or a small feature.
---

# Project lifecycle

This skill enforces a method, not a technology. Its principle: a mistake costs a document at the start and a project at the end. Every phase therefore produces a written deliverable, and the next phase starts only with the user's explicit approval.

Write every deliverable and every message in the user's language.

## Deliverables

Templates live in this skill's `templates/` folder. Copy each one into the project's `docs/project/` folder when its step starts, not before:

| Template | File in the project | Phase |
|---|---|---|
| status.md | STATUS.md | From the start |
| brief.md | 01-brief.md | 1 |
| spec.md | 02-spec.md | 1 |
| tech-spec.md | 02-tech-spec.md | 1 |
| decisions.md | decisions.md | 1 |
| integration-spec.md | integrations/`<system>`.md, one per external system | 1 |
| feature-spec.md | modules/`<module>`/features.md | 1 |
| screen-spec.md | modules/`<module>`/screens.md | 1, if the module has screens |
| automation-spec.md | modules/`<module>`/automations.md | 1, if the module has automations or agents |
| content.md | modules/`<module>`/content.md | 1, if the module sends or displays texts |
| changes.md | changes.md | Once phase 1 is approved |
| work-plan.md | 03-work-plan.md | 2 |
| evals.md | evals.md | 2, with the first AI feature |
| test-plan.md | 04-test-plan.md | 3 |
| go-live.md | 05-go-live.md | 4 |
| lessons.md | 06-lessons.md | 6 |

## Standing rules

1. **One phase at a time.** Read `docs/project/STATUS.md` before doing anything. If it does not exist, create it from `templates/status.md` and start at phase 1.
2. **No production code before the spec is approved.** Until `STATUS.md` shows phase 1 approved, write no production code. Throwaway prototypes are allowed if announced as such.
3. **One gate per phase.** At the end of a phase, present the deliverable, list what is still open, and ask: "Shall I approve phase N and move to phase N+1?" Without an explicit yes, stay in the phase.
4. **Never invent the need.** What only the client knows (goals, numbers, users, constraints), ask for. Write any value you propose as `ASSUMPTION (Q-n)`, right next to the value, and log question Q-n in `docs/project/decisions.md`. Remove the mark only once the answer is recorded. You may recommend an answer; only the user decides.
5. **What is not written will not happen.** Every dependency on the client side (access, data, people, dates) goes in the plan, with a date.
6. **Scope changes.** After phase 1 is approved, compare every new request with the SOW. If it falls outside, log it in `docs/project/changes.md` with its schedule and cost impact before doing it, and class it: Must (now), Important (next release), Nice to have (not planned).
7. **Quarter checkpoint.** A quarter of the way through phase 2, compare planned and actual in `STATUS.md` and propose corrective action if there is a gap.
8. **The spec is the only source.** If the build needs a behaviour, number or text the spec does not give, stop that part, log the question, get the answer, update the spec, then code. Never code first and document later.

## Phase 1: Initiation and specification

Goal: at the end of this phase, the build only executes. Work from the whole to the detail: brief, whole-project spec, technical spec, then one module at a time. Do not detail a module (1D) before 1A to 1C exist.

### 1A. Understand: `01-brief.md`

1. **Prepare.** Meet the people who decide and the people who do the work. See the current work done, on site or by screen share, and collect the real files.
2. **Initiation document.** Capture the need in the client's own words, then translate each need into what it becomes: process, data, screen, report, interface. Have the translation confirmed.
3. **Business case.** Follow every problem down to its cost in money, clients, growth or risk. Write the benefits as results for the organisation, never as functions of the system. Give the full cost, the client's own time included.
4. **Stakeholders and key users.** Who decides, who uses it every day, who will test it.
5. **Feasibility.** Are the schedule, goal and budget realistic? If not, say No Go and propose a reduced goal. Reference example: a promised 60% gain becomes 15 to 20% to start with.

### 1B. Decide: `02-spec.md`

1. **SMART goals and KPIs.** Every goal is quantified and dated. The KPI is set now, not at the end.
2. **Does it need AI?** For each need, classify it: deterministic automation, chatbot (answers), agent (acts through tools), or a human. Pick the simplest option that works.
3. **Off-the-shelf or custom.** If an existing product covers 70 to 80% of the need, configure it and specify only the gaps (gap analysis, gaps under 20 to 25%). Otherwise, build.
4. **HLD.** Main processes, list of modules with a short code each, roles, external systems. A module groups the processes of one business area; a single function is a feature, not a module.
5. **Non-functional requirements.** Security, privacy, performance, availability, accessibility, languages, cost: each with a number or a named standard, tied to a precise action.
6. **SOW.** What is included and, above all, what is not.

### 1C. Design the system: `02-tech-spec.md` and `integrations/`

Stack with exact versions checked at the source today, components and how they connect, critical flows, data model down to the column, access rules, operations, environments, where each secret lives (never its value), data protection, threats. One integration file per external system. If the user has their own engineering checklist, apply it.

### 1D. Detail each module (DD): `modules/<module>/`

1. **Analysis**: features, states, rules, edge cases, reports, automations.
2. **Design**: mockups of the key screens, approved by the user, then every screen in all its states, then the final texts.

How to write it:

- **Number every requirement** (`BIL-F1`, `BIL-R1`…) and keep the number for life: work plan and tests refer to it.
- **One fixed form per rule**: "When <event>, the system…", "While <state>…", "If <problem>, then…". Every rule with a number has examples below, at and above the limit.
- **One requirement, one behaviour.** A refusal case or a limit is an acceptance criterion of the requirement, not a new requirement. In steps, one action per step.
- **One fact, one place**; everywhere else, use its ID. Tables, access rights and secrets: technical spec. Limits, timeouts and errors of an external system: its integration file. Delays, retries and approvals of a job: `automations.md`. Anything sent to a person, internal alerts and approval requests included, and texts shared by several screens: `content.md`. A text shown on one screen only: `screens.md`.
- **Depth follows risk.** Detail everything the builder could otherwise invent: numbers, delays, states, errors, texts, permissions. Do not describe what is obvious or what the code will say better. A section that does not apply says "N/A" and why.

**How much up front?** Under about 3 months of work, detail every module before the build. Beyond that, do 1A to 1C for the whole project, then 1D release by release: a spec written years ahead is out of date before it ships.

### 1E. Hunt the gaps

For each module, reread as a builder who may not ask anything. Look for: vague words (fast, simple, some, a few, if needed, etc.), missing numbers, states without an exit, reminders or approvals without an end, errors without a text, terms used in two senses, rules that contradict each other, data nobody fills in. For every date and every status, ask what happens when the date arrives and when nothing moves for too long: forgotten automations hide there. Log every gap as a question in `decisions.md`, however many there are.

Then ask the user at most 5 of them per pass, one at a time, starting with those that change the most other answers (country and law, languages, roles, money), each with 2 to 4 options and your recommendation. When the answer is a number, say which single number you need, what it feeds, and give two or three reference points. Record the answer as a decision, update the spec, and run another pass until nothing is left.

### Definition of ready

A module is ready to build when every line is true:

- [ ] Every feature has its trigger, steps, states, rules, edge cases and acceptance criteria.
- [ ] Every rule, delay and limit is a number, with examples at the limit.
- [ ] Every screen has its fields, validation, states and exact texts.
- [ ] Every automation has its schedule and time zone, protection against running twice, approval and expiry, failure handling and kill switch.
- [ ] Every external system it uses has an integration file, checked in the official documentation, with access obtained or dated.
- [ ] Every message and legal text is written.
- [ ] Its tables, access rules and operations are in the technical spec.
- [ ] No open question and no `ASSUMPTION` left for this module.
- [ ] The user approved it, and the date is in `STATUS.md`.

Gate: the client has read the spec, commented (plan at least two rounds) and approved it, and the approved version is noted in `02-spec.md`; every module of the first release is ready. The approved spec is then the reference for build, tests and any dispute over scope.

## Phase 2: Build

Deliverable: `docs/project/03-work-plan.md`, then the code.

1. **Work plan.** Write the working assumptions first: what the plan takes for granted, and what moves if it proves false. Then tasks in groups, each with start, end, effort, role and dependencies; milestones; the critical path and its total duration. Flag the critical-path tasks: those are the ones to watch. Every task names the spec IDs it delivers and its success criterion. Score the risks and prepare the highest ones.
2. **Environments.** At least Development, QA and Production. Never test on production.
3. **Sprints of 2 to 3 weeks**, each delivering one process that works end to end.
4. **Ready before built.** Before starting a module, run the definition of ready again: answers, prices, versions and external systems may have changed since phase 1. If a line fails, do not start this module; list what is missing, and work on another one that is ready.
5. **Build order, for each process:**
   1. Data and permissions: model, migrations, permissions enforced in the database (for example row-level security). A wrong data model is paid for during the whole project.
   2. Server logic: business rules, interfaces, automated tests.
   3. Screens: one complete flow, then the next.
   4. AI last, where it saves real time, with a non-AI fallback.

**AI rules, non-negotiable:**

- The model gets the minimum data it needs.
- Permissions are checked in code, never left to the prompt. A prompt is a request, not a protection.
- At first the agent proposes and a human approves. Read-only until proven.
- Action caps, a log of every action, least privilege.
- If the model fails or does not answer, the process continues without it.
- An evaluation set (`docs/project/evals.md`) is created with the first AI feature.

## Phase 3: Testing

Deliverable: `docs/project/04-test-plan.md`.

1. **Frame**: tests are written from the approved version of the spec. Set the environment, the data, the severity scale and the stop rule before the first test.
2. **Delivery tests**: we check every requirement in the spec, by its ID. A requirement without a test is not delivered. Each business rule is tested below, at and above its limit. Must features and risky rules get a step-by-step scenario: one action per step, exact expected result. Each non-functional test names its tool.
3. **User acceptance tests (UAT)**: a checklist for the client, written in business language. Train the key users before they test.
4. **Go-live threshold** set in advance: zero critical defects, minor defects under a set rate (for example 2 to 3%).
5. **AI**: the evaluation set runs after every change of prompt, model or data. A regression blocks the release.
6. **Release decision**: Go or No Go, written with the open defects accepted.

Gate: UAT signed off by the client.

## Phase 4: Go-live preparation

Deliverable: `docs/project/05-go-live.md`.

1. **Data migration** after data cleansing. A repeatable script, dry-run on a copy.
2. **Training**: a short guide per role.
3. **Cutover**: date, time, steps, owner of each step.
4. **Rollback**: how to go back, and until when it is possible.
5. **Business continuity (BCP)**: how the organisation keeps working if the system goes down.

## Phase 5: Go-live

Run the cutover step by step, ticking `05-go-live.md`. As soon as a rollback criterion is met, report it and ask for the decision.

## Phase 6: Hypercare and adoption

1. Measure real usage against the phase 1 KPIs. A system delivered but not used is not a success.
2. Fix the pain points users report.
3. For AI: track answer quality and cost.
4. Close with `docs/project/06-lessons.md`: what worked, what failed, what to do differently.

## Taking over a project already in progress

If the project exists without these documents, do not start over. Read the code and what exists, write `STATUS.md` with the real current phase, then rebuild only the missing deliverables that matter for what comes next (first: SOW, KPIs, test plan, rollback plan). If a spec exists but is thin, keep it, and bring each module to the definition of ready before its next build.
