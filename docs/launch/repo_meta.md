# Repo metadata (set these in GitHub → Settings / About)

**Description**

> Give any AI agent the ability to watch video — and to watch its own work
> and fix it. MCP + CLI + REST; scene-aware frames, OCR, local-first
> transcription, persistent index, and THE LOOP.

**Website**: (docs site or leave blank for now)

**Topics**

```
mcp
ai-agents
video-understanding
claude
computer-vision
whisper
agent-tools
yt-dlp
ffmpeg
ocr
multimodal
claude-code
```

**Social preview image**: use the Loop before/after GIF's final frame
(docs/assets/loop_before_after.gif) on a dark background with the one-line
pitch.

## MCP registry & directory submissions

1. **Official MCP registry** (registry.modelcontextprotocol.io):
   - Install the publisher CLI: `brew install mcp-publisher` or download
     from github.com/modelcontextprotocol/registry releases.
   - In the repo root: `mcp-publisher init` → edits `server.json`
     (name `io.github.oxbshw/agentvision`, our stdio command + HTTP variant).
   - `mcp-publisher login github` then `mcp-publisher publish`.
2. **Directories** (submit the GitHub URL + one-liner + the GIF):
   - github.com/modelcontextprotocol/servers (community list PR)
   - github.com/punkpeye/awesome-mcp-servers (PR under "Multimedia")
   - mcp.so, glama.ai/mcp/servers, smithery.ai (web submission forms)
   - PulseMCP (pulsemcp.com/submit)
3. **Claude Code plugin marketplace**: the `adapters/claude-skill/`
   directory already carries `.claude-plugin/plugin.json`; publish the repo
   and users install via `/plugin marketplace add oxbshw/agentvision`.
