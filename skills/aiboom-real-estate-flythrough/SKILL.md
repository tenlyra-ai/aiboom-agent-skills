---
name: aiboom-real-estate-flythrough
description: Create golden-hour twilight architectural exteriors and steady interior room-to-room flythrough videos from real property listing photos via the aiboom.ai MCP server using Meta Muse Image 2.0, Kling 4.5 start-and-end keyframe glides, Veo 3.1 Lite ambience, and 4K image_upscale with zero warped walls. Use when a user wants real estate listing reels, twilight hero renders, or architectural tours.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Real Estate Twilight & Interior Flythrough Director

Transform standard real-estate listing photography into architectural-grade twilight hero exteriors and smooth, rectilinear interior video tours (`16:9` MLS/YouTube or `9:16` Reels/Shorts) via `https://aiboom.ai/mcp` — keeping walls plumb, rooms truthful, and motion steady.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Architectural-Truth Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during tour sequencing, lighting notes, and credit quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Real-Photo Anchor Rule:** NEVER invent property interiors from text alone for a real listing. Anchor every exterior and room motion clip directly to the user's real public HTTPS listing photos via `imageUrls`, and verify twilight relighting stills (`muse_image_2`) before spending on video.

## 2. Five-Shot Property Flythrough Architecture

| Shot / Asset | Duration | Property Marketing Role | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Twilight Hero Conversion** | `2K -> 4K` | Day-to-dusk exterior facade relight for MLS & listing cover | `muse_image_2` + `image_upscale` | `$0.014` + live quote |
| **Shot 01 · Dusk Exterior Push-In** | `8s` | Slow steady approach toward glowing glass entryway + calm dusk ambience | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Shot 02 · Living Space Gimbal Glide** | `5s–10s` | Smooth linear walkthrough connecting two real interior angles | `kling45` (`480p` draft -> `1080p`, 2 refs) | `$0.33` draft |
| **Shot 03 · Kitchen & Material Detail** | `5s` | Subtle lateral glide across marble island, oak millwork, and brass fixtures | `vivix_w12` (720p · 5s) | `$0.068` |
| **Shot 04 · Terrace / View Pull-Back** | `8s` | Calm pull-back revealing skyline, garden, or coastal view + gentle breeze | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Architectural Lounge Score** | Full stereo track | Warm minimalist piano, soft cello, or airy ambient acoustic bed | `suno-v6` (2 tracks) | `$0.081` |

A complete 4-shot property flythrough + twilight exterior keyframe + `suno-v6` score typically starts around **`$0.90` to `$1.50`** on `aiboom.ai` Wholesale Club (confirm exact live totals via `quote`).

## 3. Exact `aiboom` MCP Workflow

1. Request 3–6 crisp public HTTPS listing photos (`exterior facade`, `living room wide`, `living-to-kitchen angle`, `kitchen detail`, `balcony/terrace view`) and target format (`16:9` or `9:16`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `image_upscale`, `kling45`, `veo31_lite`, `vivix_w12`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for the Twilight Hero Conversion (`muse_image_2` + optional `image_upscale`) and the 4-shot flythrough sequence.
4. Present the **Property Tour Plan + Exact Credit Total** and wait for explicit user approval.
5. Render and verify the Twilight Exterior still (`start` -> `status`) to confirm intact roofline, windows, and landscaping, then run `veo31_lite`, `kling45` (`480p` draft using `[photo_A, photo_B]` bookends before promoting to `1080p`), `vivix_w12`, and `suno-v6`.

## 4. Rectilinear Camera & Twilight Lighting Grammar

- **Zero Warped-Wall Clause (Mandatory):** `24mm rectilinear architectural tilt-shift lens, strictly vertical parallel wall edges, door frames, and kitchen cabinetry, zero fisheye distortion, slow constant-speed motorized gimbal glide on one straight axis.`
- **Twilight Exterior Formula:** `Preserve exact house facade, windows, driveway, and trees verbatim; shift sky to clear deep cobalt blue hour 20 minutes after sunset, turn on warm 2700K interior recessed and pendant lights glowing naturally through windows, gentle warm pathway illumination.`
- **Single-Axis Motion Rule:** Use ONLY `slow straight push-in` or `gentle 12-degree lateral slide` per clip — never fast orbital pans or rapid zoom-outs that cause straight doorframes and tiles to swim.
- **Natural Daylight Interiors:** Keep interior room glides bright, airy, and neutral-warm (`soft daylight through sheer curtains, balanced exposure showing outdoor view cleanly without blown-out windows`).

## 5. Continuity & Real-Estate Disclosure Guardrails

- Strictly respect real-estate truth-in-advertising rules: NEVER remove permanent structural eyesores/power lines, invent nonexistent rooms, enlarge floorplans, or swap real neighborhood views with fake ocean/mountain vistas.
- Clearly label any twilight relighting or optional virtual staging as digitally enhanced in listing captions.
- Keep `imageUrls.length <= maxRefs` from `catalog`; failed upstream renders automatically refund 100% of credits on `aiboom.ai`.
