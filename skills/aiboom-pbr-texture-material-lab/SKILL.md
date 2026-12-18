---
name: aiboom-pbr-texture-material-lab
description: Generate seamless tileable orthographic PBR albedo material plates, trim sheets, and surface texture concepts for Blender, Unity, and Unreal Engine via the aiboom.ai MCP server using muse_image_2, nano_banana_3, and 4K image_upscale. Use when a 3D artist or game developer needs flat shadow-free tiling textures, surface studies, or high-resolution game material swatches.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom PBR Texture & Material Lab

Create flat, shadow-free, seamless-ready `1:1` orthographic material albedo plates and trim sheets via `https://aiboom.ai/mcp` engineered for clean tiling and downstream PBR map extraction (Normal, Roughness, Height, AO) in Blender, Unity, and Unreal Engine.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Two-Stage Upscale Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Verify Flatness Before 4K:** Always generate and inspect the base `1:1` albedo swatch (`muse_image_2` / `nano_banana_3`) for uniform exposure and tileability BEFORE quoting `image_upscale` to 4K.
- **Honest PBR Scope:** Image models produce **albedo / basecolor concepts**, not calibrated linear engine maps. Keeping lighting strictly flat and shadow-free ensures Substance Sampler, Materialize, or Blender shader nodes extract clean Height, Normal, and Roughness passes without baked sun shadows.

## 2. Surface & Trim-Sheet Production Matrix

| Asset Type | Aspect & Scale | Technical Requirements | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Architectural Surfaces** | `1:1` (`2m × 2m`) | Lime plaster, travertine, board-formed concrete; zero vignette or center hotspot | `muse_image_2` (`$0.014` ref) -> `image_upscale` 4K |
| **Natural Terrain & Ground** | `1:1` (`2m × 2m`) | Mossy soil, volcanic basalt, forest litter; uniform micro-scatter without focal landmarks | `nano_banana_3` or `muse_image_2` -> `image_upscale` 4K |
| **Metals, Weaves & Hard-Surface** | `1:1` (`0.5m × 0.5m`) | Brushed titanium, linen cloth, riveted hulls; crisp directional grain and micro-scratches | `muse_image_2` -> `image_upscale` 4K |
| **Game Trim Sheets** | `1:1` horizontal bands | Parallel strips of stone cornices, bevels, vents, and bolts aligned strictly to pixel horizontals | `muse_image_2` -> `image_upscale` 4K |
| **Weathering Variants** | `1:1` multi-state | Clean, damp, rusted, or mossy variants anchored to base swatch via `imageUrls` | `muse_image_2` (pass base plate URL) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Geometric & Precision Materials (`muse_image_2` · `$0.014` ref):** Best for brick courses, tile grout grids, sci-fi trim strips, and multi-ref material variants (`maxRefs: 10`) that must align across a single asset pack.
- **Organic Micro-Detail (`nano_banana_3`):** Strong choice for soil, bark, weathered rock, and natural botanical scatter where organic irregularity matters.
- **4K Texture Master (`image_upscale`):** Upgrades approved `1:1` plates to crisp 4K texel density for close-up hero props, ArchViz floors, and Unreal Nanite/parallax workflows.

## 4. Exact `aiboom` MCP Workflow

1. Confirm target engine (Blender/Unity/Unreal), real-world swatch dimensions (e.g., `1m × 1m` or `2m × 2m`), art style (photoreal PBR vs hand-painted stylized), and optional reference photo URL (`https://`).
2. Call `catalog` (`$0`) to verify live image and `image_upscale` model IDs, square `1:1` support, and `maxRefs`.
3. Call `quote` (`$0`) for 2–3 base `1:1` albedo swatch candidates (`muse_image_2` / `nano_banana_3`) and present the itemized quote for explicit approval.
4. Run `start` -> `status` on the approved base swatch, inspect edge uniformity and lighting flatness, and iterate if directional shadows or prominent landmarks appear.
5. Once the user approves the base albedo plate, call `quote` -> confirm -> `start` -> `status` with `image_upscale` for final 4K delivery.

## 5. Orthographic & Seamless-Ready Prompt Guardrails

- **Mandatory Camera Lock:** Include `strict 90-degree flat top-down orthographic view, parallel texture plane filling 100% of the frame edge to edge, zero perspective tilt, zero border or frame.`
- **Zero Baked Lighting Rule:** Specify `completely uniform shadowless diffuse overcast illumination, even luminance across center and all four corners, zero directional highlights, zero lens vignette.`
- **Anti-Repetition Check:** Avoid oversized unique stains, single large cracks, or bold contrasting rocks that telegraph an obvious grid when tiled `4×4` in-engine; remind the user to run a quick 50% offset seam pass in Photoshop/Krita/Substance before baking Normal/AO maps.
- **Safety & Auto-Refund:** Generate original textures or work from user-licensed surface scans only; upstream render errors refund 100% automatically on `aiboom.ai`.
