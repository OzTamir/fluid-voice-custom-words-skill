# FluidVoice dictionary import format

FluidVoice (https://github.com/altic-dev/FluidVoice) has a built-in Import/Export on its **Custom Dictionary** screen. It reads a single JSON file that carries both features:

- **Custom Words** — vocabulary boosting for the Parakeet ASR engine: makes the model more likely to recognize the word during transcription.
- **Instant Replacement** ("Your Dictionary" in the UI) — post-processing find-and-replace on the final transcript: whole-word, case-insensitive triggers rewritten to a replacement string.

## Canonical file format

```json
{
  "customWords": [
    "Kubernetes",
    { "text": "Nemotron", "weight": 10 }
  ],
  "replacements": [
    { "from": ["fluid voice", "fluid boys"], "to": "FluidVoice" },
    { "from": ["cooper netties"], "to": "Kubernetes" }
  ]
}
```

### `customWords` entries

- Either a bare string, or an object `{ "text": String, "weight": Float? }`.
- Default weight when omitted: `10.0`. Weight controls boost strength.
- **Hard cap: 256 custom words** — the importer truncates beyond that. Prioritize.
- Fed to the Parakeet/FluidAudio provider via CTC-token boosting. Whisper and Apple Speech providers ignore custom words entirely. The user must also have **vocabulary boosting enabled** in FluidVoice settings (off by default).

### `replacements` entries

- `{ "from": [String], "to": String }` — `from` is a list of trigger phrases, `to` is the replacement text (stored verbatim, so casing matters here).
- Triggers are lowercased/trimmed on import and matched as **whole words, case-insensitive** (`\b...\b` regex). Multi-word triggers are fine.
- Replacements cascade in order, so a replacement's output can theoretically match a later entry's trigger — avoid chains.
- Instant Replacement entries are also auto-merged into the boost vocabulary (the `to` text becomes a boosted term with the triggers as aliases), so a replacement gives you both behaviors at once.

### Decoder leniency (accepted aliases)

The import decoder also accepts: `items` or `entries` instead of the top-level keys; `triggers` (string or array) instead of `from`; `replacement` instead of `to`; bare strings in `customWords`. Emit the canonical form anyway.

## How to import

FluidVoice → Settings → **Custom Dictionary** → **Import**, then choose **Merge** (union, case-insensitive dedup) or **Replace**. Recommend Merge.

## When to use which feature

| Situation | Feature |
|---|---|
| Real word the model should just recognize (name, term, product) | Custom Word |
| Model reliably transcribes it wrong in a predictable way ("cooper netties") | Instant Replacement (trigger = the wrong output, `to` = correct form) |
| Spoken shorthand that should expand ("my email" → actual address) | Instant Replacement |
| Word needing exact casing/styling (e.g. "OAuth", "PostgreSQL", "iOS") | Instant Replacement (its `to` is verbatim) — optionally also a Custom Word |

## Alternative injection paths (no UI)

- **Local HTTP API** (localhost only, if enabled): `POST /v1/dictionary/replacements` and `POST /v1/dictionary/custom-words`, e.g. `{"mode":"append","text":"Kubernetes","weight":10,"aliases":["cooper netties"]}`.
- **Custom words file** on disk: `~/Library/Application Support/FluidVoice/parakeet_custom_vocabulary.json` (a `VocabularyConfig` with a `terms` array of `{text, weight, aliases}`) — hand-editable, but prefer the official import.
- Instant Replacements persist as JSON `Data` in UserDefaults key `CustomDictionaryEntries` (`com.FluidApp.app`) — not practical to edit directly; use the import.
