---
name: aiboom-camera-shot-grammar
description: Translate rough story beats or vague emotional cues into camera-ready cinematography prompts specifying focal length, motivated practical lighting, physical blocking, and single-axis camera moves calibrated for the aiboom.ai MCP server (muse_image_2, nano_banana_3, veo31_lite, muse_video_2, kling45, vivix_w12). Use for shot design or broken-take fixes.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Cinematic Shot Designer & Camera Grammar Engine

Replace vague AI buzzwords ("cinematic", "epic", "ultra-realistic", "sad") with concrete focal length, motivated practical lighting, physical blocking, and single-axis camera moves that execute reliably on the first take via `https://aiboom.ai/mcp`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while drafting optical prompts or diagnosing broken takes).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Keyframe-First Discipline:** Lock complex lighting and composition on a `$0.014` `muse_image_2` still BEFORE spending on video motion; never call `start` without explicit user approval (`aiboom.ai` issues **100% auto-refunds** on failed renders).

## 2. Deliverable Triage (Confirm Scope First)

1. **Keyframe Still Prompt (`image`):** Optical composition, lens focal length, motivated key/fill/rim light, and surface micro-texture (`muse_image_2` / `nano_banana_3`).
2. **Single Motion Shot (`video`):** Frame-0 anchor + physical micro-action + strictly ONE camera trajectory + native foley/dialogue (`4s`, `5s`, or `8s`).
3. **3–6 Shot Continuity Sequence:** Shot-size ladder (`WS -> MS -> OTS -> CU -> ECU`), locked 180-degree axis, matched eye-lines, and cut-on-action bridges.
4. **Broken-Take Diagnosis:** Identify why a prior take warped faces, drifted camera speed, or looked CGI-plastic, then supply a drop-in surgical prompt fix.

## 3. Emotion-to-Camera Translation Matrix

Never prompt an abstract emotion label — prompt the physical optics that create that emotion on screen:

| Abstract Intent | Shot Scale & Lens | Motivated Practical Light | Single Camera Trajectory | Physical Subject Cue |
|---|---|---|---|---|
| **Dread / Suspicion** | Tight `MS` / `OTS`, `85mm` shallow DoF | Flickering cold fluorescent (`5600K`) + unlit doorway behind | Imperceptible slow dolly-in (`0.2 m/s`) | Rigid shoulders, eyes flicking off-axis, fingers near pocket |
| **Isolation** | Wide `EWS`, `24mm` rectilinear | Single warm sodium streetlamp (`2700K`) on wet asphalt, cyan mist | Locked static tripod frame | Tiny silhouette still as passing headlights sweep concrete |
| **Urgency / Panic** | Chest-up `MCU`, `35mm` handheld | Strobing amber hazard beacon reflecting across wet glass | Lateral handheld track alongside subject | Breath vapor, coat hem whipping back, sharp glance behind |
| **Dominance / Power** | Low-angle `MS`, `28mm` tilted up | Strong backlit rim through rain haze, face 60% in shadow | Slow controlled pedestal/crane rise | Unhurried posture, deliberate slow chin turn toward lens |
| **Intimacy / Confession** | Close-up `CU`, `50mm` T1.8 | Soft tungsten practical lamp camera-left (`3200K`), subtle catchlight | Gentle push-in settling to stillness | Micro-pause before speaking, subtle swallow, damp lower lid |

## 4. Optical Model Routing (`catalog`-Verified)

Always verify live IDs, durations, resolutions, and `maxRefs` via `catalog` before quoting:

- **Signage, Reflections & Architecture Keyframes:** `muse_image_2` (2K · `$0.014`, up to 10 refs).
- **Photoreal Skin, Fabric & Portrait Keyframes:** `nano_banana_3` (2K · `$0.085`, up to 4 refs) + optional `image_upscale` (4K) before tight hero close-ups.
- **Wide Atmospheric Tracking & Weather Physics:** `veo31_lite` (720p · 8s + audio · `$0.203`).
- **Sustained Acting, Micro-Expressions & Multi-Ref Continuity:** `muse_video_2` (720p · 4s `$0.432` / 8s `$0.864`, up to 10 refs).
- **Kinetic Blocking Drafts & Fast Inserts:** `kling45` (`480p` Draft · 5s · `$0.330`, start + optional end keyframe) or `vivix_w12` (720p · 5s · `$0.068`).

## 5. Exact `aiboom` MCP Sequence

1. Call `catalog` (`$0`) to verify aspect ratio (`16:9` / `9:16`), allowed durations, and `maxRefs`.
2. Call `quote` (`$0`) for the anchor keyframe (`muse_image_2`) and motion shot (`veo31_lite`, `vivix_w12`, `kling45`, or `muse_video_2` with `refCount`).
3. Present finished Keyframe Prompt + Motion Prompt + exact USD/credit quote and wait for user approval.
4. Render the keyframe first (`start` -> `status`), verify framing/lighting, then pass its signed URL via `imageUrls` into the video `start` -> `status`.

## 6. Six-Part Anti-Plastic Prompt Formula

1. **Aspect + Stock:** `16:9 widescreen, 35mm anamorphic cinema lens, fine organic film grain, matte wet textures (zero glossy CGI sheen).`
2. **Camera & Single Move:** Exact scale + one physical rig (`tripod`, `dolly`, `Steadicam`, `handheld`) + strictly ONE direction.
3. **Subject & Blocking:** Concrete posture, wardrobe texture, and physical trajectory from `t = 0s` to `t = end`.
4. **Motivated Lighting:** Name real fixtures in/near frame (`2700K sodium canopy`, `flickering kiosk tube`, `headlight sweep`) + shadow ratio.
5. **Atmospheric Depth:** Foreground/midground/background layering (`rain-beaded railing in foreground blur`, `steam vent drifting behind`).
6. **Acoustic Bed (Video):** Concrete foley + vocal texture; include `zero background music` when layering an external `suno-v6` (`$0.081`) score.

## 7. Anti-Drift & Safety Checklist

- **One Move Rule:** Reject stacked moves (`orbit + crane + whip-pan`) inside a 4–8s clip; split complex moves into two clean cuts.
- **Zero Buzzword Filler:** Strip "masterpiece, 8k, hyperrealistic, cinematic lighting" and replace with optical lens + practical light fixture.
- **Anti-Plastic Surface Cues:** Name skin pores, damp stray hairs, fabric creases, and imperfect reflections; maintain the 180-degree screen axis across reverse cuts.
- **Original Visuals Only:** Never clone copyrighted film stills or living actors' likenesses; always keep `imageUrls.length <= maxRefs`.
