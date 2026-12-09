# MemoryBridge AI

Cursor plugin that connects agents to [MemoryBridge AI](https://memorybridge.ai), one memory you own and share across your AI tools.

Save a preference, a project convention or a decision once. Cursor finds it when it matters, and so do Claude, ChatGPT and the other tools you connect. You can see, edit, export and delete everything in your MemoryBridge AI dashboard.

## Install

1. Open **Cursor Settings > Plugins**.
2. Search for **MemoryBridge AI**.
3. Click **Install**, then complete the MemoryBridge AI sign-in prompt.

Or run `/add-plugin memorybridge` in chat.

You need a MemoryBridge AI account. [Create one for free](https://memorybridge.ai/create-account). Account creation is US only for now.

## What is included

| Component | What it does |
| --- | --- |
| MCP server | Connects Cursor to your memories at `https://memorybridge.ai/mcp` |
| Skill `memorybridge` | Tells agents when to look in your memories and how to save well |
| Command `/memory-find` | Finds what you saved about a topic and uses it in the current task |
| Command `/memory-save` | Saves one preference, convention, decision or fact |
| Command `/memory-suggest` | Suggests memories from the session for you to review |

## MCP

```json
{
  "mcpServers": {
    "memorybridge": {
      "type": "http",
      "url": "https://memorybridge.ai/mcp"
    }
  }
}
```

Auth is OAuth. Cursor opens the MemoryBridge AI authorization page when the plugin connects. Sign in with your MemoryBridge AI email and password, then select Authorize. There is no API key or client ID to configure.

If you added MemoryBridge AI to `.cursor/mcp.json` by hand before, remove that entry so the tools are not listed twice.

## What agents can do

| Tool | Capability |
| --- | --- |
| `search` | Find saved memories by meaning and by keyword |
| `fetch` | Read one memory in full, with its tags, category, importance and dates |
| `create` | Save one new memory when you ask |
| `update` | Correct or add to a memory you already saved |
| `extract` | Suggest several memories for you to approve in your Memory Inbox |

The hosted server is the source of truth for tool names and schemas.

## Example requests

- "What did I save about how we name database migrations?"
- "Remember that this repo uses pnpm, not npm."
- "Correct my saved note on the release day. It is Thursday now."
- `/memory-suggest` at the end of a planning session.

## Notes

- Tool calls run as the MemoryBridge AI account that authorizes the connection.
- Agents save a memory only when you ask. Suggestions made by `extract` wait in your [Memory Inbox](https://memorybridge.ai/app/inbox) and are not saved until you approve them.
- A `delete` tool is listed only on connections you have granted delete access to in MemoryBridge AI. You can always delete a memory in the dashboard.
- Card numbers, API keys and similar secrets found in a memory's text are redacted before it is stored. Do not save secrets on purpose.
- You can end this connection at any time under Connected AIs in the dashboard.
- A request to the server without a sign-in answers 401. That is expected and is how Cursor learns where to sign in.
- Right after the first sign-in, Cursor can take a moment to list the tools. If the server shows 0 tools, reopen the plugin page or restart Cursor, then start a new chat.

## Docs

- Cursor guide: https://memorybridge.ai/docs/cursor
- Connector reference: https://memorybridge.ai/docs
- How memory works: https://memorybridge.ai/docs/how-memory-works
- Privacy policy: https://memorybridge.ai/privacy
- Terms: https://memorybridge.ai/terms
- Support: hello@memorybridge.ai

## License

MIT for the files in this repository. The MemoryBridge AI name and logo are trademarks of Apex Leadership Lab, LLC and are not covered by that license.
