# Chrome DevTools MCP for Cursor

This repo documents how to connect a Chrome DevTools MCP server to Cursor so you
can use it from your chats and (optionally) from Claude Code.

## Quick start

1. Pick or install a Chrome DevTools MCP server package.
2. Launch Chrome/Chromium with remote debugging enabled.
3. Add an MCP server entry in `.cursor/mcp.json` (or `~/.cursor/mcp.json`).
4. Restart Cursor and verify the tools are available.

Full instructions are in `docs/chrome-devtools-mcp.md`.

## Files

- `docs/chrome-devtools-mcp.md`: step-by-step setup and troubleshooting tips.
