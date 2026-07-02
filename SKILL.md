---
name: fluidvoice-custom-words
description: Mine AI coding agent session history (Claude Code, Codex, OpenCode, Pi) for words a speech-to-text model would get wrong — technical terms, project names, people, personal jargon — then interactively review them and generate a ready-to-import FluidVoice dictionary file with Custom Words and Instant Replacements. Use when the user wants to build or update their FluidVoice custom dictionary/vocabulary from their own usage.
---

# FluidVoice Custom Words from Session History

Build a personalized FluidVoice dictionary by mining what the user actually types/dictates to their coding agents. The output is a single JSON file importable via FluidVoice's Custom Dictionary screen, containing **Custom Words** (ASR vocabulary boosting) and **Instant Replacements** (post-transcription find-and-replace).

Reference files in `references/` (load only what you need, when you need it):

- `claude-code.md`, `codex.md`, `opencode.md`, `pi.md` — where each harness stores session history and verified extraction commands.
- `fluidvoice-format.md` — the exact import file format, feature semantics, and constraints. **Required reading before Step 5.**

## Step 1 — Detect installed harnesses

Run the presence checks (cheap `ls`/`test` commands, one per harness — see the top of each reference file):

- Claude Code: `~/.claude/projects/`
- Codex CLI: `~/.codex/sessions/`
- OpenCode: `~/.local/share/opencode/opencode.db`
- Pi: `~/.pi/agent/sessions/`

Tell the user which harnesses were found. If none, stop and say so.

## Step 2 — One extraction subagent per harness (parallel)

Spawn **one subagent per detected harness**, all in parallel. Each subagent's prompt must include:

1. The full contents of that harness's reference file (the subagent must not rediscover formats).
2. Instructions to extract user messages from the **past month** into a temp file first (histories can be hundreds of MB — never dump raw history into context), then read/sample that file for analysis. Dedupe lines; drop messages longer than ~2000 chars (pasted logs/code, not dictated speech).
3. What to look for — words and short phrases a general speech-to-text model would plausibly mis-transcribe:
   - Technical terms and tool names (libraries, frameworks, CLIs, services)
   - Product, project, repo, and codename-style names
   - People's names (colleagues, authors) — from prose, not file paths
   - Company/team-specific jargon, internal service names
   - Acronyms and unusual abbreviations the user *speaks* (e.g. "k8s", "RTK")
   - Domain-specific vocabulary uncommon in everyday English
   - Recurring strings with exact casing/styling (e.g. "PostgreSQL", "OAuth") — flag as replacement candidates
4. What to **exclude**: common English words; code identifiers/paths/URLs that are clearly typed-not-spoken (variable names, file paths, hashes, UUIDs); one-off words with no recurrence unless highly distinctive; anything secret-looking (API keys, tokens, passwords).
5. Return format — a raw JSON array (their final message is data, not prose):

```json
[{"word": "Nemotron", "category": "technical|product|person|jargon|acronym|casing", "count": 7, "context": "short quote showing usage", "misheard_guesses": ["nemo tron"]}]
```

`misheard_guesses` is optional: plausible ways an ASR model would render the word, used later for Instant Replacement triggers.

## Step 3 — Merge and bucket

Merge the subagent outputs yourself (no subagent needed): case-insensitive dedup, sum counts, keep the best context. Bucket into categories:

1. **Technical terms & tools**
2. **Products / projects / codenames**
3. **People's names**
4. **Team & personal jargon**
5. **Acronyms & abbreviations**
6. **Casing / exact-styling fixes** (Instant Replacement candidates)

Within each bucket, sort by count descending. If the total is huge, keep the top ~25 per bucket — remember the final 256-word cap.

## Step 4 — Interactive review, bucket by bucket

Go through the buckets **one at a time** with the user.

- **If a structured questioning tool is available** (e.g. `AskUserQuestion`): use it with `multiSelect: true`, one question per chunk of candidates (respect the tool's per-question option limit — chunk into groups of 4 and it's fine to put several questions in one call). Label each option with the word; put count + context in the description. Recommend the highest-signal words. Users can add corrections via the free-text/"Other" option.
- **If not available**: print each bucket as a numbered list with counts and context, and ask the user to reply with which to keep, plus any spelling corrections.

For each **kept** word, also settle (inferring sensible defaults, asking only when unclear):

- **Correct canonical spelling/casing** — fix any mis-capture from history.
- **Custom Word, Instant Replacement, or both** — see the decision table in `references/fluidvoice-format.md`. Default: Custom Word. Add an Instant Replacement when the user confirms the word is predictably misheard (use `misheard_guesses` as suggested triggers) or needs exact casing, or when they want a spoken shorthand expanded.
- Never guess replacement triggers silently — confirm them, since a bad trigger rewrites legitimate text.

Also ask once, near the end, whether the user wants to add any words the mining missed (names of family, pets, their own name, email shorthand, etc. — these rarely appear in coding sessions).

## Step 5 — Generate the import file

Read `references/fluidvoice-format.md`, then spawn one subagent with: the format reference contents, the final approved list (words with weights/categories, replacements with confirmed triggers), and instructions to:

1. Write `fluidvoice-dictionary.json` in the current directory in the canonical format.
2. Enforce constraints: ≤256 custom words; triggers lowercase; no trigger that equals a common English word; no replacement chains (no `to` value that matches another entry's trigger).
3. Validate with `jq empty fluidvoice-dictionary.json` and report the counts.

## Step 6 — Hand off

Tell the user:

- Where the file is and its counts (X custom words, Y replacements).
- Import via FluidVoice → Settings → **Custom Dictionary** → **Import** → **Merge**.
- Custom Words only affect the **Parakeet** engine and require **vocabulary boosting** to be enabled in FluidVoice settings; Instant Replacements work regardless of engine.
