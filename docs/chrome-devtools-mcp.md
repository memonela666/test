# Add Chrome DevTools MCP to Cursor

This guide shows the minimal setup needed to connect a Chrome DevTools MCP
server to Cursor, plus a few checks if things do not connect.

## Prereqs

- Cursor installed and running.
- Chrome or Chromium available locally.
- Node.js if your MCP server is distributed as an npm package.

## Step 1: Choose a Chrome DevTools MCP server

Pick the MCP server package you intend to use. If you already have the package
name from its docs, keep it handy for the next step.

If you do not know which package to use yet, start here:

- Search npm or GitHub for "mcp chrome devtools" or "mcp cdp".
- Open the README for any candidate and confirm it is an MCP server that talks
  to the Chrome DevTools Protocol (CDP).
- Note the exact install or run command and any required flags or env vars
  (common ones include a CDP URL or port).

Example search command:

```
npm search "mcp chrome devtools"
```

## Step 2: Start Chrome with remote debugging

Launch Chrome with remote debugging enabled. Example (Linux):

```
google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-mcp
```

If you use Chromium or a different executable name, substitute it accordingly.

## Step 3: Configure Cursor MCP

Add a server entry to a Cursor MCP config file:

- Project scope: `.cursor/mcp.json`
- Global scope: `~/.cursor/mcp.json`

Template:

```
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "<CHROME_DEVTOOLS_MCP_PACKAGE>"]
    }
  }
}
```

If your MCP server requires the remote debugging URL or port, add it using
the server's documented flags or environment variables. For example, you might
add a URL flag or an env var that points to `http://localhost:9222`.

## Step 4: Verify

Restart Cursor and open a chat. Ask the assistant to list available tools; the
Chrome DevTools tools should appear if the server is connected.

## Optional: Use the same server with Claude Code

If you use Claude Code, copy the same MCP server entry into its MCP config file
(see Claude Code docs for the exact location). Keep the command and args the
same so both tools connect to the same Chrome debugging endpoint.

## Troubleshooting

- No tools appear: run the MCP server command directly in a terminal to check
  for errors, then fix the command or args.
- Connection errors: confirm Chrome is running with the remote debugging port
  enabled, then check `http://localhost:9222/json/version` in a browser.
- Port conflicts: change the port and update your server args or env vars.
