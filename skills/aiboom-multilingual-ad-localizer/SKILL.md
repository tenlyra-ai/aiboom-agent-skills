---
name: aiboom-multilingual-ad-localizer
description: Adapt winning video and image ad creatives across EN, RU, ES, PT, JA, KO, DE, FR, TR, and AR markets via the aiboom.ai MCP server—preserving locked product identity while handling Arabic RTL safe zones, non-Latin text inspection, subtitle clearance, and culturally natural settings using live models (muse_image_2, nano_banana_3, vivix_w12, muse_video_2, veo31_lite, kling45, image_upscale, and suno-v6) with pre-render credit quotes. Use when localizing ads for international markets.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Multilingual Ad Localizer (10 Markets + Arabic RTL)

Scale a winning performance ad across **EN, RU, ES, PT, JA, KO, DE, FR, TR, and AR** markets via `https://aiboom.ai/mcp` — locking your real product verbatim while adapting environments, typography plates, subtitle clearance, spoken cadence, and right-to-left (`RTL`) visual flow naturally per country.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Script-Verification Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during market matrix planning, copy expansion checks, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Non-Latin Still Proof Gate:** ALWAYS render and verify Cyrillic (`RU`), Arabic (`AR`), Japanese (`JA`), Korean (`KO`), and Turkish (`TR`) headlines or offer plates in stills (`nano_banana_3`) BEFORE quoting animated video clips.
- **100% Auto-Refund:** Any failed upstream render automatically refunds credits on `aiboom.ai`.

## 2. Regional Localization & Safe-Zone Matrix

| Market Cluster | Layout & Typography Rules | Cultural & Setting Adaptation | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **`AR` (Arabic — RTL)** | **Mirror scene flow right-to-left** (hero focal right, CTA/badge lower-left); never horizontally flip brand packaging | Warm contemporary Gulf/Levantine interiors, respectful attire, right-aligned clean text margin | `muse_image_2` (unmirrored product lock) + `vivix_w12` / `muse_video_2` |
| **`JA` / `KO`** | High-clarity minimalist layout, bottom `30%` clear for crisp stacked subtitles & trust badges | Soft daylight Tokyo/Seoul apartments or clean studio aesthetics; concise high-trust copy | `nano_banana_3` (localized end card) + `veo31_lite` / `vivix_w12` |
| **`RU` / `DE` / `FR` / `TR`** | **+25–30% text expansion buffer** (wider negative space than English packshots) | Authentic European/Eurasian daylight kitchens, cafes, street architecture & local currency | `muse_image_2` + `vivix_w12` (5s localized hooks) + `image_upscale` |
| **`EN` / `ES` / `PT`** | Energetic short hooks (`<= 11 words` for `ES/PT` faster spoken cadence) | Bright relatable lifestyle settings; crisp handheld UGC or polished tabletop demo | `vivix_w12` (hooks) + `muse_video_2` / `kling45` (hero body) |
| **Regional Music Bed** | Subtle market-appropriate instrumental groove without competing lyrics | One shared bed per region cluster to maximize wholesale efficiency | `suno-v6` (2 stereo mixes per region cluster) |

## 3. Exact `aiboom` MCP Workflow

1. Collect the winning source creative brief, the user's real product photo URL (`https://`), target market codes (`EN/RU/ES/PT/JA/KO/DE/FR/TR/AR`), and localized short headlines/CTAs.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios (`9:16` / `4:5` / `1:1` / `16:9`), durations, and `maxRefs`.
3. Call `quote` (`$0`) per target market: localized environment keyframe (`muse_image_2`), optional offer plate (`nano_banana_3`), localized hook/hero clip (`vivix_w12` / `muse_video_2` / `veo31_lite`), optional `image_upscale`, and regional `suno-v6` stem.
4. Present the **Multi-Market Credit Table (Per-Country + Total)** and wait for explicit approval.
5. Render localized stills first (`start` -> `status`), inspect product label fidelity, Arabic RTL alignment, and local spelling with the user, then animate approved stills by passing their HTTPS URLs into `imageUrls`.

## 4. Arabic RTL, Label Lock & Localization Prompting Rules

- **Zero-Flip Packaging Rule (Critical for `AR`):** Never mirror a product image horizontally to create an Arabic layout — re-compose the scene right-to-left in `muse_image_2` while passing the original unmirrored product URL with `Preserve the exact product logo, label text, and orientation verbatim`.
- **Clean Text-Free Video Option:** For complex Arabic diacritics or dense CJK disclaimers, generate **clean text-free localized video plates** with generous negative space (`35%` left side for `AR`, bottom `30%` for `JA/KO`) so native vector typography is overlaid in the ad editor with 100% accuracy.
- **Voice & Subtitle Pacing:** Keep spoken hooks within `<= 12 words` (`EN/DE/FR/RU`) and `<= 11 words` (`ES/PT/TR/AR`) per 5-second beat, leaving clean bottom `28%` (`9:16`) subtitle clearance above platform buttons.
- **Avoid Stereotypes:** Use authentic modern everyday architecture, realistic daylight, and natural wardrobe rather than dated tourist clichés.

## 5. Continuity, Regulatory & Safety Guardrails

- Reuse one master product photo URL across every country variant so brand identity stays identical globally while environments localize naturally.
- Confirm local currency symbols, regional pricing, and required advertising disclosures with the user before baking offer cards.
- Never fabricate unapproved medical, financial, or region-restricted claims when translating copy.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never store credentials inside localization spreadsheets.
