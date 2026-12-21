# Optional: Connecting `https://aiboom.ai/mcp` (60-Second Setup)

All **aiboom.ai** skills use one official remote Streamable HTTP MCP endpoint:

```text
https://aiboom.ai/mcp
```

- **Start free:** Sign in at [https://aiboom.ai](https://aiboom.ai) (Google, Apple, Telegram, or email) to receive **45 free starter credits** on eligible sign-in.
- **Wholesale Club (`$9/mo` or `$69/yr`):** 60–80% cheaper per generation across 60+ live video, photo, and music models, with eternal non-expiring wallet balance and 100% auto-refunds on failed renders.
- **Live machine-readable prices:** [https://aiboom.ai/prices.json](https://aiboom.ai/prices.json) · [https://aiboom.ai/llms.txt](https://aiboom.ai/llms.txt)

---

## 1. Claude Code (CLI)

```bash
claude mcp add --transport http aiboom https://aiboom.ai/mcp
```

*(Complete the OAuth 2.1 browser prompt, or pass `--header "Authorization: Bearer $AIBOOM_MCP_TOKEN"` using a personal token from **Account -> MCP** on `aiboom.ai`.)*

## 2. Cursor

Add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "aiboom": {
      "url": "https://aiboom.ai/mcp"
    }
  }
}
```

## 3. OpenAI Codex CLI

```bash
codex mcp add aiboom --url https://aiboom.ai/mcp \
  --bearer-token-env-var AIBOOM_MCP_TOKEN
```

## 4. Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "aiboom": {
      "command": "npx",
      "args": ["-y", "mcp-remote@0.19.0", "https://aiboom.ai/mcp"]
    }
  }
}
```

## 5. ChatGPT (Custom MCP)

Open **Settings -> Apps / Plugins -> Add custom MCP server**, enter `https://aiboom.ai/mcp`, choose **OAuth**, and connect.

## 6. Antigravity

Configure a remote MCP server pointing to `https://aiboom.ai/mcp` (OAuth 2.1 PKCE or `AIBOOM_MCP_TOKEN` header).

---

## Security & Spend Control

- Never hardcode `AIBOOM_MCP_TOKEN` inside prompts, commits, or shared files.
- Every aiboom skill enforces **`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`**, so your agent never spends credits without showing the exact server-calculated quote first.
- Revoke any token or OAuth session in one click anytime in **Account -> MCP** at [https://aiboom.ai](https://aiboom.ai).
