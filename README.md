# CWYZ plugin for Claude Code and Codex

[中文说明](README.zh-CN.md) · [cwyz.com](https://cwyz.com) · [MCP server](https://cwyz.com/mcp) · [Privacy](https://cwyz.com/privacy-policy)

One install gives your AI agent the CWYZ library: 1,400+ ready-made agent skills, 220+ step-by-step tutorials, and free checkers for the files agents depend on. Say what you want done. Your agent finds the skill or tutorial, installs it and does the work.

## Install

**Claude Code**

```sh
claude plugin marketplace add clinchcc/cwyz-plugin
claude plugin install cwyz@cwyz
```

Start a new session, run `/mcp`, choose **cwyz** and sign in.

**Codex**

```sh
codex plugin marketplace add clinchcc/cwyz-plugin
codex plugin add cwyz@cwyz
codex mcp login cwyz
```

If the terminal says `codex: command not found` and you have the ChatGPT app on a Mac, use the copy inside it: `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`.

You sign in on cwyz.com in your browser. There is no key to copy. The checkers and the beginner lessons work without an account.

## Try it

- *Find a CWYZ skill that turns a photo into a dance video, and install it.*
- *I'm new to AI agents. Where do I start?*
- *Is my CLAUDE.md too long? Fix it.*
- *My SKILL.md won't upload. What's wrong with it?*
- *Move my MCP servers from Claude Code to Codex.*

## What's inside

| Part | What it does | Account |
| --- | --- | --- |
| `cwyz` skill | Finds and installs skills, follows tutorials and real cases, answers questions with sources | free account |
| `cwyz-learn` skill | Teaches you AI agents from zero, one lesson at a time | not needed for the free lessons |
| `cwyz-tools` skill | Checks `SKILL.md`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, MCP configs and MiniMax H3 prompts | not needed |
| `cwyz` MCP server | `search`, `read_content`, `list_skills`, `get_skill`, `ask`, `account` at `https://cwyz.com/api/mcp` | free account |

In Claude Code you can call a skill by name: `/cwyz:cwyz`, `/cwyz:cwyz-learn`, `/cwyz:cwyz-tools`. In Codex: `$cwyz`, `$cwyz-learn`, `$cwyz-tools`.

## What it costs

The plugin is free. A new account starts with 10 credits and gets 1 more for each daily check-in.

| | |
| --- | --- |
| Browsing the skill list, installing free skills, all checkers | free |
| A search that finds something | 1 credit |
| Reading a tutorial or case in full | 1 credit the first time, then free |
| `ask` | free within the daily quota |
| Paid skills and member articles | need a purchase or a [membership](https://cwyz.com/membership) |

Your agent is told to ask before it spends more than 3 credits on one request.

## Privacy and safety

- The plugin has no hooks and runs nothing in the background. It is a server address and text files you can read here.
- Your sign-in is kept by Claude Code or Codex, not in this repository.
- The checkers send the text you check to cwyz.com, where it is checked in memory and not stored. To keep a file on your computer, use the [web versions](https://cwyz.com/tools), which check it in your browser.
- A skill is code from the internet. Your agent is told to read it before running it, and you should look too.

## Update or remove

```sh
# Claude Code
claude plugin marketplace update cwyz && claude plugin update cwyz@cwyz
claude plugin uninstall cwyz@cwyz

# Codex
codex plugin marketplace upgrade cwyz && codex plugin add cwyz@cwyz
codex plugin remove cwyz@cwyz
```

## Other agents

Cursor, VS Code, ChatGPT and any other MCP client: add `https://cwyz.com/api/mcp`. Setup for each is in [cwyz-mcp](https://github.com/clinchcc/cwyz-mcp). If your agent has no MCP, use [cwyz.com/skill.md](https://cwyz.com/skill.md).

## Layout

```text
.claude-plugin/marketplace.json     Claude Code marketplace
.agents/plugins/marketplace.json    Codex marketplace
plugins/cwyz/
  .claude-plugin/plugin.json        Claude Code manifest
  .codex-plugin/plugin.json         Codex manifest
  .mcp.json                         MCP server address, shared
  skills/                           the three skills, shared
```

To try a local copy: `claude --plugin-dir ./plugins/cwyz`.

## License

The files in this repository are [MIT](LICENSE). Skills and tutorials on cwyz.com have their own terms, shown on each page.
