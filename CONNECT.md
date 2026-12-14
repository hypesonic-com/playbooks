# Connect Hypesonic to Codex or Cursor

You do this once. You sign in with Google or email in your browser; there is no key to paste.

## Codex

Run this in a terminal. It adds Hypesonic and opens your browser to sign in:

```bash
codex mcp add hypesonic --url https://www.hypesonic.com/mcp
```

Then start a new Codex session. If you closed the browser before signing in, run
`codex mcp login hypesonic`.

## Cursor

Add this to `~/.cursor/mcp.json` (make the file if it isn't there):

```json
{
  "mcpServers": {
    "hypesonic": { "url": "https://www.hypesonic.com/mcp" }
  }
}
```

Then open Cursor's MCP settings, find `hypesonic` and sign in. Start a new chat.

## Other agents

Step by step, with screenshots: [Claude](https://www.hypesonic.com/agents/claude?ref=github) ·
[ChatGPT](https://www.hypesonic.com/agents/chatgpt?ref=github) · [Claude Code](https://www.hypesonic.com/agents/claude-code?ref=github) ·
[Gemini](https://www.hypesonic.com/agents/gemini?ref=github).

Anything else that supports remote MCP servers: add `https://www.hypesonic.com/mcp` and sign in when asked.

## Then

Paste a prompt from [any playbook](README.md#the-playbooks), with your website in it.
