# Convert an MCP config

Free, no API key. The text you send is converted in memory and is not stored.

## Before you send anything

The config leaves the computer, so take the secrets out first: replace each key, token and password with `${NAME}` and remember which is which. Never send a real key. Put the values back into the result yourself, on the user's computer, and only where the app can't read a variable.

## Convert

POST https://cwyz.com/api/v1/tools/mcp-config with JSON:

```json
{
  "text": "<the config, JSON or TOML, from any app>",
  "target": "codex",
  "lang": "en"
}
```

- `target`: `claude-code`, `claude-desktop`, `codex`, `gemini`, `antigravity`, `copilot` (VS Code) or `grok` (Grok Build, formerly Cursor). To check a file, send the app it belongs to.
- `lang`: `en` or `zh`, the language of the explanations.

The answer is `{"code": 0, "data": {...}}`:

- `ok`: true when nothing is left for the user to solve.
- `text`: the new file with the servers only. `format` is `json` or `toml`. `written` of `found` servers are in it.
- `files`: where it goes, `user` for everything and `project` for one project. `list`: the command that shows what the app loaded.
- `issues[]`: `severity`, `line` in the text you sent, `server`, `what`, `fix`. `error` needs an answer from the user or the server's docs, `warning` deserves a look, `fixed` is already done in `text`.

## What to do with the answer

1. Read the target file if it exists, and back it up. Merge the new servers into it; never replace a file that holds other settings or servers.
2. Work through every `error` and `warning`. Look up a missing address or package on the server's own page instead of guessing.
3. Run `list`, or restart the app, and tell the user which servers loaded.

This checks how the file is written, not whether a server runs. `code` other than 0 is a failure, and `message` says why. On HTTP 429 wait a second and retry.
