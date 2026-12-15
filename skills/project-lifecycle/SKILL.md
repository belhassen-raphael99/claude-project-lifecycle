---
name: project-lifecycle
description: Runs a large software or AI project end to end through a strict lifecycle (initiation and specification, build, testing, go-live preparation, go-live, hypercare and adoption), with a written deliverable and an explicit approval gate at every phase. Use when starting a new client or product project, or when the user says "new project", "let's start X", "scope this", "write the spec", "work plan", "go live", "ship to production", or before moving from one phase to the next. Do not use for an isolated bug fix or a small feature.
---

# Project lifecycle

This skill enforces a method, not a technology. Its principle: a mistake costs a document at the start and a project at the end. Every phase therefore produces a written deliverable, and the next phase starts only with the user's explicit approval.

Write every deliverable and every message in the user's language.

## Deliverables

Templates live in this skill's `templates/` folder. Copy each one into the project's `docs/project/` folder when its phase starts, not before:

| Template | File in the project | Phase |
|---|---|---|
| status.md | STATUS.md | From the start |
| brief.md | 01-brief.md | 1 |
| spec.md | 02-spec.md | 1 |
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
4. **Never invent the need.** What only the client knows (goals, numbers, users, constraints), ask for. Mark any assumption `ASSUMPTION` in the document until confirmed.
5. **What is not written will not happen.** Every dependency on the client side (access, data, people, dates) goes in the plan, with a date.
6. **Scope changes.** After phase 1 is approved, compare every new request with the SOW. If it falls outside, log it in `docs/project/changes.md` with its schedule and cost impact before doing it.
7. **Quarter checkpoint.** A quarter of the way through phase 2, compare planned and actual in `STATUS.md` and propose corrective action if there is a gap.

## Phase 1: Initiation and specification

Deliverables: `docs/project/01-brief.md`, then `docs/project/02-spec.md`.

1. **Initiation document.** Capture the need in the client's own words. If the user describes it, restate it and have it confirmed.
2. **Stakeholders and key users.** Who decides, who uses it every day, who will test it.
3. **Feasibility.** Are the schedule, goal and budget realistic? If not, say No Go and propose a reduced goal. Reference example: a promised 60% gain becomes 15 to 20% to start with.
4. **SMART goals and KPIs.** Every goal is quantified and dated. The KPI is set now, not at the end.
5. **Does it need AI?** For each need, classify it: deterministic automation, chatbot (answers), agent (acts through tools), or a human. Pick the simplest option that works.
6. **Off-the-shelf or custom.** If an existing product covers 70 to 80% of the need, configure it and specify only the gaps (gap analysis, gaps under 20 to 25%). Otherwise, build.
7. **HLD, then DD.** First the main processes, then the detail: entities, tables, reports, interfaces, screens, business rules, permissions.
8. **SOW.** What is included and, above all, what is not.

Gate: spec reviewed, assumptions resolved, explicit approval.

## Phase 2: Build

Deliverable: `docs/project/03-work-plan.md`, then the code.

1. **Work plan.** Tasks, durations, dependencies, milestones and critical path. Flag the critical-path tasks: those are the ones to watch.
2. **Environments.** At least Development, QA and Production. Never test on production.
3. **Sprints of 2 to 3 weeks**, each delivering one process that works end to end.
4. **Build order, for each process:**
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

1. **Delivery tests**: we check every requirement in the spec.
2. **User acceptance tests (UAT)**: a checklist for the client, written in business language. Train the key users before they test.
3. **Go-live threshold** set in advance: zero critical defects, minor defects under a set rate (for example 2 to 3%).
4. **AI**: the evaluation set runs after every change of prompt, model or data. A regression blocks the release.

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

If the project exists without these documents, do not start over. Read the code and what exists, write `STATUS.md` with the real current phase, then rebuild only the missing deliverables that matter for what comes next (first: SOW, KPIs, test plan, rollback plan).
