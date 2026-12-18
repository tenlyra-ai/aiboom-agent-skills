---
name: aiboom-fashion-lookbook-motion
description: Direct editorial fashion lookbooks, natural textile drape and wind-physics reels, and runway micro-clips via the aiboom.ai MCP server using Meta Muse Image 2.0 and Meta Muse Video 2.0 multi-reference garment locking, Kling 4.5 480p-to-1080p motion passes, and Veo 3.1 Lite ambience. Use when a user wants apparel lookbook videos, DTC fashion campaign assets, or garment-accurate runway motion.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Editorial Fashion Lookbook & Motion Director

Create cohesive editorial fashion lookbooks and garment-faithful motion reels (`9:16` social/e-commerce or `16:9` campaign) via `https://aiboom.ai/mcp` — preserving seam construction, print repeats, silhouette cut, and authentic textile weight without mannequin stiffness or melting buttons.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Garment-Lock Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during capsule direction, look breakdown, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Two-Stage Lock Rule:** Lock the model + full garment silhouette in 2K stills (`muse_image_2`) FIRST and verify hemline, collar, pattern alignment, and fabric drape with the user before quoting any video motion passes.

## 2. Five-Asset Capsule Lookbook Architecture

| Deliverable | Duration / Format | Editorial Function | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Look 01 · Hero Full-Length Still** | `2K` (`4:5` or `9:16`) | Front-angle full outfit lock + location palette anchor | `muse_image_2` (up to 10 refs) | `$0.014` |
| **Look 02 · Three-Quarter / Back Still** | `2K` (`4:5` or `9:16`) | Collar, pocket, back drape & end-pose bookend | `muse_image_2` + `image_upscale` | `$0.014` + live quote |
| **Clip 01 · Runway / Street Stride** | `4s–8s` | Natural walking gait with locked garment print & hardware | `muse_video_2` (720p · 4s / 8s) | `$0.432`–`$0.864` |
| **Clip 02 · Wind & Textile Inertia** | `5s–8s` | Coat hem, silk skirt, or scarf catching controlled breeze | `kling45` (`480p` draft -> `1080p`) or `veo31_lite` | `$0.33` / `$0.203` |
| **Clip 03 · Fabric Weave & Detail Cut** | `5s` | Tight tactile macro of knit ribbing, twill grain, or zipper pull | `vivix_w12` (720p · 5s) | `$0.068` |
| **Campaign Audio Bed (Optional)** | Full stereo track | Minimalist runway bassline or crisp editorial house pulse | `suno-v6` (2 tracks) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Ask the user for 2–4 clean public HTTPS garment references (`flat-lay or ghost-mannequin front`, `back`, `fabric swatch/print close-up`) plus lookbook mood (`minimalist loft`, `overcast Paris courtyard`, `brutalist concrete runway`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `muse_video_2`, `kling45`, `veo31_lite`, `vivix_w12`, `nano_banana_3`, `image_upscale`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for Look 01 & Look 02 keyframes first, then present the **Capsule Production & Credit Table** for explicit user approval.
4. Render and verify Look 01 & Look 02 (`start` -> `status`). Confirm exact button count, sleeve length, and garment print fidelity.
5. Pass locked lookbook URLs + original garment refs into `muse_video_2` or `[Look 01, Look 02]` bookends into `kling45` (`480p` draft first before promoting to `1080p`), then poll `status` to deliver signed URLs.

## 4. Textile Physics, Optics & Editorial Lighting Grammar

- **Garment Weight & Drape Cues:** Name the actual textile behavior (`heavyweight 460gsm brushed cotton falling in structured folds`, `bias-cut matte silk rippling fluidly in a soft crosswind`, `raw selvedge denim holding crisp cuff creases`, `open-gauge merino knit catching side light`).
- **Editorial Camera Optics:** `Medium-format 85mm f/2.8 portrait lens, natural shallow depth of field, subtle organic 35mm film grain, slow steady dolly-back tracking model at hip height.`
- **Motivated Daylight:** Use `soft overcast courtyard shade with subtle stone bounce`, `directional north-facing industrial loft window`, or `late-afternoon golden facade reflection` — avoid synthetic studio rim glow or plastic skin smoothing.
- **Natural Movement Constraint:** Direct one restrained editorial gesture per 5–8s shot (`three unhurried strides forward with relaxed shoulders, one hand brushing coat lapel, subtle head turn toward camera`) so hems and prints never morph.

## 5. Continuity & Brand-Safety Guardrails

- Reuse the exact same Look 01 model + garment URL across all motion clips and keep `imageUrls.length <= maxRefs` from `catalog`.
- Never clone real celebrities, identifiable runway models without written release, or unauthorized luxury monograms/trademarks.
- Run `image_upscale` on final campaign stills destined for lookbook PDFs or storefront hero banners.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
