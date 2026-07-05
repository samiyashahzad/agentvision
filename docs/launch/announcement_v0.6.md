# v0.6 announcement — "two weeks later, it learns from its mistakes"

## The one-liner

> AgentVision v0.6: video answers your agent can trust — confidence-scored,
> self-verifying, honest when unsure — and it learns from every corrected
> mistake. All local. Also: it now spends ~10x fewer tokens per question.

## X / Twitter thread

**1/**
Shipped AgentVision two weeks ago. The #1 thing I didn't trust about it —
or any video-AI tool: confident answers with fabricated timestamps.

v0.6 fixes that with three systems. The short version: it double-checks
itself, refuses to guess, and learns from every mistake you correct.

**2/**
Self-healing answers: every ask gets a confidence score from real signals
(evidence margin, cross-source agreement). Low confidence? It escalates —
re-samples the moment densely at high res, zoom-crops on-screen text and
re-reads it, then shows a stronger model the exact frames it wants to cite.

**3/**
Still not sure? It says so:

"The video does not clearly show an answer to that. The closest moments
are [1:42], [3:07]..."

No guess. Ever. And a fabricated timestamp literally cannot survive answer
composition — citations only come from indexed evidence. Test-enforced.

**4/**
It learns. Correct a wrong answer once (`report_mistake`) and it becomes a
local lesson — classified, stored on YOUR machine, injected into future
similar questions across every agent you use. Every mistake also becomes an
eval case: `agentvision evals run` shows the pass-rate climbing.

**5/**
And the token bill: answers are now text-first (timestamps in prose, zero
image tokens by default), repeat questions hit a semantic cache for free,
and every response ends with a receipt:

~4,800 tokens saved vs raw-frame injection

`agentvision stats` shows the lifetime meter.

**6/**
No breaking changes — same MCP tools, your v0.5 index upgrades in place.

github.com/oxbshw/agentvision

## Reddit title options

- "My video-watching agent tool now refuses to guess — and learns from every
  mistake you correct (v0.6, local-first, MIT)"
- "AgentVision v0.6: confidence-scored video answers with an honest floor,
  local lessons store, and a token-savings meter"

## HN

**Title**: AgentVision v0.6 – video answers with confidence scores and an
honest floor

**First comment:**
Author here. Two weeks after launch, this release is about trust: answers
carry a confidence score derived from measurable retrieval signals; below
the bar an escalation ladder re-samples the moment at high resolution,
re-reads on-screen text from 2x zoom crops, and only then spends tokens on
a stronger model that must confirm against the exact frames it cites. If
it still can't clear the bar it says "the video does not clearly show
this" with the closest real moments — a fabricated timestamp cannot
survive composition (citations are restricted to indexed evidence, and
there are tests that force this path). The part I'm happiest with:
report a wrong answer with its correction and it becomes a local lesson
(SQLite on your machine, nothing uploaded) that's injected into similar
future questions and replayable as an eval — you can watch the pass-rate
climb. All of it coexists with a token economy: text-first answers, a
semantic answer cache, and a hard per-question budget.
