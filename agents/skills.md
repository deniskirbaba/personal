# Agent skills

A skill is a reusable guide for an AI agent. It tells the agent when to use it, which steps to follow and, optionally, what the result should look like.

If you keep giving an agent the same instructions for a recurring task, consider turning them into a skill.

## Where skills live

Each skill has a `SKILL.md` file and can include scripts, templates and reference documents.

- Personal skills can live in `~/.agents/skills/`.
- Project skills can live in `.agents/skills/` inside the repository.

## Progressive disclosure

The model typically sees a short description of each available skill. The agent loads the full instructions when it needs them.

1. The agent application (harness) provides a catalog with each skill’s name, short description and file path.
2. The model uses the request and catalog to choose a relevant skill.
3. The agent reads the skill’s `SKILL.md` through a tool. The instructions enter the model’s context for the task.
4. The agent reads supporting files from the skill directory as needed.

See also [AGENTS.md](agents_md.md) for standing project instructions.
