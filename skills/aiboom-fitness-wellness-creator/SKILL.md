---
name: aiboom-fitness-wellness-creator
description: Produce authentic daylight gym, running, yoga, and mindfulness visual packs via the aiboom.ai MCP server with biomechanically natural athletic motion, clean HUD timer safe zones, tempo-matched audio, and live models (muse_image_2, nano_banana_3, vivix_w12, veo31_lite, kling45, muse_video_2, image_upscale, and suno-v6) backed by pre-render credit quotes. Use when a user wants fitness reels, coaching clips, or wellness app visuals.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Fitness & Wellness Creator Pack

Generate authentic, daylight-lit training, running, mobility, and mindfulness visual packs (`9:16` coaching reels or `16:9` wellness app modules) via `https://aiboom.ai/mcp` — prioritizing real athletic posture, natural sweat and light, and uncluttered overlay zones for workout timers and rep counters.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Form-Verification Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during routine breakdown, camera angle selection, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Athlete & Outfit Lock:** Render and verify 1 anchor still (`muse_image_2`) locking athlete identity, activewear colors, and gym/studio lighting BEFORE quoting multi-clip packs.
- **100% Auto-Refund:** Failed upstream renders automatically refund credits on `aiboom.ai`.

## 2. Training & Mindfulness Visual Pack Matrix

| Pack Asset | Duration / Spec | Creator & App Role | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Athlete & Space Anchor** | Still (`9:16` / `16:9`) | Lock physique, activewear palette & daylight space | `muse_image_2` (optional `image_upscale` for app hero) |
| **Program / Workout Cover** | Still (`1:1` / `9:16`) | Crisp workout title card (`20 MIN MOBILITY`) | `nano_banana_3` (legible bold display typography) |
| **Habit & Ritual Hook** | `5s` (`720p`) | Lacing trainers at dawn, unrolling cork mat, water pour | `vivix_w12` (fast low-cost intro/cutaway) |
| **Controlled Form Demo** | `8s`–`10s` | Steady lateral view of stride, hinge, plank, or yoga flow | `veo31_lite` (8s + ambient breath/footsteps) / `kling45` (10s) |
| **Coach Spoken Cue Clip** | `4s–8s` | Consistent coach speaking form reminder with room audio | `muse_video_2` (up to 10 photo refs + spatial audio) |
| **Mindfulness Recovery Loop** | `5s` (`720p`) | Sunlit seated breathwork, calm stretch, slow chest rise | `vivix_w12` (5s calm background loop) |
| **Tempo-Matched Audio Bed** | Stereo track | `128 BPM` clean drive for HIIT/run or `60 BPM` breath pad | `suno-v6` (2 stereo instrumental versions) |

## 3. Exact `aiboom` MCP Workflow

1. Confirm modality (`strength`, `running`, `pilates/yoga`, `meditation`), target ratio (`9:16` social vs `16:9` app), and whether the user is supplying real coach/apparel HTTPS photos.
2. Call `catalog` (`$0`) to verify live model IDs, durations, aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for the athlete/space anchor (`muse_image_2`), ritual hooks, movement demos, optional cover card (`nano_banana_3`), and `suno-v6` tempo track.
4. Present the **Fitness Pack Shot & Credit Table** and wait for explicit human approval.
5. Render and inspect the athlete/space keyframe first (`start` -> `status`), then pass its URL in `imageUrls` across all movement clips so lighting, wardrobe, and studio floors match seamlessly.

## 4. Biomechanical Realism & HUD Safe-Zone Rules

- **Choose Clean, Grounded Movements:** Favor steady, biomechanically reliable actions (easy morning jog stride, controlled goblet squat, plank hold, downward-dog breath, seated meditation) over chaotic rapid flips or crowded multi-barbell lifts that cause limb warping.
- **Stable Instructional Framing:** Place the camera at a steady `45-degree` or clean lateral profile on a `locked tripod or smooth slow track` so posture alignment is unmistakable.
- **Daylight Authenticity:** Specify `natural morning window daylight across pale oak floor, breathable matte cotton/nylon activewear, subtle natural skin sheen, unretouched realism` — avoid oily neon bodybuilding clichés.
- **Workout HUD Safe Zones:** Keep top `18%` uncluttered for countdown timers/exercise labels and bottom `26%` (`9:16`) free of feet/hands so captions and progress bars stay legible.

## 5. Health Claims & Safety Guardrails

- Never generate deceptive "before/after" body transformations, unverified medical cures, or dangerous lifting posture.
- Anchor real brand apparel logos from user HTTPS product photos via `muse_image_2`; never invent third-party sneaker or sportswear marks.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never paste secrets into chat or coaching apps.
