# Extracting user prompts from Pi (pi-mono) session history

Pi is the coding agent from [badlogic/pi-mono](https://github.com/badlogic/pi-mono).

## Location & layout

- Sessions live in `~/.pi/agent/sessions/<encoded-cwd>/<ISO-timestamp>_<uuid>.jsonl`.
- Note the `agent` segment — it is **not** `~/.pi/sessions`.
- The directory name is the project cwd with `/` replaced by `-`, wrapped in leading/trailing `--`, e.g. `--Users-jane-Code-my-app--`.

## Detecting presence

```bash
ls ~/.pi/agent/sessions >/dev/null 2>&1 && echo "pi history found"
```

## File format

JSONL. Header line:

```json
{"type":"session","version":3,"id":"...","timestamp":"2026-05-19T08:44:35.443Z","cwd":"/path/to/project"}
```

Other line types: `message`, `model_change`, `thinking_level_change`.

## What counts as a user message

Lines with `.type == "message"` and `.message.role == "user"`. Pi uses a distinct `toolResult` role for tool output (unlike Claude Code), so `role == "user"` is clean. Content is an array of typed blocks:

```json
{"type":"message","timestamp":"2026-05-19T08:46:51.521Z",
 "message":{"role":"user","content":[{"type":"text","text":"what's the latest on the auth refactor?"}]}}
```

Extract the `text` blocks and join them.

## Timestamps

Per-line ISO-8601 `.timestamp`; session start in the header line and filename. File mtime works for recency filtering.

## Verified extraction command (last 30 days)

```bash
find ~/.pi/agent/sessions -name '*.jsonl' -mtime -30 -print0 | xargs -0 cat 2>/dev/null | \
jq -r 'select(.type=="message" and .message.role=="user")
       | .timestamp + "\t" + ([.message.content[]? | select(.type=="text") | .text] | join(" "))'
```
