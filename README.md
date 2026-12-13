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
- **Linear API key** and **Figma token** — configure the `linear` and `figma` MCP servers
  in your user-level Claude Code config (this repo does not ship a `.mcp.json`).
  For anything else that needs them, copy `.env.example` to `.env` and fill it in.
  `.env` is gitignored, and the hooks block agents from reading it.

### First run
1. `npm test` — runs the hook tests in `tests/hooks/`; all must pass before you rely on
   the guardrails.
2. Fill in `.doc/product-definition.md` (vision, scope, acceptance criteria).
3. Run the **Setup** task from `.plan/000-backlog.md`. It scaffolds `frontend/` once
   (Next.js 16, Tailwind CSS v4, Vitest, Playwright). Agents never scaffold after that.
4. Add your product's tasks to `.plan/000-backlog.md`.

The dev loop driver that runs the agents end to end is not part of this template yet.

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
3. Execute the dev loop in your local environment.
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
