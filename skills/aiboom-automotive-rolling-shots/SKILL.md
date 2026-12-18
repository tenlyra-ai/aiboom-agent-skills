---
name: aiboom-automotive-rolling-shots
description: Direct commercial automotive rolling-rig shots and car spec reels via the aiboom.ai MCP server featuring wet-asphalt tracking physics, clean undistorted body-panel specular reflections, directional wheel motion blur, and authentic engine and road audio using Meta Muse Image 2.0, Veo 3.1 Lite, Kling 4.5, Meta Muse Video 2.0, and Suno V6. Use when a user wants car commercials, dealership reels, or rolling shots.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Automotive Rolling Shots & Spec Reel Director

Direct sleek commercial car reels, dealership showcase clips, and automotive hero stills (`16:9` or `9:16`) via `https://aiboom.ai/mcp` — combining authentic camera-car rolling-rig physics, crisp body-panel reflections, accurate wheel blur, and grounded engine/road audio.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Vehicle-Geometry Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while building shot lists, locations, and budget quotes).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Body & Badge Lock Rule:** Always anchor the exact vehicle trim, headlight DRL signature, grille geometry, and wheel style from 1–3 real public HTTPS car photos in `muse_image_2` + `image_upscale` BEFORE quoting rolling video renders.

## 2. Five-Shot Automotive Spec Reel Architecture

| Shot | Duration | Visual & Kinetic Purpose | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Hero 3/4 Rolling Keyframe** | `2K -> 4K` | Locked exact trim, paint metallic flake, wet-asphalt horizon | `muse_image_2` + `image_upscale` | `$0.014` + live quote |
| **Shot 01 · Wet-Asphalt Low Rolling Rig** | `8s` | Bumper-height tracking shot + real tire spray & low exhaust note | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Shot 02 · Wheel & Caliper Blur Insert** | `5s` | Tight telephoto lock on spinning alloy spokes & damp asphalt streak | `vivix_w12` (720p · 5s) | `$0.068` |
| **Shot 03 · Overpass / Tunnel Specular Sweep** | `5s–10s` | Overhead sodium/LED light bars gliding cleanly across hood & roofline | `kling45` (`480p` draft -> `1080p`) | `$0.33` draft |
| **Shot 04 · Cockpit & Ignition Detail** | `4s–8s` | Driver hand on stitched leather wheel, cluster glow, subtle door thud | `muse_video_2` (720p · 4s / 8s) | `$0.432`–`$0.864` |
| **Automotive Score Bed (Optional)** | Full stereo track | Driving dark synthwave, minimalist percussion, or cinematic bass pulse | `suno-v6` (2 tracks) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Ask the user for 1–3 clear public HTTPS photos of the vehicle (`front 3/4`, `rear 3/4`, optional `interior/wheel`) plus paint finish (`satin graphite`, `metallic pearl white`, `gloss racing green`) and setting (`dusk coastal viaduct`, `wet downtown tunnel`, `misty mountain switchback`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `image_upscale`, `veo31_lite`, `kling45`, `muse_video_2`, `vivix_w12`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for the Hero 3/4 Keyframe + `image_upscale` first, along with the full spec-reel estimate.
4. Present the **Automotive Shot Matrix + Exact Credit Total** and wait for explicit user approval.
5. Render and verify the Hero 3/4 Keyframe (`start` -> `status`), inspect grille/headlights/badge accuracy, then run `veo31_lite`, `kling45` (`480p` draft before `1080p`), `vivix_w12`, and `muse_video_2` referencing the locked vehicle URLs.

## 4. Camera-Car Rig, Specular & Audio Prompt Grammar

- **Rolling-Rig Shutter Physics:** `Tracked from a low Russian-arm camera car matching vehicle speed at bumper height, 35mm anamorphic-clean prime lens, 1/60s motion-blur shutter — car body and badges remain tack-sharp while alloy wheel spokes spin smoothly and wet dark asphalt streaks backward.`
- **Clean Panel Reflections:** `Long uninterrupted dusk sky horizon and overhead tunnel light strips gliding smoothly along sculpted fender and hood creases — zero rippled bodywork, zero warped reflections, zero extra headlights.`
- **Authentic Sound Design (`veo31_lite` / `muse_video_2`):** Specify realistic propulsion (`deep refined twin-turbo low-RPM growl and wet tire hiss on damp tarmac` for ICE, or `subtle futuristic electric motor whine and quiet wind rush over wet pavement` for EV).
- **Rigid Chassis Rule:** Keep vehicle doors, mirrors, badges, and body panels completely rigid; drive energy from camera tracking speed, spinning wheels, mist wake, and passing light ribbons.

## 5. Continuity & Automotive Compliance Guardrails

- Use blank, brand-model, or clearly fictional show plates — never fabricate or copy real private license plates.
- Clearly distinguish actual dealership inventory (anchored strictly to real vehicle photos) from speculative concept renders.
- Depict controlled professional driving on open or closed roadways; avoid dangerous street-racing maneuvers around pedestrians or dense traffic.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
