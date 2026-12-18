---
name: aiboom-360-skybox-environment
description: Generate atmospheric equirectangular-ready 2:1 horizon plates, weather mood studies, lighting skybox references, and slow moving sky domes for Unity, Unreal, Blender, and WebGL scenes via the aiboom.ai MCP server using muse_image_2, nano_banana_3, image_upscale, vivix_w12, and veo31_lite. Use when a user needs 360 environment backdrops, skybox concepts, or time-of-day mood studies.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom 360° Skybox & Environment Plate Studio

Produce seamless-ready `2:1` equirectangular horizon plates, time-of-day lighting studies, and animated sky backdrops via `https://aiboom.ai/mcp` for Unity, Unreal Engine, Blender, Three.js, and VFX lookdev.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Horizon-Validation Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **LDR vs 32-bit EXR Transparency:** Generated PNG skyboxes are clean **LDR visual backdrops and IBL color references**. For physically calibrated high-dynamic-range specular reflections in Blender/Unreal, pair the upscaled skybox plate with a matching directional sun lamp or tone-expand in a dedicated HDRI editor.
- **Check Horizon Before 4K:** Verify exact horizontal midline alignment and matching left/right edge brightness BEFORE quoting `image_upscale`.

## 2. Skybox & Atmospheric Deliverable Matrix

| Deliverable | Aspect / Format | Technical & Visual Function | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Equirectangular Skybox Plate** | `2:1` wide (`16:9` fallback) | Horizon locked at 50% vertical midline, clean zenith dome, uncluttered ground plane | `nano_banana_3` or `muse_image_2` -> `image_upscale` 4K |
| **Time-of-Day Mood Series** | `2:1` / `16:9` set | Identical mountain/city skyline across Dawn, Noon, Golden Hour, Storm, and Night | `muse_image_2` (anchor plate passed in `imageUrls`) |
| **Lighting Key-Direction Study** | `16:9` / `2:1` | Single unmistakable sun/moon disk position with clear shadow & sky-fill palette | `muse_image_2` (`$0.014` ref) |
| **Animated Sky Dome Backdrop** | `16:9` · `5s–8s` | Slow drifting stratocumulus clouds, aurora waves, or distant horizon storm glow | `vivix_w12` (`5s` · `$0.068` ref) or `veo31_lite` (`8s`) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Consistent Weather & Biome Variants (`muse_image_2` · `$0.014` ref):** Supports up to 10 `imageUrls` references — lock one master horizon silhouette first, then generate Dawn, Overcast, and Dusk variants without moving the distant peaks or skyline.
- **Atmospheric Cloud & Sky Realism (`nano_banana_3`):** Excels at volumetric cloud decks, alpine mist gradients, alien nebulae, and subtle atmospheric scattering.
- **4K Skybox Master (`image_upscale`):** Doubles clarity for wrapped 360 domes so clouds and distant ridgelines stay sharp inside wide-FOV game cameras.
- **Ambient Sky Motion (`vivix_w12` / `veo31_lite`):** Animates approved sky stills with slow parallax cloud drift or distant ambient wind/thunder soundbeds.

## 4. Exact `aiboom` MCP Workflow

1. Define biome, time of day, primary sun/moon azimuth, weather mood, and target engine (Unity/Unreal/Blender/Three.js).
2. Call `catalog` (`$0`) to verify live model IDs, widest supported panoramic aspect ratio (prefer `2:1` when listed, otherwise `16:9`/`21:9`), and `image_upscale` availability.
3. Call `quote` (`$0`) for the master skybox plate first, show the exact credit total, and wait for explicit user confirmation.
4. Run `start` -> `status`, inspect horizon levelness (`50%` height) and left/right edge match, then optionally quote time-of-day variants (`imageUrls` anchored) or `image_upscale` 4K.
5. Note any left/right edge seam touch-up needed in Blender, Photoshop Offset (`50%` horizontal), or Hugin before baking final engine cubemaps.

## 5. Equirectangular Geometry & Seam Guardrails

- **Horizon & Zenith Lock:** Specify `360-degree equirectangular panoramic environment projection, perfectly flat continuous horizon centered at exactly 50% vertical frame height, open airy upper sky zenith, clean unobstructed foreground.`
- **Wrap-Around Seam Rule:** Keep left and right outer 10% margins matching in sky hue, fog height, and cloud elevation — ban tall foreground trees, pillars, or cliffs touching the left/right edges so wrap-around edge blending stays effortless.
- **Zenith & Nadir Pinch Safety:** Keep the top 10% (zenith) and bottom 10% (nadir) softly graded without dense radial geometry or straight grids that pinch sharply at spherical poles.
- **Zero Camera Artifacts:** Forbid lens flares, cinematic letterbox bars, vignetting, or foreground silhouettes (people, tripods, birds) that distort unnaturally when mapped onto a sphere.
- **Original Worlds & Auto-Refund:** Build original skies or licensed site references only; failed upstream renders automatically refund 100% of credits on `aiboom.ai`.
