---
name: cwyz-tools
description: Free checks for agent files, no account needed. Use when a SKILL.md fails to upload or never triggers, when CLAUDE.md, AGENTS.md or GEMINI.md got long or is ignored, when an MCP config has to move to another app or does not load, or before rendering a MiniMax H3 video prompt.
---

# CWYZ checkers

Four free checks over plain HTTP. No account, no key, no credits.

| Problem | Read |
| --- | --- |
| A `SKILL.md` is refused, missing or never triggers | [skill-md.md](references/skill-md.md) |
| `CLAUDE.md`, `AGENTS.md` or `GEMINI.md` is long, ignored, or has to serve several agents | [agents-md.md](references/agents-md.md) |
| An MCP config has to move to another app, or does not load | [mcp-config.md](references/mcp-config.md) |
| A MiniMax H3 prompt before rendering | [h3-prompt.md](references/h3-prompt.md) |

## Before you send a file

The text goes to cwyz.com, is checked in memory and is not stored. Take out keys, tokens and passwords first and put them back afterwards on this computer. If the file is confidential, ask the user before you send it, or send them to the web page: https://cwyz.com/tools checks these files in the browser without sending them.

## After the check

1. Show the user what is wrong in plain words, worst first.
2. Back up the file, then save the repaired text. Don't change meaning without asking.
3. Send it again until no errors are left, and only then say it is fixed.
