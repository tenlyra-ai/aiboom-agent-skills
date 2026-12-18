---
name: aiboom-beauty-skincare-macro
description: Direct macro skincare and cosmetic product visuals via the aiboom.ai MCP server featuring realistic viscous serum droplets, cream textures, unretouched natural skin pores without plastic AI gloss, and exact bottle label preservation using Meta Muse Image 2.0, Veo 3.1 Lite, Meta Muse Video 2.0, and 4K image_upscale. Use when a user wants beauty ads, skincare macro shots, or cosmetic texture reels.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Beauty & Skincare Macro Studio

Produce tactile skincare, fragrance, and cosmetics visuals (`9:16` or `16:9`) via `https://aiboom.ai/mcp` — capturing authentic glass caustics, viscous fluid rheology, real human skin pores (zero plastic airbrushed sheen), and razor-sharp cosmetic typography.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Label-Accuracy Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during shot planning, texture direction, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Small-Type Lock Rule:** Cosmetic bottles carry tiny active-ingredient percentages (`10% Niacinamide`, `SPF 50+`). Always lock the bottle in `muse_image_2` from the user's real product photo and run `image_upscale` BEFORE animating so micro-typography stays legible.

## 2. Five-Shot Beauty & Skincare Visual Suite

| Asset / Shot | Duration | Tactile & Brand Function | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Hero Packshot Keyframe** | `2K -> 4K` | Exact bottle/jar silhouette, frosted glass caustics, verified label | `muse_image_2` + `image_upscale` | `$0.014` + live quote |
| **Shot 01 · Texture Swatch Macro** | `5s` | Slow cream smear, whipped gel ribbon, or fine mist bloom | `vivix_w12` (720p · 5s) | `$0.068` |
| **Shot 02 · Glass Dropper & Ripple** | `8s` | Single viscous serum bead detaching from glass pipette + soft wet foley | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Shot 03 · Real Skin Application** | `4s–8s` | Fingers patting serum onto unretouched cheekbone holding real bottle | `muse_video_2` (720p · 4s / 8s) | `$0.432`–`$0.864` |
| **Shot 04 · End-Card Hero Push** | `5s` | Subtle linear push-in on locked bottle with clean `35%` CTA negative space | `vivix_w12` (720p · 5s) | `$0.068` |
| **Ambient Sonic Bed (Optional)** | Full stereo track | Delicate minimalist water-harp / soft spa acoustic pulse | `suno-v6` (2 tracks) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Request 1–3 crisp public HTTPS bottle/jar photos (`straight-on front label`, `cap/dropper detail`) plus formula texture (`clear watery serum`, `amber botanical oil`, `whipped matte barrier cream`).
2. Call `catalog` (`$0`) to confirm live model IDs (`muse_image_2`, `nano_banana_3`, `image_upscale`, `vivix_w12`, `veo31_lite`, `muse_video_2`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for the hero bottle still and optional `image_upscale`, plus the proposed video shot list.
4. Show the itemized **Beauty Production & Credit Table** and wait for explicit user approval.
5. Render and verify the hero bottle still (`start` -> `status`), check exact label text with the user, then animate Shots 01–04 referencing the locked bottle URL and poll `status` for signed outputs.

## 4. Macro Optics, Rheology & Real-Skin Prompting

- **Anti-Plastic Skin Clause:** Always include `Unretouched natural human skin photographed in soft diffused daylight, visible fine pores, subtle natural tone variation, fine vellus hairs, healthy hydrated sheen — strictly zero airbrushed porcelain smoothing, zero waxy CGI gloss.`
- **Formula Rheology Tokens:** Specify exact physics: `slow honey-viscous clear hyaluronic bead stretching with surface tension before detaching`, `tiny suspended micro-bubbles inside amber glass dropper`, `thick matte ceramide cream holding crisp spatula ridges`.
- **Macro Tabletop Lighting:** `100mm 1:1 macro lens at f/4, rear frosted-acrylic backlight creating clean luminous glass caustics, overhead white silk diffusion, subtle silver bounce card camera-right, wet travertine or cool frosted slate base.`
- **Bottle Motion Discipline:** Keep camera rotation under `15 degrees` per 5s clip so front-facing brand typography never stretches or blurs.

## 5. Continuity & Cosmetic Compliance Guardrails

- Preserve exact `ml/fl oz` volume, active percentages, and brand spelling from the real packaging photo — never invent new numbers or claims.
- Do not fabricate unverified clinical/medical claims (`cures acne`, `dermatologist proven in 48 hours`, `botox alternative`) in scripts or on-screen copy.
- Keep skin tone, lighting temperature, and nail/hand styling consistent between Shot 02 and Shot 03 by reusing the approved still URL in `imageUrls`.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
