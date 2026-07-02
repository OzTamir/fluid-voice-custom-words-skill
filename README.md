# fluidvoice-custom-words

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that builds a personalized [FluidVoice](https://github.com/altic-dev/FluidVoice) dictionary from your own AI coding agent history.

Voice transcription models stumble on exactly the words you use most: library names, project codenames, colleagues' names, team jargon. But you've already written all of those words down — in your prompts to Claude Code, Codex, OpenCode, and Pi. This skill mines the last month of your session history for them, lets you review the candidates bucket by bucket, and generates a ready-to-import FluidVoice dictionary file covering both **Custom Words** (ASR vocabulary boosting) and **Instant Replacement** (auto-correct for predictable mis-transcriptions).

## How it works

1. **Detect** which coding agents you have history for (Claude Code, OpenAI Codex CLI, OpenCode, Pi).
2. **Mine** — one subagent per harness scans your past month of prompts for transcription-hostile words: technical terms, product/project names, people's names, jargon, acronyms, exact-casing terms.
3. **Bucket** the merged candidates into categories.
4. **Review** — you confirm, correct spellings, and add misheard-phrase triggers, category by category.
5. **Generate** `fluidvoice-dictionary.json` in FluidVoice's native import format.
6. **Import** via FluidVoice → Settings → Custom Dictionary → Import → Merge.

Everything runs locally — your session history never leaves your machine beyond the model calls your agent already makes.

## Install

With the [skills CLI](https://skills.sh) (works for Claude Code, Cursor, Copilot, and other agents):

```bash
npx skills add OzTamir/fluid-voice-custom-words-skill
```

Or manually, for Claude Code:

```bash
git clone https://github.com/OzTamir/fluid-voice-custom-words-skill ~/.claude/skills/fluidvoice-custom-words
```

Then in Claude Code:

```
/fluidvoice-custom-words
```

(or just ask: *"build my FluidVoice custom dictionary from my session history"*)

## Supported session sources

| Agent | History location |
|---|---|
| Claude Code | `~/.claude/projects/**/*.jsonl` |
| OpenAI Codex CLI | `~/.codex/sessions/**/rollout-*.jsonl` |
| OpenCode | `~/.local/share/opencode/opencode.db` (SQLite) |
| [Pi](https://github.com/badlogic/pi-mono) | `~/.pi/agent/sessions/**/*.jsonl` |

Per-harness extraction details live in [`references/`](references/), so adding another agent is a one-file PR.

## Notes

- FluidVoice caps Custom Words at 256; the skill prioritizes by frequency.
- Custom Words boost the Parakeet engine only (enable vocabulary boosting in FluidVoice settings); Instant Replacements work with any engine.

## License

MIT
