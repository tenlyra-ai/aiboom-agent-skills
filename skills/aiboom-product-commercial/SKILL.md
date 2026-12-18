---
name: aiboom-product-commercial
description: Produce studio-lit 15-30 second commercial product spots and e-commerce packshots via the aiboom.ai MCP server with zero label hallucination, real tabletop lighting rigs, crisp material macro physics, and exact pre-render credit quoting. Use when a user wants product promo videos, e-commerce hero visuals, or brand-accurate commercial packs.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Studio Product Commercial & Packshot Lock

Direct clean, agency-grade 15–30s product commercials (hardware, skincare, beverages, sneakers, watches, or digital apps) via `https://aiboom.ai/mcp` where brand labels, logos, and proportions stay faithful across every shot.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Label-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Zero-Hallucination Rule:** Never let a video model invent a brand label from text alone. Always anchor from the user's real product photo URL (`https://`) composited into a verified `muse_image_2` studio still — and inspect spelling/proportions with the user BEFORE quoting video renders.

## 2. Four-Shot Commercial Architecture (21s–25s Spot)

| Shot | Duration | Visual Function | Recommended Route | Club Reference |
|---|---|---|---|---|
| **01 · Macro Texture Reveal** | `5s` | Condensation bead, brushed metal chamfer, fabric weave | `vivix_w12` (720p · 5s) | `$0.068` |
| **02 · Studio Hero Orbit** | `8s` | Slow tabletop glide showing silhouette + specular highlight | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **03 · Real-World In-Use** | `4s–8s` | Human hand interacting naturally with locked product label | `muse_video_2` (720p · 4s / 8s) | `$0.432`–`$0.864` |
| **04 · Clean Packshot End** | `5s` | Subtle push-in with clean 35% negative space for tagline/CTA | `vivix_w12` (720p · 5s) | `$0.068` |
| **Original Audio Bed** | Full track | Minimalist luxury sound design or upbeat pulse (2 stereo mixes) | `suno-v6` | `$0.081` |

A complete 4-shot commercial + 3 studio keyframes (`muse_image_2`) + custom stereo audio typically runs **`$0.89` to `$1.45`** total on `aiboom.ai` Wholesale Club.

## 3. Exact `aiboom` MCP Workflow

1. Request 1–3 clean public HTTPS product photos (`front`, `angle`, `detail`) from the user.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for the hero studio packshot (`muse_image_2`) and optional `image_upscale` first — test lighting moods in stills (`$0.014` each) before spending on video.
4. Present the **Commercial Production & Budget Table** and wait for explicit approval.
5. Render and verify the studio packshot (`start` -> `status`), confirm label spelling with the user, then quote and render the approved video shots and `suno-v6` audio stem.

## 4. Tabletop Lighting & Material Physics Prompting

- **Verbatim Lock Clause:** Open with `Preserve the exact shape, proportions, surface finish, and typography of the referenced product verbatim — zero altered letters or invented logos.`
- **Real Lighting Fixtures:** Name real studio gear (`overhead 4x4 diffusion silk`, `hard strip softbox vertical specular highlight`, `white bounce card camera-right`, `black negative fill flag`).
- **Rigid Object Rule:** Keep solid hardware rigid and move ONLY the camera or environment (`slow 15-degree turntable glide`, `fine mist drifting behind silhouette`, `sunlight bar sliding across slate tabletop`). Keep sweeps under 20 degrees per 5s so front labels remain razor-sharp.
- **Packshot Safe Space:** Reserve 35% uncluttered negative space (right third for `16:9`, upper third for `9:16`) for brand copy and CTA overlays.

## 5. Quality & Refund Safety

- For intricate watch dials or small cosmetic text, run `image_upscale` on the approved still before animating.
- Pair physical materials with crisp dry foley (`heavy glass clink`, `brushed aluminum click`, `carbonated hiss`) via native audio models.
- Failed upstream renders automatically refund 100% of credits on `aiboom.ai`.
