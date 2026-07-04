# Good first issues (paste into GitHub after creating the repo)

Each is scoped to be finishable in an evening, touches one module, and has a
test story. Label all `good first issue` plus the tag in brackets.

---

**1. [perceive] Add a `--grid` contact-sheet export**
`agentvision watch ... --grid` should also render one JPEG contact sheet
(timestamped thumbnails in an N×M grid via ffmpeg `tile`) next to the kept
frames — handy for humans skimming what the agent saw.
Touch: `perceive/media.py`, CLI flag. Test: grid file exists, dimensions
match frame count.

**2. [transcribe] Word-level timestamps behind a flag**
faster-whisper exposes word timings; add `--word-timestamps` that stores
them in `Segment` (list of `(word, start, end)`) and renders them in
`get_moment` output.
Touch: `transcribe/local.py`, `transcribe/types.py`. Test: fake segments.

**3. [index] `agentvision forget <video_id>`**
Delete one video's rows (videos/segments/scenes/ocr/embeddings/fts) and its
frames dir. Structured error when the id is unknown.
Touch: `index/store.py`, CLI. Test: roundtrip insert→forget→ask fails with
`index.video_not_found`.

**4. [vision] Add a Groq vision provider**
Groq serves llama-3.2-vision models over an OpenAI-compatible endpoint; the
key setting already exists. ~20 lines following docs/ARCHITECTURE.md's
"add a provider" recipe.
Touch: `vision/registry.py`, `vision/client.py`. Test: wire-format mock.

**5. [loop] `loop_start --viewport mobile`**
The capture layer already accepts viewports; expose presets
(mobile/tablet/desktop) on the CLI + MCP loop tools so responsive bugs can
be looped on directly.
Touch: `loop/capture.py`, `surfaces/`. Test: viewport meta in CaptureResult.

**6. [health] `agentvision doctor --report`**
A `--report` flag that prints a single markdown block (versions, checks,
last 5 health incidents) ready to paste into a bug report.
Touch: `health/doctor.py`, CLI. Test: renders with a fake incident log.

**7. [acquire] Per-domain cookie-free rate-limit backoff**
On HTTP 429 from an extractor, record the domain in the health log and wait
with jittered backoff before the retry (single retry, bounded).
Touch: `acquire/ytdlp.py`, `health/log.py`. Test: fake a 429 stderr.

**8. [docs] Machine-test a doc-verified agent**
Pick any agent marked ☑ in docs/agents/README.md, run the 3-step smoke test
on your machine, fix whatever's wrong in the page, and flip its status to ✅
with your setup details in the PR description.

**9. [index] Cross-video dedup hint**
When `watch_video` is called on a source whose content hash matches an
already-indexed video under a different URL, return the existing video_id
plus a note instead of re-analyzing.
Touch: `acquire/cache.py`, `index/store.py`. Test: same file, two paths.

**10. [i18n] CJK search normalization pass**
`textnorm.normalize_for_search` handles Arabic; add width folding
(full-width→half-width) + lowercase for CJK/Latin mixed text, with tests
mirroring `tests/test_arabic.py`.
Touch: `index/textnorm.py`. Test: full-width query matches half-width text.
