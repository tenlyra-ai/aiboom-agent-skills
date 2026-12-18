---
name: aiboom-storyboard-budget-planner
description: Convert any script, logline, or creative brief into a frame-accurate storyboard JSON with exact shot durations summing to target runtime (15s, 30s, 45s, or 60s), matched live aiboom.ai MCP model routing (vivix_w12, veo31_lite, kling45, muse_video_2, muse_image_2, nano_banana_3, suno-v6), and itemized USD pre-render quotes. Use for production planning.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Storyboard & Exact Runtime Budget Planner

Turn any screenplay, pitch, or rough beat list into a frame-accurate `storyboard.json` where every shot matches real `https://aiboom.ai/mcp` duration constraints, total seconds equal exact target runtime (`15s`, `30s`, `45s`, or `60s`), and total cost is quoted to the cent before rendering starts.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Budget-Approval Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during script breakdown, runtime math, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` (every unique still, video profile, and score) -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Pre-Production Budget Ceiling:** Ask for a target USD cap (default `$2.50` for a 45s short) before assigning hero models; never call `start` without explicit approval (`aiboom.ai` provides **100% auto-refunds** on failed renders).

## 2. Live Runtime Arithmetic & Model Routing Matrix

Always verify live `durations`, `durationRange`, `resolutions`, and `maxRefs` via `catalog` so every planned slot is 100% API-legal:

| Model ID | Legal Durations | Resolutions | Max Refs | Native Audio | Club Reference | Best Production Role |
|---|---|---|---|---|---|---|
| `muse_image_2` | Still (2K) | `2K` | `10` | No | `$0.014` / img | Scene keyframes, readable signage, prop locks |
| `nano_banana_3` | Still (2K) | `2K` | `4` | No | `$0.085` / img | Photoreal character turnarounds & hero portraits |
| `vivix_w12` | `5–15s` (`5, 10, 15`) | `720p, 1080p, 2k` | `5` | Yes | `$0.068` (720p · 5s) | Fast hooks, cutaways, kinetic connective beats |
| `veo31_lite` | `8s` strictly | `720p` | `4` | Yes | `$0.203` (720p · 8s) | Wide atmospheric tracking + natural spatial SFX |
| `kling45` | `3–45s` (`5, 10, 15, 30, 45`) | `480p, 1080p` | `2` | Yes | `$0.330` (480p · 5s) | High-motion blocking draft & bookend action |
| `muse_video_2` | `4–30s` (range `4–30`) | `720p` | `10` | Yes | `$0.432` (4s) / `$0.864` (8s) | Centerpiece acting, dialogue, 10-ref continuity |
| `suno-v6` | Full stereo score | Audio (2 tracks) | N/A | Yes | `$0.081` / run | Cohesive original film score + alternate stem |

- **Verified 45-Second Short Equation (`8` shots = `45s` exact):** `4×5s vivix_w12` (`$0.272`) + `1×5s kling45 480p` (`$0.330`) + `1×8s veo31_lite` (`$0.203`) + `1×8s muse_video_2` (`$0.864`) + `1×4s muse_video_2` (`$0.432`) + `1× nano_banana_3` (`$0.085`) + `4× muse_image_2` (`$0.056`) + `1× suno-v6` (`$0.081`) = **`$2.32` Club total**.

## 3. Exact `aiboom` MCP Dependency Sequence

1. Call `catalog` (`$0`) to validate every model ID, duration, resolution, aspect ratio, and `maxRefs`.
2. Call `quote` (`$0`) for each distinct asset profile (passing exact `aspect`, `seconds`, `resolution`, and `refCount`).
3. Output BOTH a human-readable Markdown budget table AND the deterministic `storyboard.json` block, then **STOP** for explicit approval.
4. Execute strictly in dependency order once approved:
   - **Phase 1 (Stills):** Render turnarounds + scene keyframes (`start` -> `status`), plus optional `image_upscale` if zooming into detail.
   - **Phase 2 (Video):** Pass Phase 1 signed URLs in `imageUrls` (re-quoting any `quoteToken` older than 8 minutes, as tokens expire in 10 minutes).
   - **Phase 3 (Audio):** Render original stereo underscore via `suno-v6` (`start` -> `status`).

## 4. Machine-Readable `storyboard.json` & Shot Prompt Grammar

Every breakdown must emit valid JSON containing `project`, `aspect`, `targetDurationSeconds`, `totalDurationSeconds`, `stills[]` (`id, role, modelId, aspect, unitCostUsd, prompt`), `shots[]` (`id, timecode, durationSeconds, beat, modelId, resolution, aspect, refIds, cameraMove, audioCue, unitCostUsd, prompt`), `audio[]`, and `budgetSummary` (`stillsUsd, videoUsd, audioUsd, totalUsd`).

Write every `shots[].prompt` with four continuity locks:
1. **Timecode Continuity:** Every shot starts at the exact second the prior shot ends (`00:00–00:05`, `00:05–00:13`, ..., `00:41–00:45`).
2. **Cut-On-Action Bridge:** Shot `N` ends on a clear gaze or directional motion; Shot `N+1` opens on the matching reaction or arrival.
3. **Explicit `refIds` Wiring:** Every video shot declares the exact Phase 1 `stills[].id` entries feeding `imageUrls`.
4. **Audio Layer Isolation:** Tag each shot as `foreground dialogue`, `foley only`, or `clean silent visual` (`zero background music`) so `suno-v6` never clashes.

## 5. Anti-Drift, 80/20 Spend & Safety Checklist

- **Exact Runtime Sum:** Verify `sum(shots[].durationSeconds) === targetDurationSeconds` and zero dead-weight filler shots.
- **80/20 Spend Allocation:** Reserve `muse_video_2` for the 2–3 emotional hero/dialogue beats; route wide establishing and connective tissue to `vivix_w12` and `veo31_lite`.
- **Fresh Token & `maxRefs` Guard:** Confirm `refIds.length <= maxRefs` (`veo31_lite` strictly `8s`, `kling45` max `2` refs) and refresh expired `quoteToken` values before calling `start`.
- **Original Production Hygiene:** Keep scripts original or public-domain; verify itemized `stillsUsd + videoUsd + audioUsd = totalUsd` before spending a cent.
