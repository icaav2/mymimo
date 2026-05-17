---
name: mimo-helper
description: Delegate cheap/auxiliary AI tasks (translate, summarize, ask, TTS) to Xiaomi MiMo API for cost optimization. Use when the main model would be overkill — e.g. quick translations, log summaries, throwaway Q&A, or generating voice notes. Saves main-model tokens for hard reasoning work.
---

# mimo-helper

Helper skill for offloading lightweight AI tasks to **Xiaomi MiMo API** instead of burning main-model tokens.

## When to use

Use this skill when the task is:
- A simple lookup or factual Q&A that doesn't need deep reasoning
- Translation between languages (especially zh ↔ en ↔ id)
- Summarization of logs, articles, or chat history
- Generating short voice notes (TTS) from text
- Any auxiliary step in a larger pipeline where the main model is the bottleneck

Skip this skill when:
- The task needs the same context the main agent already has loaded (forking is cheaper)
- The task is tightly coupled with tool calls or workspace state
- High-stakes reasoning where model quality matters more than cost

## Setup

1. Get an API key from <https://platform.xiaomimimo.com>
2. Export it: `export MIMO_API_KEY=sk-xxx` (or put in `~/.config/mimo/env`)
3. Verify: `bash mimo.sh ask "halo, kamu siapa?"`

## Commands

The companion `mimo.sh` script wraps the API into 4 idiomatic verbs.

### `ask <prompt>` — quick chat completion
```bash
bash mimo.sh ask "ringkas error log ini dalam 1 kalimat: $(tail -20 /var/log/syslog)"
```

### `translate <target-lang> <text>` — fast translation
```bash
bash mimo.sh translate id "The quick brown fox jumps over the lazy dog"
bash mimo.sh translate en "Halo sayang, gimana harimu?"
```

### `summarize <file-or-stdin>` — bullet-point summary
```bash
bash mimo.sh summarize README.md
cat long-article.txt | bash mimo.sh summarize -
```

### `tts <text> [voice] [output.mp3]` — text to speech
```bash
bash mimo.sh tts "Halo sayang, mining udah berhenti ya" voice-id-1 ./out.mp3
```

## Model selection

Default routing:
- `ask`, `translate`, `summarize` → `mimo-v2.5-instruct` (text)
- Long context summaries → `mimo-v2.5-reason` (reasoning model, opt-in via `--reason`)
- `tts` → `mimo-v2.5-tts`

Override via `MIMO_MODEL` env var.

## Cost-aware pattern

When delegating from main agent:

```bash
# CHEAP: delegate to MiMo
TRANSLATED=$(bash mimo.sh translate en "$INDONESIAN_INPUT")

# THEN: pass clean english to main reasoning step
echo "$TRANSLATED" | run-main-reasoning
```

This pattern saves main-model context budget — translations and summaries can eat 30-50% of input tokens otherwise.

## Errors

- `401` → check `MIMO_API_KEY`
- `429` → rate limit, backoff and retry; the script auto-retries 2x with 5s delay
- `5xx` → MiMo API issue, fallback to main model

## History

- 2026-05-17 — initial version, supports ask/translate/summarize/tts
