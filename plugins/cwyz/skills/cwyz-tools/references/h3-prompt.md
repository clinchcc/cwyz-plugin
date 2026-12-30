# Check a MiniMax H3 prompt

Free, no API key. The text you send is checked in memory and is not stored.

POST https://cwyz.com/api/v1/tools/h3-prompt-check with JSON:

```json
{ "prompt": "<the whole prompt>", "seconds": 10, "lang": "en" }
```

- `seconds`: length of the clip (4 to 15). Leave it out if unknown; then shots past the end and lines too long for the last shot can't be found.
- `lang`: `en` or `zh`, the language of the explanations.

```bash
jq -n --rawfile prompt prompt.txt '{prompt: $prompt, seconds: 10}' |
  curl -sS https://cwyz.com/api/v1/tools/h3-prompt-check -H 'Content-Type: application/json' -d @-
```

The answer is `{"code": 0, "data": {...}}`:

- `ok`: true when there are no errors. `errors`, `warnings`, `tips` are counts.
- `mode`: `ref` (six fields, with reference files), `base` (three fields) or null when it is neither.
- `refs`: how many pictures, videos and sounds the prompt expects.
- `shots[]`: `n`, `start`, `end`, `speech` (seconds its lines need).
- `issues[]`: `code`, `severity`, `lines`, `what`, `fix`, `auto` (already repaired in `fixed`), `source` (MiniMax's guide, or null for a tip from our own renders).
- `fixed`: the prompt after repairs to the notation only. `errorsLeft`: errors still in it.

## What to do with the answer

1. Take `fixed` and repair the remaining errors by following `fix`. Send it again until `errors` is 0.
2. Read the warnings. Shorten a line or lengthen its shot when speech does not fit.
3. Tips are advice. Follow them when the clip would gain, and keep what the user asked for.
4. Upload the reference files in the order of their numbers: `<Picture 1>` first.

`code` other than 0 is a failure, and `message` says why. On HTTP 429 wait a second and retry.
