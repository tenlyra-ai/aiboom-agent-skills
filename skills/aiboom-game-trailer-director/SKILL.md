---
name: aiboom-game-trailer-director
description: Direct indie and AAA game reveal trailers via the aiboom.ai MCP server combining world lore cold opens, gameplay-mood hero shots, verbatim game title cards, and Suno V6 orchestral or synth OST stems using muse_image_2, nano_banana_3, vivix_w12, veo31_lite, kling45, and muse_video_2. Use when a user wants a Steam reveal trailer, teaser cutdown, or vertical game launch promo.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Game Reveal Trailer Director

Direct cinematic indie and AAA game reveal trailers (`16:9` Steam/YouTube reveals or `9:16` vertical cutdowns) via `https://aiboom.ai/mcp` with coherent biome art direction, readable gameplay mood, verbatim title cards, and custom stereo OST.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Pre-Vis Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Pre-Vis First Rule:** Lock the world's visual bible in 2K keyframes (`muse_image_2` / `nano_banana_3`) and test trailer pacing in `480p`/`720p` draft video cuts (`vivix_w12` or `kling45` `480p`) BEFORE promoting hero beats to `kling45` `1080p`.
- **Zero-Risk Retries:** Upstream render failures refund 100% of credits automatically on `aiboom.ai`.

## 2. Five-Beat Game Reveal Architecture (28s–40s Trailer)

| Beat | Duration | Dramatic Purpose | Model Route (Verify via `catalog`) |
|---|---|---|---|
| **01 · World Lore Cold Open** | `5s–8s` | Establish biome scale, weather, and atmospheric mystery | `veo31_lite` (`720p` · 8s + audio) or `vivix_w12` (`5s`) |
| **02 · Hero / Boss Silhouette** | `5s` | Introduce protagonist stance or looming threat with locked armor | `kling45` (`480p` draft -> `1080p`, start+end `muse_image_2` refs) |
| **03 · Gameplay-Mood Hero Cut** | `5s–8s` | Evoke actual camera perspective (over-shoulder, isometric, side-scroll) | `muse_video_2` (multi-ref world lock) or `kling45` |
| **04 · Climax Escalation Cuts** | `2 x 5s` | Rapid ability release, traversal rush, or arena hazard burst | `vivix_w12` (`720p` · 5s · `$0.068` ref each) |
| **05 · Title Card & Wishlist Slate** | `5s` | Exact game logo key art over drifting embers/mist + silence drop | `muse_image_2` title still -> `vivix_w12` (`5s`) |
| **Custom Game OST Stem** | Full track | Hybrid orchestral/synth motif with braaam swell & title-drop hit (2 tracks) | `suno-v6` (`$0.081` ref) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Biome & Title Keyframes (`muse_image_2` · `$0.014` ref / `nano_banana_3`):** Lock art direction (stylized painterly, low-poly retro, gritty realism, dark fantasy ink) and render exact quoted game title text with zero mangled letters.
- **Hero Action & Camera Sweeps (`kling45`):** Best for sweeping crane reveals, combat anticipation-impact beats, and `KF-START`/`KF-END` bookend continuity (`480p` draft `$0.33` ref -> `1080p` master).
- **Character Ensemble & Armor Fidelity (`muse_video_2`):** Up to 10 photo refs for recurring protagonist emblems, capes, and companions.
- **Fast Cutaways & Title Motion (`vivix_w12` · `$0.068` ref / `veo31_lite` · `$0.203` ref):** Affordable environmental inserts, ambient foley establishes, and calm animated end-slates.
- **Reveal Score (`suno-v6` · `$0.081` ref):** Request instrumental-only score with a clear quiet intro, rhythmic build, and sharp break for the title reveal.

## 4. Exact `aiboom` MCP Workflow

1. Gather game genre, engine aesthetic, exact game title spelling, target aspect (`16:9` / `9:16`), and any real concept art or gameplay screenshot URLs (`https://`).
2. Call `catalog` (`$0`) to verify live model IDs, supported durations, resolutions, and `maxRefs`.
3. Call `quote` (`$0`) for the World Bible keyframes + Title Card (`muse_image_2`) first, present the itemized credit table, and wait for explicit approval.
4. Generate and review keyframes (`start` -> `status`); verify title spelling, protagonist silhouette, and palette cohesion with the user.
5. Quote the draft video cuts + `suno-v6` OST (`quote` -> confirm -> `start` -> `status`), and only promote approved hero cuts to `1080p` or `image_upscale` 4K key art.

## 5. Continuity, Gameplay Honesty & IP Guardrails

- **No Garbled AI HUDs:** Never ask video models to generate health bars, minimaps, or tiny Steam badges — render clean gameplay-angle footage and composite real UI in post.
- **Shared Visual Anchor:** Pass the approved biome/protagonist keyframe URL inside `imageUrls` across consecutive cuts so fog color, armor trim, and art shader stay identical.
- **Title Safe Zone:** Keep the game title centered with 25% dark or quiet backdrop margin; verify every letter before animating the end-slate.
- **Original IP Only:** Build from the user's original game world, licensed assets, or public-domain folklore — never copy trademarked studio franchises, logos, or characters.
