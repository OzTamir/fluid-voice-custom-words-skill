# Extracting user prompts from OpenAI Codex CLI session history

## Location & layout

- Sessions live in `~/.codex/sessions/YYYY/MM/DD/rollout-<ISO-timestamp>-<uuid>.jsonl` — date-partitioned directories, session start timestamp in the filename.

## Detecting presence

```bash
ls ~/.codex/sessions >/dev/null 2>&1 && echo "codex history found"
```

## File format

JSONL. The first line is `session_meta`:

```json
{"timestamp":"...","type":"session_meta","payload":{"id":"...","timestamp":"...","cwd":"/path/to/project","originator":"codex-tui","cli_version":"0.142.5","source":"cli"}}
```

Subsequent lines: `{"timestamp":..., "type":"response_item"|"event_msg"|"turn_context", "payload":{...}}` with payload types like `message`, `user_message`, `agent_message`, `reasoning`, `token_count`.

## What counts as a user message

The cleanest signal: lines with `type == "event_msg"` and `payload.type == "user_message"`; the raw text is in `payload.message` (a string):

```json
{"timestamp":"2026-07-01T15:40:15.534Z","type":"event_msg","payload":{"type":"user_message","kind":null,"message":"I'm gonna build a project where ..."}}
```

(Alternative: `response_item` lines with `payload.role == "user"` and `payload.content[].type == "input_text"` — but these also carry AGENTS.md and environment-context injections; prefer `event_msg`.)

## Critical filter: subagent sessions

Many rollout files are **internal subagent** sessions whose "user messages" are machine-generated. Check the first line's `session_meta.payload.source`:

- `"cli"` or `"exec"` → real human session, include.
- an object like `{"subagent": {...}}` → internal, **skip the whole file**.

Also skip user_message text that starts with `#` (AGENTS.md dumps) or `<environment_context>`.

## Timestamps

Per-line ISO-8601 `.timestamp`, session start in `session_meta` and in the filename. File mtime also works for recency filtering.

## Verified extraction command (last 30 days)

```bash
find ~/.codex/sessions -name 'rollout-*.jsonl' -mtime -30 -print0 | xargs -0 -I{} sh -c \
  'head -1 "{}" | jq -e ".payload.source == \"cli\" or .payload.source == \"exec\"" >/dev/null && \
   jq -r "select(.type==\"event_msg\" and .payload.type==\"user_message\")
          | select(.payload.message | test(\"^(#|<environment_context>)\") | not)
          | .timestamp + \"\t\" + .payload.message" "{}"' 2>/dev/null
```
