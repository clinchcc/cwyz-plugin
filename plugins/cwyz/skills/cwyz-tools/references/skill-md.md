# Check a SKILL.md

Free, no API key. The text you send is checked in memory and is not stored.

## Check a file

POST https://cwyz.com/api/v1/tools/skill-md with JSON:

```json
{
  "text": "<the whole SKILL.md>",
  "target": "standard",
  "folder": "<name of the folder it is in, optional>",
  "files": ["scripts/run.sh"],
  "lang": "en"
}
```

- `target`: `standard` for claude.ai uploads and the Agent Skills standard (strict), `claude-code` for a skill used only in Claude Code, `codex` for one used in ChatGPT or Codex, `gemini` for Gemini CLI or Antigravity.
- `files`: paths inside the skill folder, relative to it. Optional; with it, files the text mentions but the folder lacks are reported.
- `lang`: `en` or `zh`, the language of the explanations.

Send the file without breaking its quotes, for example:

```bash
jq -n --rawfile text SKILL.md '{text: $text, target: "standard"}' |
  curl -sS https://cwyz.com/api/v1/tools/skill-md -H 'Content-Type: application/json' -d @-
```

The answer is `{"code": 0, "data": {...}}`:

- `ok`: true when nothing blocks the skill. `errors` and `warnings` are counts.
- `issues[]`: `code`, `severity`, `line`, `what` (the problem), `fix`, `source` (official page), `auto` (already repaired in `fixed`).
- `fixed`: the text after the repairs that do not change its meaning. `errorsLeft`: errors still in it.

## What to do with the answer

1. Save `fixed` over the file when it differs, and show the user the difference.
2. For each remaining issue, follow `fix`. Ask the user before you remove a field or rewrite the description: only they know what it should say.
3. Send the file again until `errors` is 0. Only then say it is fixed.

## Look up an error message

POST the same address with `{"error": "<the message or symptom>"}`. The answer lists `matches[]` with `means`, `why`, `fix` and `source`. An empty list means the message is not known: check the file instead.

`code` other than 0 is a failure, and `message` says why. On HTTP 429 wait a second and retry.
