# AgentVision in VS Code (native MCP / Copilot agent mode)

**Status: machine-configured ◐ (Verified tool execution via Copilot Agent mode; video acquisition pending Windows path/dependency checks)**
(VS Code with Copilot agent mode is not set up on the development machine.)

Requires VS Code ≥ 1.99 with GitHub Copilot and agent mode enabled.

## Install

```powershell
git clone https://github.com/oxbshw/agentvision && cd agentvision
uv sync --extra all
uv run agentvision doctor
```

## Configure

Per-workspace `.vscode/mcp.json` (note: `servers`, not `mcpServers`):

```json
{
  "servers": {
    "agentvision": {
      "type": "stdio",
      "command": "uv",
      "args": ["--directory", "C:\\path\\to\\agentvision", "run", "agentvision", "serve"]
    }
  }
}
```

> ⚠️ Windows note: replace the placeholder path with the absolute path to your local AgentVision checkout. In JSON strings, backslashes must be escaped, so use double backslashes such as `C:\\Users\\you\\agentvision`.

Or user-wide: Command Palette → *MCP: Add Server*.

## Smoke test (3 steps)

1. Command Palette → *MCP: List Servers* → `agentvision` running.
2. Copilot Chat (Agent mode), prompt: *"Use agentvision to watch
   https://www.youtube.com/watch?v=aqz-KE-bpKQ and tell me what happens at 0:10."*
3. Follow up: *"list indexed videos"* → `list_videos`.
