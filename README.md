# AI4Dev Agent Files

A template for running an AI-driven product development loop with specialized agents.

Copy this repository to start a new product. It holds the source-of-truth instructions,
product docs, planning artifacts, guardrail hooks, and orchestration outputs that an
orchestrator, frontend, backend, QA, and security-review agent work from.

## What this repository is

- A coordination and governance repo for multi-agent delivery
- A place to keep product intent, architecture notes, backlog, and implementation plans aligned
- A contract handoff point for future backend implementation

## Current project focus

- Product: TBD — describe it in `.doc/product-definition.md`
- Scope: frontend-first, mock-data-driven user journeys; a backend only for tasks marked `stack:full`
- Delivery model: Orchestrator -> Frontend/Backend (when needed) -> QA -> Security review (optional)

## Quick start

### Prerequisites
- **Node.js 20 or later** — the guardrail hooks and their tests run on it.
- **Claude Code** — the primary runtime. Cursor and Copilot read the same rules through
  `.cursor/rules/index.mdc` and `.github/copilot-instructions.md`.
- **Linear API key** and **Figma token** (optional) — configure the `linear` and `figma`
  MCP servers in your user-level Claude Code config (this repo does not ship a `.mcp.json`).
  For anything else that needs them, copy `.env.example` to `.env` and fill it in.
  `.env` is gitignored, and the hooks block agents from reading it.

### First run
1. **Create your project** — copy this template into a new folder, run `git init`, and
   open it in Claude Code.
2. **Choose whether the guardrail hooks are on.** They are on by default; run `npm test`
   to check the hook tests in `tests/hooks/` pass before you rely on them. To start
   without them (as in the course's first session), create `.claude/settings.local.json`
   with `{ "disableAllHooks": true }` — it is gitignored; delete the line to turn them on.
3. **Fill in `.doc/` with the AI** — have Claude interview you, then fill in
   `.doc/product-definition.md` (vision, scope, acceptance criteria provable by a test),
   `.doc/glossary.md` (one singular term per concept), and `.doc/architecture.md`
   (keep its Frontend Constraints section).
4. **Plan the Setup task** — ask: *"Use the orchestrator agent to write a plan for the
   Setup task in .plan/000-backlog.md."* Answer the plan's Open Questions inside the file.
5. **Approve the plan** — change its `Status:` from `draft` to `active` yourself.
   That edit is the approval; agents never set it.
6. **Run the plan** — ask: *"Execute plan 001 with the frontend agent, then run the qa
   agent against the plan's Validation section."* Setup scaffolds `frontend/` once
   (Next.js 16, Tailwind CSS v4, Vitest, Playwright); agents never scaffold after that.
   Read `.orchestrate/qa-report.md`, move the task to `## DONE`, set the plan to `done`,
   and approve the commit.
7. **Add features** — add your product's tasks to `.plan/000-backlog.md` and repeat
   steps 4–6 for each one.

There is no dev loop driver yet: you run the loop from the main Claude Code session,
one step at a time, as above.

## Repository map

| Path | Purpose |
|---|---|
| AGENTS.md | Canonical operating rules and guardrails for all agents |
| CLAUDE.md | Loads AGENTS.md into Claude Code |
| .doc/ | Product and architecture source docs |
| .plan/ | Prioritized backlog and approved implementation plans |
| .claude/rules/ | Always-on coding and workflow constraints |
| .claude/skills/ | On-demand procedural playbooks |
| .claude/agents/ | Role definitions for orchestrator, frontend, backend, qa, and security-reviewer |
| .claude/hooks/ | Runtime guardrails that enforce boundaries and safety |
| .claude/settings.json | Wires the hooks and permission rules into Claude Code |
| tests/hooks/ | Tests for the guardrail hooks (`npm test`) |
| .orchestrate/ | Generated outputs from the latest dev-loop run (gitignored) |
| .env.example | Placeholder environment variables; copy to `.env` |
| .cursor/rules/index.mdc | Cursor entry point that points to AGENTS.md and the rules |
| .github/copilot-instructions.md | Copilot entry point that points to AGENTS.md and the rules |

## How work moves through this repo

1. Add or prioritize tasks in .plan/000-backlog.md.
2. Create or update an implementation plan in .plan/NNN-YYYY-MM-DD-topic.md.
3. Approve the plan (`Status: active`), then run the frontend (and backend, for
   `stack:full`) and QA agents from Claude Code.
4. Review generated artifacts in .orchestrate/:
   - PLAN.md mirror
   - api-contract.yaml
   - agent reports
   - qa-report.md
   - security-report.md (when the security stage ran)
   - trace.json
5. Validate acceptance criteria against .doc/product-definition.md.

## Guardrails

The hooks in `.claude/hooks/` run before tool calls and block:
- access to env/secret files (`.env`, `.env.*`, `.envrc`; `.env.example` is allowed)
- destructive shell commands (`rm -rf` in any flag order, `git push --force`,
  `git reset --hard`, `DROP TABLE`, `DELETE` without `WHERE`)
- writes outside an agent's allowed paths, when the dev loop sets `AGENT_ROLE`

They fail closed on unreadable input. Shell write detection is best effort; see the
comments in each hook.

## Source of truth and generated files

- Durable, hand-maintained sources:
  - .doc/
  - .plan/
  - .claude/rules/
  - .claude/skills/
  - AGENTS.md
- Generated, disposable artifacts:
  - .orchestrate/* (except .orchestrate/README.md, which documents the folder)
