# Launch kit

## The one-liner

> AgentVision gives any AI agent the ability to watch video — and to watch
> its own work and fix it.

## X / Twitter thread (post 1 carries the Loop GIF)

**1/**
Your AI agent can write a UI. It can't SEE the UI it wrote.

AgentVision fixes that: any agent (Claude Code, Cursor, Codex, ...) records
its own output, a vision model critiques it against your pass criteria, the
agent fixes the code, and it re-checks itself — until it passes.

[loop_before_after.gif]

**2/**
It's also a general video input: watch any of 1800+ sites, streams, or local
files. Scene-aware frames + OCR + local Whisper, all landing in a persistent
index. Analyze once — every follow-up question answers in seconds, across
sessions, across videos.

**3/**
Built local-first: the video never leaves your machine, transcription runs
offline by default, and the vision layer is one config away from fully-local
Ollama. And it works in your language — a test-gated i18n matrix across
Arabic, Chinese, Japanese, Korean, Russian, Hindi, Spanish, French:
script-aware OCR, CJK/diacritic-aware search, cross-lingual ask (English
question, Arabic video — still lands on the right moment).

**4/**
One engine, four doors: MCP (stdio + HTTP), CLI, REST + OpenAPI, Python.
`agentvision setup` writes the MCP config into every agent on your machine.
From install to your agent watching video: ~2 minutes.

github.com/oxbshw/agentvision

## Reddit (r/LocalLLaMA or r/ClaudeAI) — title options

- "I gave my coding agent eyes — it records its own UI, critiques it, and
  loops until the bug is visually gone (MCP, local-first, MIT)"
- "AgentVision: video input for any MCP agent — scene detection, OCR, local
  Whisper, persistent index, and a self-checking Loop"

Body: lead with the GIF, then the 30-second quickstart, then the honest
comparison table vs claude-video (credit it as the inspiration), then the
privacy invariants. End with the good-first-issues link.

## Hacker News

**Title**: Show HN: AgentVision – AI agents that watch video, including
their own output

**First comment (from you, immediately after posting):**
Author here. This started as an attempt to surpass the excellent
claude-video skill (credited in the README) on every axis: any source
instead of a platform list, scene-aware sampling instead of uniform fps, a
persistent index instead of re-processing, every agent (MCP/CLI/REST)
instead of one, and the thing I actually wanted: THE LOOP — the agent
records its own UI work, a vision critic scores it against natural-language
criteria, and the agent iterates until it passes, producing a before/after
GIF as proof. Local-first throughout: the video file never leaves the
machine, Whisper runs offline by default, and the whole thing runs against
Ollama if you want zero cloud. Happy to answer anything — the brutal parts
were Windows, Arabic search (FTS5 is byte-exact), and making a 3B local
vision model behave.
