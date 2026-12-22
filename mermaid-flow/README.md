# Mermaid Flow MCP Server

The official MCP server for [Mermaid Flow](https://mermaid.ai/products/flow), a
visual environment for building and running agentic workflows.

| Detail                | Value                                                            |
| --------------------- | ---------------------------------------------------------------- |
| **Endpoint**          | `https://api.mermaid.ai/mcp/flow` (Streamable HTTP)              |
| **Authentication**    | OAuth 2.1 with Dynamic Client Registration (DCR)¹                |
| **Sign-in server**    | `https://ummcsnegloedxcrwlucz.supabase.co/auth/v1`               |
| **MCP Registry name** | `ai.mermaid/flow`                                                |
| **Requirements**      | A Mermaid account and an MCP client that supports remote servers |
| **Full docs**         | https://mermaid.ai/docs/mermaid-flow/mcp-server                  |

¹ Or use a Mermaid personal access token as `Authorization: Bearer <token>`.

This repository holds documentation only.

> Looking for diagrams? The separate
> [Mermaid MCP Server](https://mermaid.ai/docs/ai/mcp-server) creates and
> renders Mermaid diagrams.

## About Mermaid Flow

In Mermaid Flow, each workflow is drawn as a flowchart and written in plain
text. An AI agent runs it on our cloud engine, following the instructions in
each step and using only the services you connect to it. Runs start on demand,
on a schedule or by webhook.

Mermaid Flow MCP lets your AI assistant build, start and fix these workflows. It
works in tandem with the visual editor, where every change and run shows up
immediately. Describe a task, and your assistant drafts the workflow and helps
connect the services. Workflows run without access to your local machine, and
there's nothing to host yourself.

## Get started

- "Create a Mermaid Flow to label new issues and list urgent ones in Slack."
- "Schedule this flow for every weekday morning at 08:00."
- "Do any of my flows need attention?"

Some assistants also support our ready-made prompts. The exact syntax depends on
your assistant. In Claude Code:

- `/mermaid-flow:flow-create <goal>`
- `/mermaid-flow:flow-status`
- `/mermaid-flow:flow-check <your-flow>`

## How it works

Like your AI assistant, Mermaid Flow is an agent harness. The difference is who
holds the plan. An assistant has to remember the whole process while doing the
work. In Mermaid Flow, the flowchart holds the process, and the agent does one
step at a time.

- **Focused steps:** the agent gets the instructions for the step it's on, not
  the whole workflow. They're simpler to write and easier to follow, which also
  helps smaller models.
- **Fixed path:** the engine decides what runs next. At a decision, the agent
  picks from the branches in the flowchart.
- **Limited access:** a connected service can only be used in the steps linked
  to it.
- **Visible runs:** the editor shows how each step ran. When a run fails or
  falls short, your assistant can find out why and propose a fix.

## Setup

### Claude Code

```bash
claude mcp add --transport http --scope user mermaid-flow https://api.mermaid.ai/mcp/flow
```

Then run `/mcp` in Claude Code, choose **mermaid-flow** and complete the sign-in
in your browser. `--scope user` makes the server available in all your projects.

### ChatGPT

1. In ChatGPT on the web, open [Plugins](https://chatgpt.com/plugins), select
   the plus button and choose **Add custom MCP server**.
2. Enter `Mermaid Flow` as the name and `https://api.mermaid.ai/mcp/flow` as the
   server URL.
3. Choose **OAuth** for authentication.
4. Confirm the risk warning and select **Create as a plugin**.
5. Install the plugin and sign in with your Mermaid account when asked.
6. Start a new chat, type `@` and select **Mermaid Flow**.

If you don't see **Add custom MCP server**, your ChatGPT plan or workspace role
may not allow it.

### VS Code (GitHub Copilot)

1. Open the Command Palette (`Cmd+Shift+P` or `Ctrl+Shift+P`) and run **MCP: Add
   Server...**
2. Choose **HTTP** and enter `https://api.mermaid.ai/mcp/flow`.
3. Name the server `mermaid-flow`, then choose where to save it.
4. When asked, trust the server and allow it to authenticate. The sign-in
   address is `ummcsnegloedxcrwlucz.supabase.co`, Mermaid's Supabase project.
5. Sign in with your Mermaid account in the browser window that opens.

If VS Code doesn't connect on its own, run **MCP: List Servers**, choose
**mermaid-flow** and start it.

To edit the configuration file instead, add this to `.vscode/mcp.json` in your
project:

```json
{
    "servers": {
        "mermaid-flow": {
            "type": "http",
            "url": "https://api.mermaid.ai/mcp/flow"
        }
    }
}
```

Or, for all your projects, add this to `~/.copilot/mcp-config.json`:

```json
{
    "mcpServers": {
        "mermaid-flow": {
            "type": "http",
            "url": "https://api.mermaid.ai/mcp/flow",
            "tools": ["*"]
        }
    }
}
```

### Other MCP clients

Add a remote MCP server with the URL `https://api.mermaid.ai/mcp/flow`, choose
HTTP (Streamable HTTP), leave any API key field empty, and sign in when
prompted.

### Check that it works

Ask your assistant: **"List my Mermaid Flow workflows."** If it lists your
workflows, or says you don't have any yet, you're set up.

## Support

- Docs: https://mermaid.ai/docs/mermaid-flow/mcp-server
- Connect your tools: https://mermaid.ai/docs/mermaid-flow/connect-your-tools
- Run a workflow: https://mermaid.ai/docs/mermaid-flow/run-a-workflow
- Contact: https://mermaid.ai/contact-us?contactSubject=contactSales
