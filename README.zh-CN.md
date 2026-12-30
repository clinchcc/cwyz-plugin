# CWYZ 插件（Claude Code 和 Codex）

[English](README.md) · [cwyz.com](https://cwyz.com/zh) · [MCP 服务](https://cwyz.com/zh/mcp) · [隐私](https://cwyz.com/zh/privacy-policy)

装一次，你的 AI Agent 就能用上 CWYZ 的内容：1,400 多个现成技能、220 多篇一步步的教程，还有几个免费的文件检查工具。你说想做什么，Agent 去找对应的技能或教程，装好，把事做完。

## 安装

**Claude Code**

```sh
claude plugin marketplace add clinchcc/cwyz-plugin
claude plugin install cwyz@cwyz
```

新开一个会话，输入 `/mcp`，选 **cwyz**，登录。

**Codex**

```sh
codex plugin marketplace add clinchcc/cwyz-plugin
codex plugin add cwyz@cwyz
codex mcp login cwyz
```

终端提示 `codex: command not found`，而你的 Mac 上装了 ChatGPT 应用：把 `codex` 换成应用自带的 `/Applications/ChatGPT.app/Contents/Resources/codex-cli/bin/codex`。

登录在浏览器里的 cwyz.com 完成，不用复制 Key。检查工具和入门课不登录也能用。

## 装好后可以这样说

- 「在 CWYZ 找一个能让照片跳舞的技能，装上。」
- 「我没用过 AI Agent，从哪开始学？」
- 「我的 CLAUDE.md 是不是太长了？帮我改好。」
- 「我的 SKILL.md 传不上去，哪里有问题？」
- 「把 Claude Code 里的 MCP 服务搬到 Codex。」

## 里面有什么

| 部分 | 做什么 | 账号 |
| --- | --- | --- |
| `cwyz` 技能 | 找技能、装技能，照着教程和案例做事，回答问题并附来源 | 免费账号 |
| `cwyz-learn` 技能 | 从零教你用 AI Agent，一次一课 | 免费课不用登录 |
| `cwyz-tools` 技能 | 检查 `SKILL.md`、`CLAUDE.md`、`AGENTS.md`、`GEMINI.md`、MCP 配置和 MiniMax H3 提示词 | 不用 |
| `cwyz` MCP 服务 | `search`、`read_content`、`list_skills`、`get_skill`、`ask`、`account`，地址 `https://cwyz.com/api/mcp` | 免费账号 |

想直接点名：Claude Code 里用 `/cwyz:cwyz`、`/cwyz:cwyz-learn`、`/cwyz:cwyz-tools`，Codex 里用 `$cwyz`、`$cwyz-learn`、`$cwyz-tools`。

## 要花钱吗

插件免费。新账号送 10 积分，每天签到再得 1 积分。

| | |
| --- | --- |
| 看技能列表、装免费技能、所有检查工具 | 免费 |
| 搜索，搜到内容才算 | 1 积分 |
| 读一篇教程或案例全文 | 第一次 1 积分，以后免费 |
| `ask` 提问 | 每天的额度内免费 |
| 付费技能、会员文章 | 单买或[会员](https://cwyz.com/zh/membership) |

一次请求要花超过 3 积分时，Agent 会先问你。

## 隐私和安全

- 插件没有钩子，不在后台运行任何东西，只有一个服务地址和几份文字说明，都能在这里看到。
- 登录信息由 Claude Code 或 Codex 保存，不在这个仓库里。
- 检查工具会把你要查的文字发到 cwyz.com，在内存里查完，不保存。不想让文件离开电脑，就用[网页版](https://cwyz.com/zh/tools)，它在你的浏览器里检查。
- 技能是网上来的代码。Agent 会先读再运行，你也看一眼。

## 更新和卸载

```sh
# Claude Code
claude plugin marketplace update cwyz && claude plugin update cwyz@cwyz
claude plugin uninstall cwyz@cwyz

# Codex
codex plugin marketplace upgrade cwyz && codex plugin add cwyz@cwyz
codex plugin remove cwyz@cwyz
```

## 其他 Agent

Cursor、VS Code、ChatGPT 和其他支持 MCP 的工具：添加 `https://cwyz.com/api/mcp`，各家的写法见 [cwyz-mcp](https://github.com/clinchcc/cwyz-mcp)。不支持 MCP 的，用 [cwyz.com/skill.md](https://cwyz.com/skill.md)。

## 许可

仓库里的文件用 [MIT](LICENSE) 许可。cwyz.com 上的技能和教程各有自己的条款，写在各自页面上。
