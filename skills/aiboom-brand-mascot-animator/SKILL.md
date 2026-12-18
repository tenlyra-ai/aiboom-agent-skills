---
name: aiboom-brand-mascot-animator
description: Animate an original brand mascot reference sheet into consistent 5-to-8 second social loops, seasonal greetings, reaction stickers, and product onboarding micro-clips via the aiboom.ai MCP server using Meta Muse Image 2.0 turnaround and loop-frame locks, Meta Muse Video 2.0, Kling 4.5 start-and-end bookend loops, Veo 3.1 Lite foley, and Suno V6 brand jingles. Use when a user wants mascot animations.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Brand Mascot Animator & Loop Studio

Turn an original brand mascot illustration, 3D figurine, or character sheet into rock-solid `5s–8s` animated social loops, onboarding welcomes, reaction stickers, and seasonal greetings via `https://aiboom.ai/mcp` — locking exact proportions, brand colors, and accessories across every clip.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Character-Lock Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while building the animation brief, pose sheets, and credit quotes).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Turnaround & Neutral-Pose First:** Before animating a single clip, anchor the mascot's exact medium (`2D flat vector`, `matte vinyl designer toy`, `needle-felted wool`, `soft 3D clay`) in a clean neutral keyframe (`muse_image_2`) and confirm ears, logo badge, eyes, and brand HEX colors with the user.

## 2. Brand Mascot Motion Pack Architecture

| Asset / Clip | Duration | Brand & Product Use Case | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Anchor 01 · Multi-Angle & Idle Still** | `2K` | Locked front/3-4 turnaround + exact neutral opening loop frame | `muse_image_2` (up to 10 refs) | `$0.014` |
| **Clip 01 · Welcome / Onboarding Wave** | `4s–8s` | Friendly app welcome, website hero loop, or intro greeting | `muse_video_2` (720p · 4s / 8s) | `$0.432`–`$0.864` |
| **Clip 02 · Seamless Seasonal Loop** | `5s` | Holiday/launch animation returning cleanly to frame 1 (`[KF, KF]`) | `kling45` (`480p` draft -> `1080p`, 2 refs) | `$0.33` draft |
| **Clip 03 · Quick Reaction / Sticker** | `5s` | Thumbs-up, lightbulb idea, or feature-pointer loop for social/chat | `vivix_w12` (720p · 5s) | `$0.068` |
| **Clip 04 · Celebration + Playful Foley** | `8s` | Confetti pop, happy jump, or checkout-success clip with charming audio | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Sonic Brand Jingle (Optional)** | Full stereo track | Bright 5–10s marimba/synth brand chime & upbeat social loop bed | `suno-v6` (2 tracks) | `$0.081` |

A starter mascot motion kit (Anchor 01 turnaround + 1 `muse_video_2` welcome + 1 `vivix_w12` sticker loop + `suno-v6` jingle) typically runs **`$0.60` to `$1.10`** on `aiboom.ai` Wholesale Club.

## 3. Exact `aiboom` MCP Workflow

1. Request 1–4 clean public HTTPS references of the brand's mascot (`front`, `side/back`, `brand logo badge`, `color palette`) plus target channel (`app UI 1:1`, `social Reels/Shorts 9:16`, `web banner 16:9`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `muse_video_2`, `kling45`, `vivix_w12`, `veo31_lite`, `image_upscale`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for Anchor 01 (`muse_image_2`) plus the selected animation clips (and `kling45` `480p` draft before `1080p` master).
4. Present the **Mascot Motion Pack + Exact Credit Table** and wait for explicit user approval.
5. Render and verify Anchor 01 (`start` -> `status`) first, then animate approved clips passing the locked anchor URL (plus `[KF_IDLE, KF_IDLE]` to `kling45` for true seamless looping), polling `status` until all signed MP4/PNG/MP3 links are ready.

## 4. Material Fidelity, Squash-Stretch & Loop Grammar

- **Immutable Design Clause:** Start every prompt with `Preserve the exact silhouette, head-to-body ratio, eye spacing, brand color palette, and signature accessory of the referenced mascot verbatim — zero added limbs, zero style drift.`
- **Medium-Accurate Rendering:** Lock the surface finish explicitly (`clean 2D flat editorial vector with crisp uniform dark outlines on solid matte backdrop`, or `tactile matte PVC designer vinyl figurine with soft studio overhead bounce and grounded contact shadow`). Never mix 2D vector lines with photorealistic 3D fur mid-clip.
- **Seamless Loop Choreography:** Describe one clear readable action (`gentle anticipation bend, cheerful right-hand wave with slight ear bounce, then smoothly settle back into exact neutral upright idle stance by final 0.5 seconds`). Keep the camera locked on a static tripod for clean website/UI compositing.
- **Clean Compositing Backdrop:** Place the mascot on a solid neutral, brand-HEX matte, or soft radial gradient backdrop with zero cluttered background props so clips drop effortlessly into landing pages, emails, and onboarding modals.

## 5. Continuity & Original-IP Guardrails

- Animate ONLY original user-owned brand mascots or newly created original characters — strictly zero copyrighted cartoon, anime, gaming, or competitor mascots.
- Keep `imageUrls.length <= maxRefs` from `catalog`, and test intricate seasonal animations in `kling45` `480p` before promoting to `1080p`.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
