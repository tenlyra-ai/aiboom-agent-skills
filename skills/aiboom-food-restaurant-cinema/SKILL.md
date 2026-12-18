---
name: aiboom-food-restaurant-cinema
description: Direct appetizing tabletop food commercials and restaurant reels via the aiboom.ai MCP server with rising translucent steam, slow-motion sauce pour and cheese-pull physics, warm practical restaurant lighting, and crisp ASMR-grade foley using Veo 3.1 Lite, Kling 4.5, Meta Muse Image 2.0, Vivix W1.2, and Suno V6. Use when a user wants restaurant promo videos, menu reels, or culinary cinema.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Food & Restaurant Cinema Director

Direct mouth-watering culinary commercials, delivery-app hero reels, and restaurant brand spots (`9:16` or `16:9`) via `https://aiboom.ai/mcp` — capturing believable slow-motion pours, backlit steam wisps, rich warm dining-room light, and crisp kitchen foley.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during dish shot-listing, lighting design, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Appetite Check Before Video:** Lock signature dish plating in a 2K `muse_image_2` still first (using the restaurant's real dish photo when available) so portion look, garnish, and ceramic plate stay faithful before spending on slow-motion video.

## 2. Five-Shot Culinary Cinema Architecture (25s–30s Reel)

| Shot | Duration | Appetite Trigger | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Hero Dish Anchor Still** | `2K -> 4K` | Signature plate composition for menu + video reference lock | `muse_image_2` + `image_upscale` | `$0.014` + live quote |
| **Shot 01 · Heat & Sear Opener** | `5s` | Cast-iron butter sizzle, wood-fire char flare, or crisp crust slice | `vivix_w12` (720p · 5s) | `$0.068` |
| **Shot 02 · Slow-Mo Pour / Cheese Pull** | `8s` | Glossy espresso crema, velvety sauce ribbon, or molten cheese stretch + foley | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Shot 03 · Finishing Garnish Drop** | `5s` | Slow-motion flaky sea salt, micro-herbs, or sesame shower onto plate | `kling45` (`480p` draft -> `1080p`) | `$0.33` draft |
| **Shot 04 · Steaming Table Hero Glide** | `8s` | Low table-level dolly-in across backlit rising steam + ambient dining hum | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Dining Atmosphere Score** | Full stereo track | Warm acoustic guitar, understated lounge jazz, or upbeat bistro groove | `suno-v6` (2 tracks) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Gather dish details, real public HTTPS dish/packaging photos (if available), venue mood (`dark ramen counter`, `sunlit bakery`, `candlelit Italian trattoria`), and aspect ratio (`9:16` or `16:9`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `nano_banana_3`, `veo31_lite`, `kling45`, `vivix_w12`, `muse_video_2`, `image_upscale`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for the Hero Dish Anchor Still first, plus the planned 4-shot video sequence and `suno-v6` bed.
4. Present the **Culinary Shot List + Exact Credit Total** and wait for explicit user approval.
5. Render and approve the Hero Dish Still (`start` -> `status`), then animate Shots 01–04 anchored to that URL (testing slow-mo garnish/pour physics in `kling45` `480p` before promoting to `1080p`) and poll `status` for all signed downloads.

## 4. Appetite Lighting, Fluid Physics & Foley Grammar

- **3/4 Backlight Rule (Mandatory for Steam & Glaze):** Place primary light behind the dish (`warm 3000K backlit tungsten key through translucent steam wisps, soft white bounce card camera-front to keep shadow sides rich and appetizing — never flat overhead fluorescent lighting`).
- **Tactile Culinary Textures:** Describe natural imperfections (`blistered leopard-spotted sourdough crust`, `glistening rich demi-glace meniscus`, `uneven hand-torn basil leaves`, `charred grill marks`, `fine oil droplets on broth surface`) — ban waxy CGI gloss and neon color casts.
- **Native Culinary Foley:** Pair `veo31_lite` shots with specific dry audio cues (`crisp cast-iron butter crackle`, `heavy ceramic plate set onto walnut wood`, `thick espresso pour into warm stoneware cup`, `crunchy crust tear`).
- **Table-Level Camera Angle:** Frame hero food at `15°–35°` diner eye-level with `50mm–85mm f/2.8` shallow focus and warm out-of-focus pendant bulbs in the deep background.

## 5. Continuity & Restaurant Listing Guardrails

- Keep tableware (matte stoneware, brass cutlery, dark walnut or travertine table) and lighting warmth identical across all shots by referencing the approved Hero Dish Still URL.
- For delivery apps and restaurant menus, represent real portion sizes and actual ingredients truthfully — never invent unlisted toppings or misleading allergen-free visuals.
- Lock branded takeout cups, pizza boxes, or wine labels strictly from real user photos via `muse_image_2` / `muse_video_2`.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
