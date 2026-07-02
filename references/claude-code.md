# Extracting user prompts from Claude Code session history

## Location & layout

- Sessions live in `~/.claude/projects/<encoded-cwd>/<session-uuid>.jsonl` — one JSONL file per session.
- The directory name encodes the project's working directory with `/` (and `.`) replaced by `-`, e.g. `-Users-jane-Code-my-app`.

## Detecting presence

```bash
ls ~/.claude/projects >/dev/null 2>&1 && echo "claude code history found"
```

## File format

JSONL, one event per line. Relevant line types: `user`, `assistant` (plus `mode`, `file-history-snapshot`, and other bookkeeping lines to ignore).

A real user prompt looks like:

```json
{"type":"user","uuid":"...","timestamp":"2026-06-30T09:20:49.066Z","isMeta":null,
 "message":{"role":"user","content":"I want to write a new blog post about ..."}}
```

## What counts as a user message

- Lines with `.type == "user"` AND `.message.content` is a **string** (occasionally an array containing `{"type":"text","text":...}` items).
- **Exclude**:
  - Lines where `isMeta` is `true`.
  - `type:"user"` lines whose `message.content` is an array of `{"type":"tool_result",...}` — these are tool results, not human input.
  - String content starting with `<command-name>`, `<local-command-stdout>`, or `<local-command-caveat>` — slash-command echoes and harness caveats.
  - Content containing `<system-reminder>` blocks (harness-injected).

## Timestamps

Each line has an ISO-8601 `.timestamp`. For coarse filtering, file mtime works too (`find -mtime -30`).

## Verified extraction command (last 30 days)

```bash
find ~/.claude/projects -name '*.jsonl' -mtime -30 -print0 | xargs -0 cat | \
jq -r 'select(.type=="user" and (.isMeta|not) and (.message.content|type=="string"))
       | select(.message.content | test("^<(command-name|local-command)") | not)
       | .timestamp + "\t" + .message.content' 2>/dev/null
```

To also capture array-form text prompts, add a second pass:

```bash
find ~/.claude/projects -name '*.jsonl' -mtime -30 -print0 | xargs -0 cat | \
jq -r 'select(.type=="user" and (.isMeta|not) and (.message.content|type=="array"))
       | .timestamp as $ts
       | [.message.content[] | select(.type=="text") | .text] | join(" ")
       | select(length > 0 and (test("^<(command-name|local-command)") | not))
       | $ts + "\t" + .' 2>/dev/null
```

## Volume note

Heavy Claude Code users can have hundreds of megabytes of transcripts. Extract to a temp file first, then analyze — do not pipe entire histories into model context. Consider deduplicating lines and dropping messages longer than ~2000 chars (usually pasted logs/code, not dictated speech).
