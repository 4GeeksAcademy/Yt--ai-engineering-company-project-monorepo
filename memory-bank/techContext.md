# Technical context: TrackFlow monorepo

## Repository state

This repository is a project template organized as a monorepo. At the start of this milestone it has documentation and folders, but no runnable company applications or root workspace runner. Do not claim that a runtime, framework, database, or test suite exists unless the repository later confirms it.

The only package metadata currently identified is `packages/shared/package.json` for the private `@repo/shared-types` package. Its manifest has no scripts configured.

## Architecture and placement

- Put frontend applications under `uis/`; the assignment names `uis/website` and `uis/backoffice`.
- Put APIs and backend services under `services/`.
- The root README recommends a centralized FastAPI API as the initial backend approach, but no such application exists yet. Treat this as guidance, not an implemented architecture.
- Read the relevant folder README before adding application code. The `uis/` README describes `website` as public-facing and `backoffice` as internal; the `services/` README places APIs and background workers there.
- Do not create applications as part of the current agent-infrastructure milestone.

## Agent configuration

Keep coding-agent configuration separate from product code:

- Root `AGENTS.md` defines the repository-wide workflow.
- `.agents/rules/` contains scoped development rules.
- `.agents/skills/` contains reusable coding-agent procedures.
- `memory-bank/` stores project, technical, and progress context.

These are distinct from the product directories `/agents` and `/skills`.

## Constraints and unknowns

- The company operates in the United States and Spain, so do not assume one country's processes apply to both.
- The briefing does not specify a chosen application stack for future products; ask before adding one.
- Preserve the CEO-name inconsistency recorded in [`projectbrief.md`](./projectbrief.md) until clarified.
- Keep each change within the current milestone and follow existing folder guidance.
