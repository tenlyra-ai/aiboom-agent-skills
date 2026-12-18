---
name: aiboom-marketplace-product-cards
description: Build high-CTR Amazon, Shopify, Wildberries, and Ozon product listing card stacks via the aiboom.ai MCP server using Meta Muse Image 2.0 real-photo product locking, Nano Banana 3 studio backdrops, clean infographic negative-space zones, and 4K image_upscale zoom-loupe exports. Use when a user wants marketplace hero packshots, e-commerce listing cards, lifestyle product scenes, or catalog photo sets.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Marketplace Product Cards & Hero Packshots

Produce click-winning Amazon, Shopify, Wildberries, and Ozon listing image stacks (`1:1` or `3:4`) via `https://aiboom.ai/mcp` — locking exact packaging geometry and label text from real supplier photos while keeping infographic margins crisp and zoom-ready at 4K.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while mapping card slots, marketplace aspect ratios, and copy zones).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Verify Packshot First:** Render and inspect Card 01 (`muse_image_2`) with the user to verify label spelling, proportions, and surface finish BEFORE quoting the remaining lifestyle and upscale batch.

## 2. Six-Card Marketplace Listing Stack

Align aspect ratios to the destination marketplace (`1:1` for Amazon/Shopify, `3:4` vertical for Wildberries/Ozon) and verify live model IDs via `catalog`:

| Card Slot | Conversion Role | Composition & Safe Zone | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Card 01 · Main Hero Packshot** | Search-grid CTR anchor | Pure `#FFFFFF` backdrop, `85%+` frame fill, natural soft floor contact shadow, zero badges | `muse_image_2` + `image_upscale` | `$0.014` + live upscale quote |
| **Card 02 · Feature Infographic Plate** | Top 3 benefits at a glance | Product anchored left/bottom; `40%` clean uniform negative space for icons & callouts | `muse_image_2` or `nano_banana_3` | `$0.014` / live quote |
| **Card 03 · Lifestyle Context Scene** | Real-world buyer envisioning | Natural daylight home/desk/kitchen setting matching target buyer tier | `muse_image_2` (multi-ref lock) | `$0.014` |
| **Card 04 · Scale & In-Hand Proof** | Eliminate size-return friction | Realistic human hand holding product or clear everyday scale prop beside it | `muse_image_2` | `$0.014` |
| **Card 05 · Material & Build Macro** | Justify premium price point | Tight close-up of stitching, brushed metal chamfer, seal, or nozzle texture | `nano_banana_3` + `image_upscale` | Live quote |
| **Card 06 · Optional 5s Listing Loop** | Video-enabled gallery boost | Gentle `12-degree` turntable glide from approved Card 01 or Card 03 URL | `vivix_w12` (720p · 5s) | `$0.068` |

## 3. Exact `aiboom` MCP Workflow

1. Collect 1–3 well-lit public HTTPS product photos (`front`, `three-quarter`, `detail/label`) plus the target marketplace (`Amazon`, `Shopify`, `Wildberries`, or `Ozon`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `nano_banana_3`, `image_upscale`, `vivix_w12`), aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for Card 01 first (or the full 5-card still stack + optional `image_upscale` pass).
4. Present the **Listing Stack Plan + Exact Credit Total** and wait for explicit human approval.
5. Render Card 01 (`start` -> `status`), confirm zero label drift with the user, then execute the approved lifestyle, infographic-ready, and `image_upscale` 4K exports.

## 4. Marketplace Lighting, Framing & Safe-Zone Grammar

- **Verbatim Product Lock:** Begin every reference prompt with `Preserve the exact silhouette, proportions, materials, color tone, and printed packaging typography from the referenced product photo verbatim — zero altered characters or invented logos.`
- **Clean Tabletop Lighting:** Specify `overhead 4x4 diffused scrim, twin vertical side softboxes for clean edge definition, subtle grounded contact shadow directly beneath base` — never harsh neon tints that distort true product color.
- **Platform Safe Zones:** On `3:4` Wildberries/Ozon cards, leave top `12%` and bottom `18%` uncluttered so marketplace promo tags, ratings, and price pills never obscure headlines or product caps. On Amazon Card 01, prohibit floating watermarks, callout ribbons, or unincluded accessories.
- **Infographic Negative Space:** When generating Card 02, request `clean matte neutral gradient on upper-right 42% of frame with zero props` so crisp vector typography can be layered cleanly without visual clutter.

## 5. Continuity & Marketplace Compliance Checklist

- Keep color temperature and product scale consistent across all 5–6 cards so the carousel reads like one studio shoot.
- Run `image_upscale` on every winning still intended for zoom-loupe inspection (`2000px+` crispness).
- Never fabricate regulatory marks (`FDA`, `CE`, `EAC`, `Organic`), fake awards, or unincluded bundle items in listing frames.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
