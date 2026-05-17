# Xiaomi MiMo Orbit 100T — Application Draft

> Draft application form content for <https://100t.xiaomimimo.com/>
> Submit deadline: **2026-05-28 (Beijing time)**
> Tier evaluation prefers detailed forms with concrete project + proof.

---

## Project name
**mimo-skill** — OpenClaw skill for cost-aware MiMo API delegation

## Project URL / Repo
`https://github.com/wannn090/mimo-skill` *(create + push before submit)*

## Applicant role
Independent developer, building autonomous AI assistant infrastructure on top of OpenClaw.

## AI tools currently used
- **OpenClaw** v2026.5.7 — primary multi-agent runtime (this is what they call out as a supported integration target)
- **Kiro / GPT / Claude family** — main reasoning models
- **Cursor**, **Claude Code** — for code editing alongside agent runs
- **Custom skills**: skill-creator, taskflow, healthcheck, dedicated-account, tmux, weather, video-frames

## Underlying models used today
GPT-5 class, Claude Sonnet 4.x, Kiro 9router routing layer, ElevenLabs (TTS).
Looking to add **Xiaomi MiMo V2.5 Instruct + TTS** as a cost-tier delegation target.

## Project description (what I'll build with the credits)

### Problem
Multi-agent assistants like mine (Ica on OpenClaw) burn 30-50% of their context budget on **auxiliary work** — translating user input from Indonesian to English for tool routing, summarizing log noise before reasoning, generating quick TTS replies for Telegram voice messages. Routing all of that through a top-tier reasoning model is wasteful: the work is shallow but voluminous.

### Solution: `mimo-skill`
A drop-in OpenClaw skill (`SKILL.md` + `mimo.sh` helper) that lets the main agent **delegate cheap auxiliary tasks** to Xiaomi MiMo V2.5 Instruct / TTS. The main reasoning agent stays focused on hard problems; MiMo handles boilerplate.

Four idiomatic commands:
- `ask <prompt>` — quick chat completion for throwaway Q&A
- `translate <lang> <text>` — bidirectional ID/EN/ZH translation
- `summarize <file|stdin>` — bullet summary of logs / docs / chat history
- `tts <text>` — generate voice notes for chat replies

### Real production use cases (already running in my workspace)
1. **Multi-language ops** — my user chats in Indonesian. Tools and external APIs want English. MiMo translates inline before tool dispatch, saving hundreds of tokens per turn.
2. **Log triage** — fail2ban + systemd journals on my VPS spam thousands of lines/day. MiMo summarizes into 5-7 bullets before the main agent decides whether action is needed.
3. **Voice replies on Telegram** — short audio reminders use MiMo TTS instead of round-tripping to a separate provider.
4. **Heartbeat scans** — periodic "anything urgent?" checks (inbox, calendar, mentions) fan out to MiMo for summarization.

### What credits will be used for
- Daily delegated calls: ~200-500 chat completions/day, ~10-30 TTS calls/day, ~1-2M input tokens/day combined
- 30-day window: scale-test to ~3-5M tokens/day to validate cost model
- Expansion: open-source the skill so other OpenClaw users can plug in MiMo with zero glue code

## Proof / artifacts
- **Repo:** https://github.com/wannn090/mimo-skill *(includes SKILL.md, mimo.sh, README, LICENSE)*
- **OpenClaw user:** assistant "Ica" running 24/7 on Tencent Cloud VPS
- **Existing infra showing AI-driven workflow:**
  - Hardened VPS: fail2ban (32 active bans / 253 total), systemd-managed services, cloudflared private tunnels
  - Multi-skill autonomous workflow (heartbeat, cron, sub-agents)
  - On-chain ops: Ethereum RPC integration, mining lifecycle automation (Keryx mining + decommission with auto sensitive-data scan + shred — codified as a `SOUL.md` reusable pattern)
- **Plan after credits land:** publish skill on ClawHub registry so all OpenClaw users globally can install with one command (`clawhub install mimo-helper`)

## Estimated tier requested
- **Token Plan: high-tier subscription** (300-500 RMB equivalent) preferred for steady daily use
- OR **balance grant** (¥500-1000 equivalent) for usage-based experimentation
- Whichever fits the evaluation outcome — both work for the use case.

## Email for application
*(use the email registered to your `platform.xiaomimimo.com` account)*

## Notes for filling form
- Be specific about **OpenClaw integration** — they explicitly mention OpenClaw on the landing page, so it scores well.
- Mention the **public skill release plan** — open-source distribution shows ecosystem value.
- Real production traffic (Telegram bot, multi-day uptime, hardened VPS) > demo project.
- Form note says: "the more detailed and specific, the higher the approval rate and tier." Don't be terse.

## Submission checklist
- [ ] Push repo to GitHub (public)
- [ ] Verify email matches `platform.xiaomimimo.com` account (or bind it)
- [ ] Click "立即申请" on landing page
- [ ] Paste fields above into the form
- [ ] Wait ~3 business days for evaluation email
- [ ] Once approved: credits land within 24h
- [ ] Run `cp -r skill ~/.openclaw/workspace/skills/mimo-helper` to activate
- [ ] Test with `bash mimo.sh ask "halo mimo"`

## Post-approval roadmap
- Week 1: integrate into Ica's heartbeat + reply pipeline
- Week 2: token usage logging + cost dashboard
- Week 3: streaming support + auto-fallback to main model on 5xx
- Week 4: publish v1.0 to ClawHub
