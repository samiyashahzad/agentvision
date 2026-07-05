# Design notes: prior art — claude-video (`/watch` skill)

Notes from a code read of [bradautomates/claude-video](https://github.com/bradautomates/claude-video)
(skill version 0.2.0), the project that first gave Claude a video input.

AgentVision is a ground-up rebuild of the same concept — "give an agent a
video input" — designed to surpass the prior art on every axis while keeping
its proven ideas. This document records exactly how claude-video works and
what we keep, replace, and why.

---

## 1. What the reference is

A single self-contained **Agent Skill** (`skills/watch/`): a `SKILL.md`
contract that the model reads, plus seven pure-stdlib Python scripts it shells
into. There is no package, no CLI product, no server, no persistence — the
"API" is stdout markdown that the agent parses, and the images enter the model
via the harness `Read` tool. Installable on Claude Code (plugin), Codex/Cursor
(via `npx skills add`), and claude.ai (zip upload).

```
SKILL.md          the behavioral contract (frame budgets, flags, failure modes)
scripts/watch.py  entry point: orchestrates download -> frames -> transcript
scripts/download.py    yt-dlp wrapper (captions-first, video/audio-only fetch)
scripts/frames.py      ffmpeg frame extraction, auto-fps budgets, dedup
scripts/transcribe.py  WebVTT parsing + rolling-duplicate dedup + range filter
scripts/whisper.py     Groq/OpenAI Whisper clients (hand-rolled multipart)
scripts/setup.py       preflight (--check/--json) + installer
scripts/config.py      ~/.config/watch/.env reader, detail-mode frame caps
```

## 2. The exact pipeline

1. **Input parsing.** `watch.py <source> [flags]`. `is_url()` = http/https
   with a netloc, and rejects strings starting with `-` (argv-injection
   guard). Everything else resolves as a local file (warn on unknown
   extension, proceed anyway).
2. **Captions-first probe (URLs).** `fetch_captions()` runs yt-dlp with
   `--skip-download --write-info-json --write-subs --write-auto-subs
   --sub-langs en.* --sub-format vtt --convert-subs vtt --no-playlist
   --ignore-errors -o <dir>/video.%(ext)s -- <url>`. Subtitle pick prefers
   `.en.` / `.en-US.` / `.en-GB.` / `.en-orig.` variants. The trailing `--`
   before the URL is a second argv-injection guard.
3. **Conditional download.** At `--detail transcript` with captions in hand
   (and no `--timestamps` cues) it never downloads media at all. Otherwise it
   downloads video (`bv*[height<=720]+ba/b[height<=720]/bv+ba/b`, merged to
   mp4, 8 connections) or audio-only (`ba/bestaudio`) when only Whisper needs
   it. yt-dlp exiting non-zero is tolerated if a video file landed (subtitle
   429s happen); "video file present" is the success test.
4. **Metadata probe.** `ffprobe -print_format json -show_format
   -show_streams` → duration, WxH, codec, `has_audio`.
5. **Budget computation.** Duration-tiered frame budget (see §3) picks an fps
   and target count; focused mode (`--start`/`--end`) uses denser tiers.
   `--fps` overrides but is clamped to the universal 2 fps cap.
6. **Frame extraction** into `<work>/frames/frame_%04d.jpg` (and
   `cue_%04d.jpg` for pinned `--timestamps` cues, which are extracted first
   and *reserved against the cap* so even-sampling never evicts them):
   - `efficient`: `-skip_frame nokey` keyframe pass (near-instant, cap 50);
     fewer than 4 keyframes → uniform fallback.
   - `balanced`/`token-burner`: ffmpeg `select='eq(n,0)+gt(scene,0.20)'`
     scene-change detection across the **whole** range (uncapped detection so
     the tail of long videos is never lost), with `showinfo` parsed from
     stderr for real timestamps. Fewer than 8 detected shots → the video is
     "effectively static" → uniform-fps fallback.
   - All engines then run **dedup** (default on): one ffmpeg pass thumbnails
     every kept JPEG to 16x16 grayscale; frames whose mean absolute per-pixel
     delta vs. the **last kept** frame is ≤ 2.0 are dropped (catches slow
     fades that never trip frame-to-frame thresholds). Fail-open: any ffmpeg
     hiccup skips dedup rather than breaking extraction.
   - Survivors are **even-sampled** down to the cap, first + last always
     kept — one sampling rule shared by every engine.
   - Frames are scaled to `min(512, iw)` wide (flag `--resolution`), clamped
     to ≤1998 px tall (Claude `Read` limit), `force_divisible_by=2`, JPEG q4.
7. **Transcription ladder.** Captions (parse VTT → dedupe rolling duplicates
   YouTube auto-subs emit → segments) → else Whisper API **if** a key exists,
   the video has an audio stream, and `--no-whisper` wasn't passed: extract
   mono 16 kHz 64 kbps mp3 (`-vn -ac 1 -ar 16000 -b:a 64k`, ~480 kB/min),
   POST hand-built multipart to Groq `whisper-large-v3` (preferred) or OpenAI
   `whisper-1`, `response_format=verbose_json`, `temperature=0`.
   - **Chunking:** audio > 24 MB (margin under both APIs' 25 MB cap) is split
     by even time slices with `-c copy` (no re-encode), each chunk
     transcribed independently, segment timestamps shifted by chunk offset,
     concatenated. A failed chunk is skipped (partial transcript) — it raises
     only if *every* chunk fails. Note: chunks are contiguous, **no overlap**
     — words straddling a boundary can be lost or doubled.
   - **Retry policy:** 4 attempts, exponential backoff, `Retry-After`
     honored, max two 429s, non-429 4xx fail immediately. A custom
     `User-Agent` avoids Cloudflare WAF rule 1010 on Groq's endpoint.
8. **Report.** Markdown to stdout: source/title/uploader/duration/resolution
   header, detail mode, frame accounting line (engine, candidates, dedup
   drops, budget, cap), a frame list (`path`, `t=MM:SS`, selection reason),
   and a fenced timestamped transcript. Warnings: >250 frames under
   token-burner; >10 min unfocused under capped modes ("sparse scan" — offer
   focused re-run). Ends with the work dir path for cleanup.

## 3. Frame-budget logic (exact numbers)

Universal rules: **2 fps hard rate cap**; budget = `min(cap, tier)`; caps by
detail mode: `transcript` 0, `efficient` 50, `balanced` 100, `token-burner`
uncapped (soft warning >250); `--max-frames` overrides the mode cap.

Full-video tiers (`auto_fps`):

| Duration | Target frames |
|---|---|
| ≤ 30 s | max(12, ~1/s) |
| 30–60 s | 40 |
| 1–3 min | 60 |
| 3–10 min | 80 |
| > 10 min | cap (sparse warning) |

Focused tiers (`auto_fps_focus`, when `--start`/`--end` set — user is zooming
in, spend more per second):

| Window | Target |
|---|---|
| ≤ 5 s | max(10, 6/s) |
| 5–15 s | max(30, 4/s) |
| 15–30 s | 60 |
| 30–60 s | 80 |
| > 60 s | cap |

Focused mode also filters the transcript to the window and keeps all frame
timestamps **absolute** (source-video timeline).

Token math used in docs: Anthropic `(w x h)/750` ≈ 197 tokens per 512x288
frame; `--resolution 1024` ≈ 4x per frame.

## 4. Transcription ladder (summary)

1. Platform captions via yt-dlp — free, instant; manual subs preferred over
   auto-subs implicitly (`--write-subs` before `--write-auto-subs`, subtitle
   pick prefers non-`orig` English variants).
2. Cloud Whisper — Groq preferred, OpenAI fallback, `--whisper` forces one.
3. Nothing — frames-only, clearly reported with a setup hint.

**There is no local transcription** — a keyless user with an uncaptioned
video gets no transcript at all. This is the reference's single biggest
functional gap.

## 5. Focused mode

`--start`/`--end` accept `SS`, `MM:SS`, `HH:MM:SS` (+ optional `.ms`).
Validation: non-negative start, end > start, start < duration. Uses fast
input seeking (`-ss` before `-i`). Denser budget tiers (§3). Transcript
`filter_range` keeps segments **overlapping** the window. `--timestamps`
cues outside the window are dropped and reported. The SKILL.md teaches the
agent a two-pass workflow: transcript-only first, read it, then re-run with
`--timestamps` at deictic cues ("look here", "as you can see") pointed at the
already-downloaded local file to avoid a second download.

## 6. Preflight / setup

`setup.py` has three modes:
- `--check`: silent-on-success (<100 ms), exit 0/2/3/4 (ready / missing
  binaries / first-run-no-key / both). A keyless user who completed setup
  once (`SETUP_COMPLETE=true`) is never nagged again — "key encouraged, not
  required".
- `--json`: structured status `{status, can_proceed, first_run,
  setup_complete, missing_binaries, whisper_backend, has_api_key,
  config_file, watch_detail, platform}`. `status` describes the *ideal*
  state; `can_proceed` is the operational gate. The agent branches on the
  pair.
- installer (no args): idempotent; auto-`brew install` on macOS only;
  **prints** winget/apt commands on Windows/Linux (does not run them);
  scaffolds `~/.config/watch/.env` (mode 0600) with commented placeholders;
  never writes a key itself; appends `SETUP_COMPLETE=true` only after a
  fully-successful run.

Config precedence: process env > `~/.config/watch/.env` > `.env` in CWD >
defaults. The env parser strips inline comments only when preceded by
whitespace (so `#` inside keys survives) and warns once per process if the
secrets file is group/world-readable.

A Claude Code `SessionStart` hook runs a 5 s setup-status script so the model
knows the skill's readiness before the first `/watch`.

## 7. Security & privacy posture

- **The video file itself never leaves the machine.** Only the extracted
  mono-16 kHz audio is uploaded, and only when captions are missing AND
  Whisper is enabled AND a key is configured.
- No cookies, no logins, no posting — yt-dlp requests public data only.
- Keys are provider-scoped (Groq key only to `api.groq.com`, OpenAI key only
  to `api.openai.com`), never logged, never echoed, stored 0600.
- argv-injection guards: leading-`-` sources rejected; `--` before URLs in
  every yt-dlp invocation.
- Everything transient lives in one work dir the agent is told to delete.
- Never sudo; installer auto-runs only brew.

## 8. Engineering properties worth noting

- **Pure stdlib** — zero pip dependencies at runtime (hand-rolled multipart,
  regex VTT parser, ffmpeg-assisted dedup instead of PIL/imagehash). Great
  for a copy-as-a-folder skill; irrelevant for a real package, and it costs
  them: no perceptual hashing, no scene library, no local whisper, no OCR.
- **Fail-open dedup, fail-tolerant subtitles, partial-transcript chunking** —
  degraded output over hard failure, with the degradation always *named* in
  the report.
- **stderr = progress, stdout = report** — the agent-facing contract is
  clean.
- Tests use ffmpeg-synthesized clips, no network, no copyrighted media.

## 9. What we keep / what we replace / why

| Area | Reference behavior | AgentVision | Why |
|---|---|---|---|
| Frame budgets | Duration-tiered targets, 2 fps cap, 100-frame default cap | **Keep** (same tiers/caps as defaults) | Proven token economics; no reason to relearn |
| Budget spending | Uniform fps or ffmpeg scene-select, even-sample to cap | **Replace**: PySceneDetect boundaries + midpoints, then perceptual-hash (phash) dedup, uniform fill only for the remainder | Spends the budget on *distinct visual content* instead of evenly-spaced or luma-delta-survived frames |
| Dedup | 16x16 gray thumbnail mean-delta ≤ 2.0 vs last kept | **Replace**: imagehash phash, Hamming-distance threshold | Structural, rotation/brightness-robust; delta-luma confuses flat slides and misses re-encoded duplicates |
| Captions first | yt-dlp subs, manual > auto, VTT parse + rolling dedup | **Keep** (port the parser + dedupe logic) | Free, instant, usually good; the rolling-dup collapse is subtle and correct |
| Transcription fallback | Cloud-only (Groq → OpenAI), keyless = nothing | **Replace**: local faster-whisper is the default fallback; cloud is opt-in only | Offline-first, private-first, keyless users still get transcripts |
| Audio chunking | Even time slices < 24 MB, `-c copy`, no overlap | **Keep + fix**: same plan but 2 s overlap and merge-dedup of boundary text | Overlap eliminates the word-loss-at-boundary bug |
| Focused mode | `--start`/`--end`, denser tiers, absolute timestamps, transcript filtered | **Keep** (scene-aware inside the window) | Exactly right |
| Cue timestamps | `--timestamps` pinned frames, reserved against cap | **Keep** (generalized into `get_moment`) | The deictic-cue insight is real |
| Preflight | Silent `--check`, `--json` status, exit-code table | **Keep pattern** in `agentvision doctor` | Silent-on-success is the correct agent UX |
| Installer | brew-only auto-install; prints commands elsewhere | **Replace**: self-healing bootstrap — winget → choco → portable binaries into a managed `bin/`; auto yt-dlp update on breakage | Windows-first requirement; "prints commands" is not self-healing |
| yt-dlp failure | Error to stderr, agent told "do not retry" | **Replace**: detect breakage patterns → auto-update yt-dlp → retry once → cobalt.tools → direct ffmpeg pull; incident logged | Self-healing acquisition is a core requirement |
| Source types | yt-dlp URLs + local files | **Extend**: + direct media URLs, HLS/DASH manifests (bounded live capture), screen/window capture | "Any video source" |
| Caching | None (tmp dir per run, deleted) | **Replace**: content-addressed cache under `~/.agentvision/cache/`, LRU cap | Never re-download an unchanged video |
| Persistence | None — re-run = re-process; follow-ups rely on chat context | **Replace**: SQLite index (segments, scenes, OCR, embeddings), FTS5 + vector hybrid retrieval | "Analyze once, ask forever"; cross-video search |
| OCR | None | **Add**: RapidOCR (onnxruntime) on kept frames | On-screen text is half the information in screen recordings |
| Vision | None — Claude reads frames via harness `Read` | **Add**: model-agnostic vision layer (Anthropic/OpenAI/Gemini/Ollama), cheap + strong tiers, cost guard | Core engine must be agent- and model-agnostic |
| Surfaces | Skill only (stdout markdown contract) | **Replace**: core Python package + MCP (stdio + streamable HTTP) + typer CLI + FastAPI REST + thin SKILL.md adapter | "For ALL agents" — MCP/OpenAPI = zero custom code |
| The Loop | None | **Add**: capture → critique → diff → iterate runner with structured JSON verdicts | Flagship feature; nothing like it in the reference |
| Privacy invariants | Video never leaves machine; audio only w/ key; no cookies | **Keep as hard rules with tests** | Non-negotiable; cloud STT additionally requires explicit opt-in |
| Output format | Markdown report: header, frame list w/ `t=MM:SS` + reason, fenced transcript | **Keep** as the CLI/skill output format | Proven agent-parseable contract |
| Report warnings | Sparse-scan >10 min, token-burner >250 frames | **Keep** | Good agent steering |
| stderr/stdout split | Progress on stderr, report on stdout | **Keep** (rich progress on stderr, JSON mode flag) | Composable |
| Injection guards | Leading-`-` reject, `--` before URLs | **Keep everywhere** we shell out | Cheap, correct |
| Pure stdlib | No dependencies | **Drop** — real package with pinned deps (uv) | The constraint only served copy-paste installs; it blocks every capability above |
| Whisper HTTP client | Hand-rolled multipart + retry | **Drop** — httpx; keep the retry policy and the UA lesson | No reason to hand-roll in a package |

## 10. Weaknesses in the reference that AgentVision explicitly fixes

1. **No local transcription** — keyless + caption-less = silent transcript
   loss. → faster-whisper default.
2. **No persistence** — every follow-up question re-burns the full frame
   cost, or leans on chat context that eventually scrolls away. → index +
   retrieval.
3. **English-only subtitles** hardcoded (`--sub-langs en.*`) and the frame
   pipeline is caption-language blind. → configurable languages.
4. **Chunk boundaries lose words** (no overlap). → 2 s overlap + merge.
5. **Not self-healing** — yt-dlp extractor breakage (the #1 real-world
   failure) is a dead end for the agent. → auto-update-and-retry + fallback
   chain.
6. **Scene detection via ffmpeg `select`** decodes the whole video and still
   misses gradual transitions; dedup by mean luma delta collapses distinct
   flat slides at threshold edges. → PySceneDetect + phash.
7. **Windows is a second-class citizen** — installer prints commands instead
   of running them; SKILL.md carries a "use `python` not `python3`" caveat.
   → Windows-first bootstrap, tested on Windows.
8. **Agent-only surface** — nothing callable from code, no server, no API.
   → core package + MCP + CLI + REST.
