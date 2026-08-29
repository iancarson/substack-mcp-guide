# Substack MCP Setup Guide

Step-by-step instructions for connecting a Substack MCP server to Claude Desktop, Claude Code, and Cursor.

---

## Prerequisites

Before starting:
- Claude Desktop (Pro plan) or Claude Code installed
- Node.js 22+ installed (`node --version` to check)
- Your Substack publication URL
- Your Substack session token and user ID

---

## Getting Your Substack Credentials

`marcomoauro/substack-mcp` uses three values: your publication URL, a browser session token, and
your numeric Substack user ID. Substack does not provide an API key for the web operations this
server exposes.

1. Log into Substack and open your publication dashboard.
2. Open browser developer tools, select **Network**, filter to **Fetch/XHR**, and reload the page.
3. Open a successful authenticated request. Under **Request Headers**, locate the `Cookie` header
   and copy only the value of `substack.sid` or `connect.sid`. This is
   `SUBSTACK_SESSION_TOKEN`.
4. Find a successful `publication_user` request. In its JSON response, copy the numeric `id` inside
   the `user` object. This is `SUBSTACK_USER_ID`.

If both cookie names appear with different values, test them separately with a read-only request
such as listing your drafts. Never paste a session token or a complete `Cookie` header into an
issue. See the upstream project's
[credential guide](https://github.com/marcomoauro/substack-mcp#1-collect-your-substack-credentials)
if your browser UI differs.

**Warning:** Treat the session token like a password. If Substack rotates or invalidates the
session, sign in again and repeat these steps.

---

## Setup: Claude Desktop

### 1. Find your config file

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

### 2. Add the MCP server

Open the file (create it if it doesn't exist) and add:

```json
{
  "mcpServers": {
    "substack": {
      "command": "npx",
      "args": ["-y", "substack-mcp@latest"],
      "env": {
        "SUBSTACK_PUBLICATION_URL": "https://yourname.substack.com",
        "SUBSTACK_SESSION_TOKEN": "your-session-token",
        "SUBSTACK_USER_ID": "your-user-id"
      }
    }
  }
}
```

### 3. Restart Claude Desktop

Fully quit and reopen Claude Desktop. The MCP server loads on startup.

### 4. Verify connection

In a new Claude conversation, type:

> "List my recent Substack drafts"

If connected correctly, Claude will return your actual drafts. If you see an error, check all three
credential values and restart.

---

## Setup: Claude Code (CLI)

### Option A: One-line add

```bash
claude mcp add --scope project substack \
  -e SUBSTACK_PUBLICATION_URL=https://yourname.substack.com \
  -e SUBSTACK_SESSION_TOKEN=your-session-token \
  -e SUBSTACK_USER_ID=your-user-id \
  -- npx -y substack-mcp@latest
```

### Option B: Project config file

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "substack": {
      "command": "npx",
      "args": ["-y", "substack-mcp@latest"],
      "env": {
        "SUBSTACK_PUBLICATION_URL": "https://yourname.substack.com",
        "SUBSTACK_SESSION_TOKEN": "your-session-token",
        "SUBSTACK_USER_ID": "your-user-id"
      }
    }
  }
}
```

Then run `claude` in that directory — it picks up the config automatically.

### Test in Claude Code

```
/mcp
```

This shows all connected MCP servers. You should see `substack` listed.

---

## Setup: Cursor

Cursor uses the same config format as Claude Desktop.

1. Open Cursor Settings → MCP
2. Click "Add MCP Server"
3. Add the same JSON block as the Claude Desktop config above
4. Cursor picks up changes automatically — no restart needed

---

## Common Errors

### "spawn npx ENOENT"
Node.js is not installed or not in your PATH. Install from nodejs.org and restart your terminal.

### "Authentication failed"
One of the three configured values is missing or stale. Check the publication URL and user ID; if
the session has expired, sign in again and collect a fresh session token.

### "Cannot find module"
The npx package hasn't been downloaded yet. Run `npx -y substack-mcp@latest` in your terminal first
to cache it.

### "Session expired" (cookie-based servers)
Your Substack session has been invalidated. Get a fresh session token from your browser and update
the config.

---

## Adding Multiple Substack MCPs

You can run multiple servers simultaneously:

```json
{
  "mcpServers": {
    "substack-publish": {
      "command": "npx",
      "args": ["-y", "substack-mcp@latest"],
      "env": {
        "SUBSTACK_PUBLICATION_URL": "https://yourname.substack.com",
        "SUBSTACK_SESSION_TOKEN": "your-session-token",
        "SUBSTACK_USER_ID": "your-user-id"
      }
    },
    "substack-research": {
      "command": "npx",
      "args": ["-y", "mcp-substack"],
      "env": {}
    }
  }
}
```

This gives you both publishing tools and research/reading tools in one Claude session.

---

## Security Notes

- **Never commit your session token to a public repo** — treat it like a password
- Prefer your MCP client's supported secret-management mechanism over putting credentials in a
  project-level file
- If you accidentally expose a session token, sign out of Substack sessions and obtain a new one

---

## Want Scheduling + Cross-Posting Without MCP Maintenance?

MCP gives you Claude-native control over Substack. If what you actually want is reliable scheduled publishing + automatic cross-posting to LinkedIn, Medium, and X — [Narrareach](https://narrareach.com/features/substack-mcp-integration) handles that without any config files, credential rotation, or maintenance. Both approaches have their place depending on whether you're a developer or a creator.
