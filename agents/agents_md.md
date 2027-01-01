# AGENTS.md

An `AGENTS.md` file contains standing instructions for a coding agent. Think of it as the onboarding notes you would give a developer joining your team.

## How Codex finds instructions

At session startup, Codex loads global guidance and looks for project instructions along the path from the repository root to the working directory. When instructions conflict, the file closer to the working directory takes precedence.

After editing `AGENTS.md`, restart the session to make sure the agent picks up the changes.

## What to include

Start with the project structure, common commands, conventions and verification steps. Add instructions as you notice recurring mistakes. For a procedure you use only on certain tasks, consider a [skill](skills.md).

## Example for a web project

```markdown
# Project guide

## Project structure
- Application code: src/
- Tests: tests/
- Architecture overview: docs/architecture.md

## Commands
- Install dependencies: pnpm install
- Start development server: pnpm dev
- Run tests: pnpm test
- Check types: pnpm typecheck

## Conventions
- Use the existing UI components in src/components/.
- Keep database access inside src/repositories/.
- Update API documentation when changing public endpoints.

## Verification
- For bug fixes, add a regression test when practical.
- Run checks relevant to the changed code.
- Report which checks passed and which could not run.
```
