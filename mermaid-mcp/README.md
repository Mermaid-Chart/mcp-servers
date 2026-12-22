# Mermaid MCP Server

The official remote
[Model Context Protocol (MCP)](https://modelcontextprotocol.io) server from
[Mermaid](https://mermaid.ai), the team behind Mermaid.js.

It lets AI assistants such as GitHub Copilot, Claude and Cursor **create,
validate and render Mermaid diagrams**: flowcharts, sequence diagrams,
architecture diagrams and more. You sign in with your Mermaid account, so it can
also save and manage diagrams in that account.

Mermaid hosts the server, so there's nothing to install or run yourself.

| Detail                | Value                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------- |
| **Endpoint**          | `https://mcp.mermaid.ai/mcp` (Streamable HTTP)                                               |
| **SSE endpoint**      | `https://mcp.mermaid.ai/sse`                                                                 |
| **Authentication**    | OAuth 2.1 with Dynamic Client Registration (recommended), or a Mermaid personal access token |
| **MCP Registry name** | `com.mermaidchart/mermaid-mcp`                                                               |
| **Requirements**      | A Mermaid account. The free plan is enough.                                                  |
| **Full docs**         | https://mermaid.ai/docs/ai/mcp-server                                                        |

## What you can do with it

- Generate architecture, sequence and flow diagrams from your code, issues or
  pull request context
- Validate and fix Mermaid syntax before it lands in READMEs, docs, issues or PR
  descriptions
- Render diagrams to PNG, and get an interactive playground link for each one
- Save, list and update diagrams in your Mermaid projects

## Setup

### VS Code (GitHub Copilot)

1. Open the Command Palette (`Cmd+Shift+P` or `Ctrl+Shift+P`) and run **MCP: Add
   Server...**
2. Choose **HTTP** and enter `https://mcp.mermaid.ai/mcp`.
3. Name the server `mermaid-mcp`, then choose where to save it.
4. When asked, trust the server and allow it to authenticate. The sign-in
   address is `ummcsnegloedxcrwlucz.supabase.co`, Mermaid's Supabase project.
5. Sign in with your Mermaid account in the browser window that opens.

If VS Code doesn't connect on its own, run **MCP: List Servers**, choose
**mermaid-mcp** and start it.

To edit the configuration file instead, add this to `.vscode/mcp.json` in your
project:

```json
{
    "servers": {
        "mermaid-mcp": {
            "type": "http",
            "url": "https://mcp.mermaid.ai/mcp"
        }
    }
}
```

Or, for all your projects, add this to `~/.copilot/mcp-config.json`:

```json
{
    "mcpServers": {
        "mermaid-mcp": {
            "type": "http",
            "url": "https://mcp.mermaid.ai/mcp",
            "tools": ["*"]
        }
    }
}
```

### Cursor

Add this to your Cursor MCP settings (`mcp.json`):

```json
{
    "mcpServers": {
        "mermaid-mcp": {
            "url": "https://mcp.mermaid.ai/mcp"
        }
    }
}
```

### Claude Code

```bash
claude mcp add --transport http mermaid-mcp https://mcp.mermaid.ai/mcp
```

Then run `/mcp` in Claude Code, choose **mermaid-mcp** and sign in.

### Other MCP clients

Add a remote MCP server with the URL `https://mcp.mermaid.ai/mcp` and choose
HTTP (Streamable HTTP). Clients that support OAuth discovery will prompt you to
sign in.

### Using a personal access token instead of OAuth

If your client doesn't support OAuth, generate a personal access token in your
Mermaid account settings and pass it in the `Authorization` header. For example,
in VS Code:

```json
{
    "servers": {
        "mermaid-mcp": {
            "type": "http",
            "url": "https://mcp.mermaid.ai/mcp",
            "headers": { "Authorization": "Bearer YOUR_PERSONAL_ACCESS_TOKEN" }
        }
    }
}
```

Restart your editor after changing its configuration.

## Tools

**Validation and rendering**

| Tool                                  | What it does                                                   |
| ------------------------------------- | -------------------------------------------------------------- |
| `validate_and_render_mermaid_diagram` | Checks diagram syntax and renders it, with a Mermaid live link |
| `get_diagram_title`                   | Generates a descriptive title for a diagram                    |
| `get_diagram_summary`                 | Writes a short summary of what a diagram shows                 |
| `list_tools`                          | Lists the available tools                                      |

**Mermaid account**

| Tool                           | What it does                       |
| ------------------------------ | ---------------------------------- |
| `list_mermaid_chart_projects`  | Lists the projects in your account |
| `list_mermaid_chart_diagrams`  | Lists the diagrams in a project    |
| `create_mermaid_chart_diagram` | Creates a diagram in your account  |
| `get_mermaid_chart_diagram`    | Opens a saved diagram              |
| `update_mermaid_chart_diagram` | Updates a saved diagram            |

## Example prompts

- "Create a sequence diagram for our checkout flow."
- "Read `src/services` and draw an architecture diagram of how the services talk
  to each other."
- "Check the Mermaid diagram in this README and fix any syntax errors."
- "Save this diagram to my Mermaid project called Platform."

## Troubleshooting

- **Every tool call is rejected:** sign in again, or check that your personal
  access token is valid and in the `Authorization` header.
- **The server doesn't appear:** check that your configuration matches the
  examples above, then restart your editor.

## Related

- [Mermaid Flow MCP Server](https://mermaid.ai/docs/mermaid-flow/mcp-server):
  build and run workflows drawn as flowcharts

## Support

- Docs: https://mermaid.ai/docs/ai/mcp-server
- Issue tracker: https://github.com/Mermaid-Chart/issue-tracker
- Discord: https://discord.gg/5dJPtRXUge
- Contact: https://mermaid.ai/contact-us?contactSubject=contactSales
