---
name: aiboom-game-concept-art-sheets
description: Produce orthographic front, side, and back game concept art turnaround sheets for weapons, vehicles, props, and creatures with locked silhouettes and material callouts via the aiboom.ai MCP server using muse_image_2, nano_banana_3, image_upscale, and vivix_w12. Use when a user needs 3D modeling reference sheets, prop blueprints, creature turnarounds, or skin variants.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Game Concept Art & Orthographic Turnaround Studio

Design 3D-modeler-ready orthographic concept sheets (`front / side / back` + `3/4 hero view`) for weapons, vehicles, props, and creatures via `https://aiboom.ai/mcp` with consistent scale alignment, crisp mechanical seams, and clean material swatches.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Sheet-Approval Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Silhouette First, Variants Second:** Always lock ONE master concept sheet (`$0.014` ref via `muse_image_2`) and verify proportions, joints, and functional mechanics with the user BEFORE quoting faction skins, 4K `image_upscale`, or turntable previews.
- **100% Auto-Refund Safety:** Upstream failures refund automatically to the user's `aiboom.ai` balance.

## 2. Concept Sheet Deliverable Matrix

| Asset Category | Sheet Layout (`16:9` / `3:2`) | Modeler-Critical Details | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Weapons & Hero Props** | Side profile + top view + 3/4 exploded detail | Crisp trigger/grip ergonomics, barrel alignment, wear edges, material swatch blocks | `muse_image_2` -> `image_upscale` 4K |
| **Creatures & Characters** | Front + Side + Back neutral A-pose/T-pose | Shared horizontal eye, shoulder, hip, and ground lines; clear silhouette limbs | `muse_image_2` (multi-ref anchor) |
| **Vehicles & Mechs** | Side elevation + front + rear + 3/4 hero | Consistent wheelbase, axle height, panel gaps, cockpit hatch seams | `muse_image_2` -> `image_upscale` 4K |
| **Faction / Damage Variants** | Matching ortho layout via `imageUrls` lock | Preserves exact silhouette while swapping paint livery, rust, or glowing runes | `muse_image_2` (pass master sheet URL) |
| **Turntable Lookdev Clip** | `5s`–`8s` smooth 360° studio pedestal spin | Checks 3D volume read from approved single hero view | `vivix_w12` (`5s`) or `veo31_lite` (`8s`) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Orthographic Blueprints & Multi-View Alignment (`muse_image_2` · `$0.014` ref):** Primary workhorse — handles crisp multi-panel sheet layouts, legible short material labels, and up to 10 `imageUrls` references for consistent studio factions.
- **Organic Creature Exploration (`nano_banana_3`):** Ideal for early silhouette exploration (anatomy, carapace, plumage) before locking a clean turnaround sheet.
- **4K Modeling Reference (`image_upscale`):** Enlarges approved sheets to 4K so 3D artists can zoom into fasteners, stitching, and panel bevels inside Blender, ZBrush, or Maya.
- **Pedestal Turntable Preview (`vivix_w12` · `$0.068` ref / `veo31_lite` · `$0.203` ref):** Optional turntable spin from a clean single-angle hero render (never animate a multi-panel sheet directly).

## 4. Exact `aiboom` MCP Workflow

1. Confirm asset category, game genre/art style (stylized hand-painted, gritty military PBR, cel-shaded sci-fi), 3–4 core materials, and any user rough sketch URLs (`https://`).
2. Call `catalog` (`$0`) to verify live model IDs, `16:9`/`3:2` aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for the master orthographic concept sheet (`muse_image_2`), display the exact credit quote, and wait for explicit approval.
4. Generate (`start` -> `status`) and inspect panel-to-panel proportion alignment, functional joints, and lighting clarity with the user.
5. Pass the approved sheet URL in `imageUrls` for skin/damage variants, or quote `image_upscale` 4K for final handoff to 3D modeling.

## 5. Modeler-Ready Continuity & Quality Guardrails

- **Neutral Drafting Backdrop:** Always lock `clean uniform neutral mid-gray #D4D4D4 studio sheet background, flat even technical lighting, subtle soft contact occlusion only (zero dramatic smoke, zero lens flare, zero moody shadows obscuring seams).`
- **Orthographic Discipline:** Specify `true flat orthographic elevation views aligned along matching horizontal baseline guides, identical scale across front, side, and back views, zero fish-eye distortion.`
- **Clean Material Swatches, No Text Slop:** Request 3–4 small circular/square material swatches in a corner (`matte olive polymer`, `brushed gunmetal`, `oiled tan leather`) and either exact quoted 1-word labels or **no text at all** — never let models generate illegible annotation paragraphs.
- **Original Design Integrity:** Create original silhouettes and mechanisms from user briefs or licensed references — never clone copyrighted franchise weapons, mechs, or creatures.
