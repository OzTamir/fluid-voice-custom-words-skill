# Extracting user prompts from OpenCode session history

## Location & layout

- Modern OpenCode stores everything in a single SQLite database: `~/.local/share/opencode/opencode.db`.
- Older versions used a `storage/` JSON tree under the same directory; after migration, `storage/` only holds plugin dirs and a `migration` marker. If you find per-message JSON files under `storage/session/message/` and `storage/session/part/`, you're on the legacy layout — the JSON schemas mirror the DB `data` columns described below.
- `~/.config/opencode/` is configuration only — no history there.

## Detecting presence

```bash
test -f ~/.local/share/opencode/opencode.db && echo "opencode history found (sqlite)"
```

## Schema (relevant tables)

- `message(id, session_id, time_created, time_updated, data)` — `time_created` is **epoch milliseconds**; `data` is JSON, e.g. `{"role":"user","time":{"created":1774869394597},"agent":"...","model":{...}}`.
- `part(id, message_id, session_id, time_created, data)` — `data` is JSON with a `type` field in {`text`, `tool`, `reasoning`, `step-start`, `step-finish`, `file`, `patch`, `compaction`}. User prompt text is a part with `"type":"text"`: `{"type":"text","text":"..."}`.

## What counts as a user message

Join `part` to `message`; keep rows where `message.data.role == 'user'` and `part.data.type == 'text'`.

**Caveat**: plugin-injected context (e.g. text starting with `\n\n[Directory Context:`) appears as ordinary text parts on user messages with no `synthetic` flag — filter these out by prefix/substring.

## Timestamps

`message.time_created` is epoch **milliseconds** — divide by 1000 for `datetime(..., 'unixepoch')`. File mtime is useless here (one DB file); always filter in SQL.

## Verified extraction command (last 30 days)

```bash
sqlite3 -readonly ~/.local/share/opencode/opencode.db "
  SELECT datetime(m.time_created/1000,'unixepoch') AS ts,
         json_extract(p.data,'\$.text') AS text
  FROM message m JOIN part p ON p.message_id = m.id
  WHERE json_extract(m.data,'\$.role')='user'
    AND json_extract(p.data,'\$.type')='text'
    AND m.time_created > (strftime('%s','now') - 30*86400) * 1000
    AND json_extract(p.data,'\$.text') NOT LIKE '%[Directory Context:%'
  ORDER BY m.time_created DESC;"
```

Use `-readonly` — the DB can be large (gigabytes) and may be in active use by a running OpenCode instance.
