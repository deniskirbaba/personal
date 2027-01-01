# Engineering notes

I keep my notes, examples and tools for machine learning and AI agents here. I plan to add robotics notes as well.

## AI agents

| Topic | What you'll find |
| --- | --- |
| [AGENTS.md](agents/agents_md.md) | How Codex finds project instructions, with a sample guide for a web app |
| [Agent skills](agents/skills.md) | How to turn a recurring task into a skill and when an agent loads its instructions |
| [Model Context Protocol](agents/mcp.md) | How apps discover tools and pass results to the model. Includes MCP server setup for Codex |
| [Tool search and progressive disclosure](agents/tool-search.md) | How an agent picks one of 100 functions, what the schemas cost in tokens and how to defer loading in the Responses API |

[CodexBar](https://github.com/steipete/CodexBar) is a utility for Codex users.

## Machine learning

- [Dataset quality](ml/datasets.md) — how to check labels, filters and the mix of examples in a dataset.
- [Distributed training](ml/distributed-training.md) — what each GPU stores with DDP, ZeRO and FSDP.

## Developer tools

- [Python](engineering/python.md) — type hints, docstrings and logging.
- [Terminal](engineering/terminal.md) — how to install zsh plugins and inspect Linux kernel messages.
