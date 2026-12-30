# Check an instruction file

Free, no API key. The text you send is checked in memory and is not stored. Look for keys and passwords first and leave them out.

POST https://cwyz.com/api/v1/tools/agents-md with JSON:

```json
{
  "text": "<the whole file>",
  "agents": ["claude-code", "codex", "gemini", "antigravity", "copilot", "grok"],
  "lang": "en"
}
```

- `agents`: the ones used in this project. All of them when left out. `grok` is Grok Build, formerly Cursor.
- `lang`: `en` or `zh`, the language of the explanations.

Send the file without breaking its quotes, for example:

```bash
jq -n --rawfile text CLAUDE.md '{text: $text}' |
  curl -sS https://cwyz.com/api/v1/tools/agents-md -H 'Content-Type: application/json' -d @-
```

The answer is `{"code": 0, "data": {...}}`:

- `lines`, `bytes`, `tokens`: size of the shared file. `read`: the part of it each agent takes in, 1 is all.
- `issues[]`: `severity`, `line` in the text you sent, `what`, `fix`. `fixed` ones are already done in `files`.
- `files[]`: `name` and `text` of AGENTS.md and the short CLAUDE.md and GEMINI.md that point to it.
- `prompt`: instructions for shortening the file with the code at hand.

## What to do with the answer

1. When `read` is below 1 or there is a `long` issue, follow `prompt` yourself: you can see the code. Show the user what you would remove before you save.
2. Before you write `files`, read the CLAUDE.md, AGENTS.md and GEMINI.md that already exist. Rules that are only in one of them have to end up in the new set. Never overwrite a file whose content you haven't carried over.
3. Send the new AGENTS.md again and report the numbers before and after.

`code` other than 0 is a failure, and `message` says why. On HTTP 429 wait a second and retry.
