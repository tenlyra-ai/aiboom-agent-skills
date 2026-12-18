# aiboom Agent Skills (`aiboom.ai`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![MCP Server](https://img.shields.io/badge/MCP-aiboom.ai%2Fmcp-black)](https://aiboom.ai/mcp)
[![Agent Skills](https://img.shields.io/badge/skills.sh-5_Free_Skills-brightgreen)](https://skills.sh)

**Official free `SKILL.md` pack for Claude Code, Cursor, OpenAI Codex CLI, Claude Desktop, ChatGPT, and Antigravity** — generate commercial AI video, 2K/4K photography, 4K upscales, and stereo music through one live remote MCP server (`https://aiboom.ai/mcp`) covering **60+ models** (Kling 4.5, Nano Banana 3, Meta Muse 2.0, Vivix W1.2, Veo 3.1 Lite, Suno V6) at **60–80% lower wholesale pricing** (`$9/mo` Wholesale Club + **45 free starter credits** on sign-in).

Every skill enforces a strict **`catalog` -> `quote` -> Explicit Human Confirmation -> `start` -> `status`** spend-control gate and benefits from **100% automatic credit refunds** on upstream render failures.

---

## Install in 10 Seconds (`skills.sh`)

Install all 5 skills interactively:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills
```

List all included skills:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills --list
```

Install a single skill directly:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills --skill aiboom-ai-studio
```

---

## Connect `https://aiboom.ai/mcp` (60 Seconds)

1. Sign in at **[https://aiboom.ai](https://aiboom.ai)** (45 free starter credits on eligible sign-in).
2. Add the official remote MCP server in your agent:

- **Claude Code:**
  ```bash
  claude mcp add --transport http aiboom https://aiboom.ai/mcp
  ```
- **Cursor (`.cursor/mcp.json`):**
  ```json
  {
    "mcpServers": {
      "aiboom": {
        "url": "https://aiboom.ai/mcp"
      }
    }
  }
  ```
- **OpenAI Codex CLI:**
  ```bash
  codex mcp add aiboom --url https://aiboom.ai/mcp --bearer-token-env-var AIBOOM_MCP_TOKEN
  ```
- **ChatGPT / Claude Desktop:** Connect remote MCP URL `https://aiboom.ai/mcp` via OAuth 2.1 PKCE.

---

## Included Skills (All Free · Apache-2.0)

| Skill | Use Case | Highlights |
|---|---|---|
| [`aiboom-ai-studio`](./skills/aiboom-ai-studio/SKILL.md) | **All-in-One AI Video, 4K Photo & Music Studio** | Unified control over 60+ live models (Kling 4.5, Nano Banana 3, Meta Muse 2.0, Vivix W1.2, Veo 3.1 Lite, Suno V6, 4K upscale) |
| [`aiboom-ugc-ad-factory`](./skills/aiboom-ugc-ad-factory/SKILL.md) | **15s Vertical `9:16` UGC & TikTok/Reels Ad Factory** | Modular 3-Hook + 1-Shared-Body matrix (`<$1.25` for 3 testable ad variants), anti-gloss handheld smartphone realism |
| [`aiboom-product-commercial`](./skills/aiboom-product-commercial/SKILL.md) | **Studio E-Commerce Product Video & Packshots** | Real product photo lock with zero label hallucination, tabletop lighting grammar, 22s 4-shot commercial under `$1.00` |
| [`aiboom-anime-sakuga-director`](./skills/aiboom-anime-sakuga-director/SKILL.md) | **2D Anime Sakuga & Action Choreography Director** | Kling 4.5 `480p` draft passes, start+end cel keyframe bookends (`muse_image_2`), Suno V6 battle OST |
| [`aiboom-short-drama-director`](./skills/aiboom-short-drama-director/SKILL.md) | **Vertical `9:16` 45s Micro-Drama Showrunner** | 5-act story spine, cast turnaround sheets, 180-degree axis discipline, stage-by-stage budget table |

---

## Links & Ecosystem

- **Studio & Free Starter Credits:** [https://aiboom.ai](https://aiboom.ai)
- **Live Machine-Readable Prices:** [https://aiboom.ai/prices.json](https://aiboom.ai/prices.json) · [https://aiboom.ai/llms.txt](https://aiboom.ai/llms.txt)
- **Glama MCP Listing:** [glama.ai/mcp/connectors/ai.aiboom/aiboom](https://glama.ai/mcp/connectors/ai.aiboom/aiboom)
- **ComfyUI Nodes:** [tenlyra-ai/ComfyUI-aiboom](https://github.com/tenlyra-ai/ComfyUI-aiboom)
- **Cinema Director Kit:** [tenlyra-ai/claude-ai-cinema-kit](https://github.com/tenlyra-ai/claude-ai-cinema-kit)
