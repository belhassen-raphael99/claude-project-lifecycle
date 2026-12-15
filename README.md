<p align="center">
  <img src="assets/banner.svg" alt="project-lifecycle: a Claude skill to ship big projects like a pro" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a> · <a href="README.he.md">עברית</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-skill_%26_plugin-0f766e" alt="Claude Code skill and plugin">
  <img src="https://img.shields.io/badge/claude.ai-compatible-0f766e" alt="claude.ai compatible">
  <img src="https://img.shields.io/badge/license-MIT-14213d" alt="MIT license">
  <img src="https://img.shields.io/badge/docs-EN%20%C2%B7%20FR%20%C2%B7%20HE-14213d" alt="Docs in English, French and Hebrew">
</p>

---

**project-lifecycle** turns Claude into a disciplined project lead. It runs a large software or AI project through six phases, from the first client conversation to real adoption. Every phase produces a written deliverable, and Claude does not move on until you approve it.

The idea behind it is simple: **a mistake costs a document at the start, and a whole project at the end.**

## Why

AI coding agents are fast. Too fast, sometimes: they start writing code before anyone has agreed on what to build, who it is for, and how success will be measured. On a small feature, that is fine. On a client project, it is how budgets explode.

This skill brings back the classic project lifecycle used on enterprise IT projects, and adds the rules that AI projects need on top.

## The six phases

| # | Phase | What Claude does | Deliverable |
|---|---|---|---|
| 1 | **Initiation and specification** | Captures the need in the client's words, maps stakeholders, checks feasibility, sets SMART goals and KPIs, asks whether AI is even needed, chooses off-the-shelf or custom, writes HLD then DD, fixes the scope | `01-brief.md`, `02-spec.md` |
| 2 | **Build** | Work plan with dependencies, milestones and critical path. Builds data and permissions first, then server logic, then screens, then AI last | `03-work-plan.md` + code |
| 3 | **Testing** | Delivery tests against the spec, user acceptance tests (UAT), go-live threshold, AI evaluation set | `04-test-plan.md` |
| 4 | **Go-live preparation** | Data cleansing and migration, training, cutover plan, rollback plan, business continuity | `05-go-live.md` |
| 5 | **Go-live** | Runs the cutover step by step and stops at the first rollback criterion | Checked `05-go-live.md` |
| 6 | **Hypercare and adoption** | Measures real usage against the KPIs, fixes pain points, writes lessons learned | `06-lessons.md` |

Across all phases: an approval gate at the end of each one, a scope-change log checked against the SOW, and a planned-vs-actual checkpoint a quarter of the way through the build.

## Built-in rules for AI projects

- Check first whether the need calls for automation, a chatbot, an agent, or a human. Pick the simplest one that works.
- AI goes in **last**, with a non-AI fallback. If the model fails, the process keeps running.
- The model gets the minimum data it needs.
- Permissions are enforced in code, never in the prompt. *A prompt is a request, not a protection.*
- The agent proposes and a human approves, until it has proven itself.
- An evaluation set is created with the first AI feature and runs after every change.

## Install

### Claude Code, as a plugin (recommended)

```text
/plugin marketplace add belhassen-raphael99/claude-project-lifecycle
/plugin install project-lifecycle@project-lifecycle
```

### Claude Code, as a personal skill

```bash
git clone https://github.com/belhassen-raphael99/claude-project-lifecycle.git
```

```bash
cp -r claude-project-lifecycle/skills/project-lifecycle ~/.claude/skills/
```

To share it with your team on one project, copy the folder into `.claude/skills/` in that repository and commit it.

### claude.ai

Download [`dist/project-lifecycle.zip`](dist/project-lifecycle.zip), then upload it in **Settings → Capabilities → Skills**.

## Use it

Just describe the project. The skill triggers on phrases like *"new project"*, *"let's scope this"*, *"write the spec"* or *"plan the go-live"*. In Claude Code you can also call it directly:

```text
/project-lifecycle A delivery-tracking WhatsApp bot for a 40-store retail chain on Dynamics 365
```

Claude creates `docs/project/STATUS.md`, starts phase 1, and asks you the questions only the client can answer. It will not write production code until you approve the spec.

**Already mid-project?** Say so. Claude reads the code, records the real current phase, and rebuilds only the missing deliverables that matter next: scope, KPIs, test plan, rollback plan.

## What it creates in your project

```text
docs/project/
├── STATUS.md          current phase, approval gates, checkpoints
├── 01-brief.md        initiation, stakeholders, feasibility
├── 02-spec.md         goals, KPIs, AI or not, gap analysis, HLD, DD, SOW
├── changes.md         scope changes and their impact
├── 03-work-plan.md    tasks, dependencies, milestones, critical path, sprints
├── evals.md           AI evaluation set
├── 04-test-plan.md    delivery tests, UAT, go-live threshold
├── 05-go-live.md      migration, training, cutover, rollback, BCP
└── 06-lessons.md      KPIs vs results, lessons learned
```

## FAQ

**Is it only for AI projects?** No. The lifecycle works for any large software project. The AI rules simply switch on when the project has AI features.

**Does it slow me down?** On day one, a little. Over the project, it saves the weeks you lose rebuilding the wrong thing.

**Which language does it write in?** Yours. Deliverables follow the language of the conversation.

**Is it tied to a tech stack?** No. It works the same on Next.js and Supabase, on Azure and Dynamics 365, or anything else.

## Contributing

Issues and pull requests are welcome: new templates, better phase checklists, translations. Please keep `SKILL.md` short and concrete.

## License

[MIT](LICENSE)
