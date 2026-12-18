---
name: aiboom-movie-trailer-cutter
description: Cut a complete 60-second theatrical movie trailer via the aiboom.ai MCP server using 4-act trailer architecture (cold tease, world establish, bass-drop escalation montage, title card & post-title sting), timed shot routing (vivix_w12, veo31_lite, kling45, muse_video_2, muse_image_2), and original Suno V6 trailer scores. Use for film pitches and teasers.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom 60-Second Theatrical Movie Trailer Cutter

Assemble a punchy 60-second theatrical trailer (`16:9` anamorphic widescreen or `9:16` teaser) via `https://aiboom.ai/mcp` — locking cold-tease tension, sweeping world scope, bass-drop montage acceleration, chiseled title card, and a post-title audio sting scored with `suno-v6`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while building the 60s act breakdown, cut rhythms, and title-card script).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Score-First Discipline:** Quote and approve the `suno-v6` trailer score (`$0.081`) plus core look/title stills (`muse_image_2` `$0.014`, `nano_banana_3` `$0.085`) BEFORE rendering hero montage takes; `aiboom.ai` issues **100% automatic credit refunds** on upstream failures.

## 2. Exact 60-Second Four-Act Trailer Architecture

Every slot sums strictly to **`60s`** (`10s + 16s + 25s + 9s`) using live catalog durations (always verify live IDs, durations, and `maxRefs` via `catalog`):

| Trailer Act | Window (`60s`) | Editorial Function | Recommended `aiboom` Route | Club Reference |
|---|---|---|---|---|
| **Act 1 · Cold Tease** | `00:00–00:10` (`10s`) | Iconic sensory insert + chilling hook line from darkness | `1×5s vivix_w12` + `1×5s muse_video_2` | `$0.068` + `$0.540` |
| **Act 2 · World & Stakes** | `00:10–00:26` (`16s`) | Colossal world reveal + protagonist's normal order broken | `2×8s veo31_lite` (wide spatial tracking) | `$0.406` |
| **Act 3 · Bass-Drop Montage** | `00:26–00:51` (`25s`) | Accelerating 1.5s–0.7s NLE cuts sliced from kinetic plates | `3×5s vivix_w12` + `2×5s kling45` (`480p` draft) | `$0.204` + `$0.660` |
| **Act 4 · Title Card & Sting** | `00:51–01:00` (`9s`) | `1.0s` dead silence -> metallic title smash -> 4s button sting | `1×5s vivix_w12` (title) + `1×4s muse_video_2` | `$0.068` + `$0.432` |
| **Original Trailer Score** | `00:00–01:00` | Sparse piano -> taiko pulse -> brass riser -> drop -> hit | `suno-v6` (2 stereo tracks) | `$0.081` |

- **Reference 60s Package Spend:** Score + 1 lead turnaround (`nano_banana_3`) + 4 look/title plates (`muse_image_2`) + 10 video clips = **`~$2.60`–`$3.10`** Club total (before optional `kling45` `1080p` hero promotion or `image_upscale` 4K title plate).

## 3. Exact `aiboom` MCP Workflow (Music-First Timing Lock)

1. Call `catalog` (`$0`) to verify `16:9` widescreen models, `480p`/`720p`/`1080p` tiers, durations, and `maxRefs`.
2. **Stage A (Score + Visual & Title Anchors):** Quote `suno-v6` (`$0.081`) + lead turnaround (`nano_banana_3`) + world keyframes & centered title-card lockup (`muse_image_2`) -> wait for approval -> render -> note exact timestamps of the Act 3 bass drop and Act 4 silence gap.
3. **Stage B (World & Kinetic Montage Plates):** Quote `veo31_lite` (Act 2 wides) + `vivix_w12` & `kling45` `480p` drafts (Act 3 rapid action) anchored to Stage A URLs -> approve -> render (`start` -> `status`).
4. **Stage C (Hero Dialogue Hook + Post-Title Sting):** Quote `muse_video_2` (`5s` Act 1 cold tease + `4s` Act 4 button sting) -> approve -> render & poll `status`.

## 4. Theatrical Trailer Prompt Grammar

1. **Anamorphic Cinema Header:** `16:9 widescreen theatrical trailer frame, 35mm anamorphic lens, subtle optical flare, deep shadow contrast, 24fps film motion cadence.`
2. **Velocity Escalation Rule:** Keep Acts 1–2 stately (`slow push-in`, `sweeping aerial reveal`); shift Act 3 strictly to kinetic single-axis trajectories (`low-angle lateral sprint track`, `forward whip-push toward spark impact`) so cuts visibly accelerate.
3. **Title Card Typography Lock:** Render exact title text on `muse_image_2` first (`high-contrast weathered steel lettering "IRON HORIZON" centered against drifting ember haze, zero extra watermarks`), then animate light sweep and ash drift via `vivix_w12`.
4. **Clean Foley Stems:** Prompt video clips with `crisp dry dialogue and hard physical impacts only, zero background music` so clips cut razor-clean over the `suno-v6` riser and silence drop.

## 5. Anti-Drift, Spoiler & Safety Checklist

- **Zero Spoiler Rule:** Reveal the inciting crisis and emotional stakes, NEVER the Act 3 plot resolution.
- **Silence-Before-Title Drop:** Reserve a `1.0s` musical vacuum right before the title card slams in, followed by a crisp `4s` button sting (`<= 7` spoken words) to leave viewers replaying.
- **Draft Action Before `1080p`:** Test Act 3 stunts in `kling45` `480p` (`$0.330`) before quoting any `1080p` promotion.
- **Original IP & Branding Only:** Strictly original stories, original `suno-v6` music, and zero counterfeit studio logos or rating cards; keep `imageUrls.length <= maxRefs`.
