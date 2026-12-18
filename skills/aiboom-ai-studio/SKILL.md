---
name: aiboom-ai-studio
description: Generate AI videos, 2K/4K images, 4K upscales, and stereo music directly inside Claude Code, Cursor, Codex CLI, ChatGPT, or Antigravity via the official aiboom.ai MCP server (60+ live models including Kling 4.5, Nano Banana 3, Meta Muse 2.0, Vivix W1.2, Veo 3.1 Lite, and Suno V6). Use whenever a user wants to browse live AI media models, calculate exact pre-render credit quotes, replace fragmented $59/mo subscriptions or ComfyUI-aiboom workflows with agent-native generation, plan a storyboard, run confirmed renders, or poll job status.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom AI Studio (Official MCP Skill)

Generate commercial AI video, 2K/4K photography, 4K upscales, and stereo soundtracks directly from your AI coding or chat agent using one unified remote MCP server (`https://aiboom.ai/mcp`) — covering **60+ live models** at wholesale pricing (60–80% cheaper than legacy subscriptions via the `$9/mo` Wholesale Club, with **45 free starter credits** on eligible sign-in and 100% auto-refunds on failed renders).

> First-time setup for Claude Code, Cursor, Codex CLI, Claude Desktop, ChatGPT, or Antigravity takes under 60 seconds — see `references/mcp-setup.md`.

## 1. Strict MCP Spend-Control Sequence (Mandatory)

The `aiboom` MCP server (`https://aiboom.ai/mcp`) exposes 4 tools: `catalog`, `quote`, `start`, and `status`. Always obey this exact order:

1. **Discover live models (`catalog` — `$0`):**
   - Call `catalog` before naming model IDs, supported durations, resolutions, aspect ratios, or `maxRefs`. Never invent or guess model IDs or rates.
2. **Calculate exact server quote (`quote` — `$0`):**
   - Call `quote` with `modelId`, `seconds`, `resolution`, `aspect`, and `refCount` (when attaching reference image or audio URLs).
   - Present the exact server credit quote, model name, duration, resolution, and aspect ratio clearly to the user.
   - Note: each `quoteToken` is single-use and expires in 10 minutes. If it expires or was consumed, call `quote` again and obtain fresh confirmation before retrying `start`.
3. **Require explicit human confirmation before `start`:**
   - **NEVER call `start` automatically.** Wait for explicit user approval after presenting the exact quote (even if the user initially asked to "generate immediately").
   - For multi-shot batches or storyboards, present a clear per-shot and total credit table and confirm before launching `start`.
   - Pass the signed `quoteToken`, finalized `prompt`, and any user-provided public `https://` `imageUrls` or `audioUrls`.
4. **Poll until completion (`status` — `$0`):**
   - Call `status` with the `jobId` returned by `start` at reasonable intervals until finished, then return the temporary signed MP4, PNG, or MP3 download URL.
   - If an upstream render fails or times out, inform the user that `aiboom.ai` automatically refunds spent credits to their balance, and propose a prompt adjustment or alternative model from `catalog`.

## 2. Smart Model Routing (Verify Live IDs via `catalog`)

Inspect the live `catalog` response to match the user's goal to the most cost-effective model:

| Creative Goal | Recommended Route (Verify via `catalog`) | Typical Wholesale Club Role |
|---|---|---|
| **Rapid 5s drafts, hooks & B-roll** | `vivix_w12` (720p · 5s · up to 5 refs) | Lowest-cost visual test & cutaway clip (`$0.068` ref) |
| **Long cinema & anime shots (up to 45s)** | `kling45` (`480p` draft -> `1080p` master, start+end refs) | Action choreography, anime, narrative camera moves |
| **Multi-ref character/product acting + audio** | `muse_video_2` (up to 10 photo refs + native spatial audio) | Dialogue, consistent wardrobe, brand-accurate spots |
| **Clean 8s audio+video scenes** | `veo31_lite` (720p · 8s + audio) | Natural foley, tabletop orbits, establishing shots |
| **2K keyframes & crisp signage/text** | `muse_image_2` (up to 10 refs) / `nano_banana_3` | Cast turnarounds, product compositing, hero frames |
| **4K photo upscaling** | `image_upscale` | Crisp label/face upscaling prior to animation |
| **Original stereo soundtrack** | `suno-v6` (2 full stereo tracks per run) | Cinema score, commercial music bed, game OST |

## 3. Grounded Prompting Discipline (Zero AI Slop)

- **Camera & Optics:** Specify real physical focal lengths (`24mm wide`, `35mm handheld micro-shake`, `85mm shallow depth of field`, `slow dolly-in`) and natural motion blur.
- **Motivated Lighting:** Describe real light sources (`overcast side window`, `warm tungsten practicals`, `sodium streetlights on wet asphalt`) instead of vague buzzwords.
- **Tactile Realism:** Include physical details (fabric weave, condensation droplets, brushed metal grain, natural skin texture) and avoid synthetic clichés (`hyper-realistic 8k masterpiece`, `glossy CGI`).
- **Continuity via Keyframes:** For multi-shot sequences, generate a locked 2K keyframe first and reuse its public HTTPS URL in `imageUrls` across subsequent video shots.

## 4. Safety & Credential Hygiene

- Never ask users to paste passwords or payment card details into chat.
- Authentication happens strictly via OAuth 2.1 PKCE or the user's local `AIBOOM_MCP_TOKEN` environment variable (configured outside prompts/workflows).
- Respect copyright and platform rules: create original characters, licensed user assets, or public-domain themes only.
