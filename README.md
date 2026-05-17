# mimo-skill

OpenClaw skill for delegating lightweight AI tasks to **Xiaomi MiMo API** — built for cost-aware multi-agent workflows.

## What is this?

A drop-in OpenClaw skill (`SKILL.md` + helper script) that lets your AI agent offload cheap, auxiliary tasks (translation, summarization, TTS, quick Q&A) to Xiaomi MiMo's API instead of burning main-model tokens on them.

The main agent stays focused on hard reasoning; MiMo handles the boilerplate.

## Why?

In multi-agent setups (like OpenClaw), most token spend goes to **input context**, not output reasoning. A typical day for my assistant Ica burns ~40% of context on:

- Translating Indonesian user messages to English for tool use
- Summarizing log files / chat history before reasoning over them
- Generating quick TTS for voice replies
- Answering throwaway factual questions

Routing those to a cheaper, fit-for-purpose model (MiMo V2.5 Instruct) keeps the main session lean, faster, and more focused.

## Quick start

```bash
# 1. Install
git clone <this-repo>
cp skill/.env.example ~/.config/mimo/env
# edit ~/.config/mimo/env with your MIMO_API_KEY

# 2. Use directly
bash skill/mimo.sh ask "halo, kamu siapa?"
bash skill/mimo.sh translate en "Halo sayang"
bash skill/mimo.sh summarize ./long-doc.md
bash skill/mimo.sh tts "Reminder: meeting jam 3" default ./reminder.mp3

# 3. (OpenClaw) Install as skill
cp -r skill ~/.openclaw/workspace/skills/mimo-helper
# Agent will discover SKILL.md automatically
```

## Architecture

```
┌─────────────────────┐
│  Main agent (Ica)   │  ← reasoning, tool use, memory
│  GPT/Claude/Kiro    │
└──────────┬──────────┘
           │ delegate
           ▼
┌─────────────────────┐
│  mimo.sh wrapper    │  ← 4 idiomatic commands
└──────────┬──────────┘
           │ HTTPS
           ▼
┌─────────────────────┐
│  Xiaomi MiMo API    │  ← cheap, fast, focused
│  V2.5 Instruct/TTS  │
└─────────────────────┘
```

## Commands

| Command | Purpose | Example |
|---|---|---|
| `ask <prompt>` | Quick chat completion | `mimo.sh ask "what is HTTP 207?"` |
| `translate <lang> <text>` | Translation | `mimo.sh translate en "halo"` |
| `summarize <file\|->` | Bullet summary | `cat log.txt \| mimo.sh summarize -` |
| `tts <text>` | Text to speech | `mimo.sh tts "hello" default out.mp3` |

## Use cases (real, from production)

1. **Multi-language ops** — Wann (my user) chats in Indonesian, but my tools want English. MiMo translates inline before tool dispatch.
2. **Log triage** — when fail2ban floods syslog, MiMo summarizes the noise into 5 bullet points before the main agent decides whether to act.
3. **Voice replies** — MiMo TTS generates short audio replies for Telegram voice messages, way faster than spinning up a separate ElevenLabs call.
4. **Heartbeat checks** — periodic "anything urgent?" scans use MiMo to summarize unread emails/notifications.

## Roadmap

- [ ] Add streaming support (currently non-streaming for simplicity)
- [ ] Caching layer for repeated translations
- [ ] Auto-fallback to main model if MiMo returns 5xx
- [ ] Token usage logging to `~/.local/share/mimo/usage.json`

## License

MIT — use, fork, ship.

## Credits

Built for the [Xiaomi MiMo Orbit 100T](https://100t.xiaomimimo.com/) creator program.
Tested with [OpenClaw](https://openclaw.ai) v2026.5.7.
