# Substack MCP Guide

> A complete guide to Model Context Protocol (MCP) servers for Substack — what they are, which ones exist, how to set them up in Claude Desktop and Claude Code, and when to use an MCP vs. a dedicated publishing tool like [Narrareach](https://narrareach.com/features/substack-mcp-integration).

MCP (Model Context Protocol) is Anthropic's open standard that lets AI assistants like Claude connect directly to external services. A Substack MCP server gives Claude the ability to read, write, draft, publish, and manage your Substack content through natural language — no browser tab required.

---

## What a Substack MCP Server Can Do

With a Substack MCP connected to Claude Desktop or Claude Code, you can:

- **Draft and publish posts** — "Draft a newsletter issue about [topic] and save it as a Substack draft"
- **Browse Notes** — "Show me recent Notes from publications I follow"
- **Read your archive** — "Summarize the themes from my last 10 newsletters"
- **Analyze engagement** — "Which newsletter posts produced the most signups?"
- **Work with subscribers** — "Export subscribers who joined in the last 30 days"

Capabilities vary by implementation; check the comparison below before choosing a server.

---

## The Substack MCP Server Landscape (2026)

There are currently **4 active Substack MCP implementations** on GitHub. They differ significantly in scope, maintenance status, and use case.

| Server | Repo | Best For | Auth Method | Active? |
|---|---|---|---|---|
| **marcomoauro/substack-mcp** | [GitHub](https://github.com/marcomoauro/substack-mcp) | Publishing, readers, subscribers, analytics | Browser session | ✅ Yes |
| **arthurcolle/substack-mcp** | [GitHub](https://github.com/arthurcolle/substack-mcp) | Claude Code integration, live blogging | Cookie session | ✅ Yes |
| **michalnaka/mcp-substack** | [GitHub](https://github.com/michalnaka/mcp-substack) | Reading/parsing posts for research | Public RSS | ✅ Yes |
| **postcli/substack** | [GitHub](https://github.com/postcli) | Notes + social interactions | Session cookie | ✅ Yes |

For detailed breakdown of each, see [Server Comparison](./docs/server-comparison.md).

---

## Quick Setup: Claude Desktop

### Step 1: Choose your server

For **publishing and drafting**: `marcomoauro/substack-mcp`
For **Claude Code workflows**: `arthurcolle/substack-mcp`
For **reading/analysis only**: `michalnaka/mcp-substack`

### Step 2: Install via npx (no install required)

Add to your `claude_desktop_config.json`:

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

**Config file location:**
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

### Step 3: Get your Substack credentials

`marcomoauro/substack-mcp` uses your authenticated web session; Substack does not issue an API key
for these operations. Log into your publication and open the browser developer tools:

1. In **Network**, filter to **Fetch/XHR** and reload the dashboard.
2. Open an authenticated request and find `substack.sid` or `connect.sid` in its `Cookie` request
   header. Copy only that cookie's value as `SUBSTACK_SESSION_TOKEN`.
3. Find a successful `publication_user` request and copy the numeric `user.id` from its JSON
   response as `SUBSTACK_USER_ID`.

Treat the session token like a password. The upstream project has a more detailed
[credential guide](https://github.com/marcomoauro/substack-mcp#1-collect-your-substack-credentials).

### Step 4: Restart Claude Desktop and test

```
"List my recent Substack drafts"
"Create a new draft titled 'Test Post' with body 'Hello world'"
```

---

## Quick Setup: Claude Code

```bash
claude mcp add --scope user substack-mcp \
  -e SUBSTACK_PUBLICATION_URL=https://yourname.substack.com \
  -e SUBSTACK_SESSION_TOKEN=your-session-token \
  -e SUBSTACK_USER_ID=your-user-id \
  -- npx -y substack-mcp@latest
```

Or add to your project's `.mcp.json`:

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

---

## Workflow Prompts

See [workflow-prompts.md](./templates/workflow-prompts.md) for ready-to-use Claude prompts for:
- Drafting Notes from a newsletter issue
- Bulk scheduling Notes
- Analyzing your archive
- Publishing workflows

---

## MCP Limitations for Substack Writers

Before committing to a DIY MCP setup, understand the real-world limitations:

### 1. Notes cross-posting isn't solved by MCP

Substack MCP servers handle Substack content only. If you want to simultaneously publish a Note to LinkedIn, Medium, or X — you need separate MCP servers for each platform, plus custom prompting to coordinate them. This quickly becomes a maintenance project.

### 2. Session auth is fragile

Several Substack MCP servers use cookie/session authentication. When Substack rotates or invalidates
your session, you'll need to sign in again and update the token in your MCP configuration.

### 3. Analytics capabilities vary by server

`marcomoauro/substack-mcp` exposes publication analytics, post metrics, and subscriber exports.
Cross-platform attribution still requires a separate analytics or distribution system.

### 4. You're the maintainer

Third-party MCP servers are community projects. If Substack changes their API, the MCP breaks and you wait for the maintainer to fix it — or fix it yourself.

---

## MCP vs. Narrareach: When to Use Which

| Use Case | MCP + Claude | [Narrareach](https://narrareach.com/features/substack-mcp-integration) |
|---|---|---|
| Custom AI writing workflows | ✅ Native | ❌ Not the focus |
| Cross-posting to LinkedIn + Medium + X | Requires 3+ MCPs + coordination | ✅ Built-in |
| Reliable cloud scheduling | ❌ Session-based, can break | ✅ Production-grade |
| Cross-platform analytics | ❌ Not available | ✅ Built-in |
| Non-technical newsletter writers | ❌ Requires setup/maintenance | ✅ No setup |
| Developer who wants full control | ✅ Ideal | Overkill |

**The practical split:** Use MCP if you're a developer who wants AI-native control over your Substack and doesn't mind maintaining configurations. Use [Narrareach](https://narrareach.com/features/substack-mcp-integration) if you want automated cross-posting, scheduling, and analytics without maintaining a stack.

Many technical writers use both: Claude + MCP for writing and drafting, Narrareach for distribution and analytics.

---

## Templates

| File | Content |
|---|---|
| [MCP Config Templates](./templates/mcp-config.json) | Ready-to-use Claude Desktop and Claude Code configs |
| [Workflow Prompts](./templates/workflow-prompts.md) | 20+ Claude prompts for Substack tasks |

## Docs

| Guide | Content |
|---|---|
| [Server Comparison](./docs/server-comparison.md) | Detailed breakdown of all 4 Substack MCP servers |
| [Setup Guide](./docs/setup-guide.md) | Step-by-step setup for Claude Desktop, Claude Code, Cursor |

---

## FAQ

### Do I need a paid Claude subscription to use Substack MCP?

Yes — MCP servers require Claude Desktop (Pro plan) or Claude Code. The MCP server itself is free and open source, but Claude's MCP support is a paid feature.

### Is there an official Substack MCP from Substack?

Not as of 2026. All current Substack MCP servers are community-built. Substack has not released an official MCP.

### Can MCP schedule Substack Notes automatically?

Not with `marcomoauro/substack-mcp`: it can read Notes and restack them, but it does not create Notes
or schedule future publication. Other servers may expose different capabilities. [Narrareach](https://narrareach.com/features/substack-mcp-integration)
handles cloud scheduling natively.

### What's the difference between Substack MCP and the Narrareach API?

Substack MCP gives Claude direct access to your Substack account for AI-driven workflows. Narrareach provides a complete publishing platform with scheduling, multi-platform distribution (LinkedIn, Medium, X), and analytics — accessible via its interface or, for developers, its API.

---

## Resources

- [Model Context Protocol official docs](https://modelcontextprotocol.io)
- [Narrareach — automated Substack scheduling + cross-posting](https://narrareach.com/features/substack-mcp-integration)
- [PulseMCP Substack server directory](https://www.pulsemcp.com/servers)

## License

MIT — guides and templates are free to use and adapt.
