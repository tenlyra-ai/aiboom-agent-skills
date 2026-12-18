---
name: aiboom-isometric-game-ui-icons
description: Create cohesive isometric game buildings, map tiles, RPG inventory item icons, and flat-background game UI asset packs with locked camera angle and unified style seed via the aiboom.ai MCP server using muse_image_2, nano_banana_3, image_upscale, and vivix_w12. Use when a game developer needs matching inventory icons, isometric structures, skill badges, or clean cutout-ready UI sprites.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Isometric & Game UI Icon Pack Studio

Build cohesive sets of isometric buildings, RPG inventory icons, currency symbols, and skill badges via `https://aiboom.ai/mcp` where camera pitch, outline weight, shading style, and cutout backgrounds stay identical across the entire game pack.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Anchor-First Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Style-Seed Anchor Rule:** NEVER batch-generate 10 icons blindly. Generate **Asset #1 (Style Anchor)** first (`$0.014` ref via `muse_image_2`), verify silhouette clarity, camera angle, and flat backdrop with the user, and ONLY THEN quote the rest of the pack passing Asset #1's URL in `imageUrls`.
- **100% Auto-Refund Safety:** Any failed upstream render refunds automatically on `aiboom.ai`.

## 2. Game Asset & UI Sprite Matrix

| Asset Type | Aspect & Framing | Projection & Cutout Contract | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Isometric Buildings & Tiles** | `1:1` · 12% outer margin | Strict 2:1 isometric angle (~30° pitch, 45° yaw), diamond base footprint, uniform top-left key light | `muse_image_2` (anchor in `imageUrls`) |
| **RPG Inventory Loot Icons** | `1:1` · 15% outer padding | Centered single item (potion, blade, relic), bold silhouette legible down to `64×64px` | `muse_image_2` (`$0.014` ref each) |
| **Skill Badges & Buff Emblems** | `1:1` circular/hex crest | Iconic high-contrast central glyph, clean bevel frame, zero random gibberish letters | `muse_image_2` -> optional `image_upscale` |
| **2×2 / 3×3 Pack Contact Sheet** | `1:1` grid exploration | Rapid visual exploration of 4–9 matching silhouettes before rendering standalone hero icons | `muse_image_2` or `nano_banana_3` |
| **Animated Loot / Idle Preview** | `1:1` / `16:9` · `5s` | Subtle floating bob, magic shimmer, or chimney smoke loop anchored to approved still | `vivix_w12` (`720p` · 5s · `$0.068` ref) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Cohesive Packs & Geometry Lock (`muse_image_2` · `$0.014` ref):** Essential for multi-item consistency — accepts up to 10 `imageUrls` references so every sword, shield, and tavern matches Asset #1's stroke thickness, bevel highlights, and isometric pitch.
- **Painterly Concept Exploration (`nano_banana_3`):** Useful when exploring lush hand-painted fantasy or stylized clay miniature aesthetics for Asset #1.
- **Retina / 4K Atlas Master (`image_upscale`):** Optional crisp upscale for large isometric landmarks or high-DPI Steam/tablet UI headers.
- **UI Micro-Animation Reference (`vivix_w12` · `$0.068` ref):** Generates 5-second idle glint or bobbing loops for shader/VFX reference.

## 4. Exact `aiboom` MCP Workflow

1. Lock art direction (crisp vector cel, hand-painted RPG painterly, cozy clay diorama, pixel-inspired clean render), backdrop color (`#FFFFFF` or `#181A24`), and exact item list.
2. Call `catalog` (`$0`) to verify live `1:1` image model IDs and `maxRefs`.
3. Call `quote` (`$0`) for **Asset #1 (Style Anchor)** ONLY, confirm with the user, and run `start` -> `status`.
4. Audit Asset #1 at small thumbnail scale (`64×64px` readability) and verify clean flat background edges with zero stray cast shadows.
5. Pass Asset #1's HTTPS URL inside `imageUrls` to quote and generate the remaining items in the pack (`quote` -> confirm -> `start` -> `status`), reusing the exact style header verbatim.

## 5. Isometric Lock, Cutout & Readability Guardrails

- **Locked Camera & Light Header:** Reuse verbatim across every item: `Strict orthographic isometric game asset at 30-degree elevation and 45-degree rotation, single consistent warm key light from upper-left, soft ambient fill, crisp readable silhouette.`
- **Clean Cutout Backdrop:** Specify `centered object with 15% breathing margin isolated on a completely flat uniform solid #FFFFFF background (no gradients, no ground floor tiles, no vignette, no floating UI borders)` so background removal / alpha masking stays razor-clean.
- **Zero Text & Zero Clutter:** Ban engraved runes that look like broken English letters and ban busy micro-detail that turns to mud when scaled down into an RPG inventory grid.
- **Original Art Only:** Design original game items and buildings from user briefs — never imitate trademarked game UI icons or copyrighted franchise sprites.
