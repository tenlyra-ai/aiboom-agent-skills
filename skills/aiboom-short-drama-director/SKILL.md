---
name: aiboom-short-drama-director
description: Direct a complete 30-60 second vertical 9:16 micro-drama episode or short film inside Claude Code, Cursor, Codex CLI, ChatGPT, or Antigravity via the aiboom.ai MCP server with locked cast turnarounds, 5-act narrative pacing, 3-second cold-open hooks, and strict pre-render budget tables. Use when a user wants vertical short dramas, TikTok/Reels story episodes, or multi-shot AI short films.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Vertical Short Drama Showrunner (`9:16`)

Turn a premise, novel excerpt, or two-sentence pitch into a render-ready 30–60s vertical `9:16` micro-drama episode executed end-to-end through `https://aiboom.ai/mcp` — keeping cast faces, wardrobe, and screen direction locked from cold open to cliffhanger.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Budget-Approval Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during story outline, shot breakdown, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- Group episode quotes into a clear Stage A (Cast & Keyframes) / Stage B (Draft Video) / Stage C (Hero Dialogue & Score) budget table before calling `start`.

## 2. Five-Act Micro-Drama Spine (45s Target)

| Act | Window | Narrative Function | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Act 1 · Cold-Open Hook** | `00:00–00:05` (5s) | Visual contradiction + sharpest spoken line | `vivix_w12` (720p · 5s) | `$0.068` |
| **Act 2 · Escalation** | `00:05–00:13` (8s) | Status shift, prop reveal, or dramatic entrance | `veo31_lite` (720p · 8s + audio) | `$0.203` |
| **Act 3 · Confrontation** | `00:13–00:26` (5s+8s) | Two-shot tension + hero acting/dialogue close-up | `kling45` 480p -> `muse_video_2` 8s | `$0.33`–`$0.864` |
| **Act 4 · Reversal** | `00:26–00:41` (3×5s) | Fast cutbacks, physical reveal, power flip | `vivix_w12` (720p · 5s × 3) | `$0.204` |
| **Act 5 · Cliffhanger** | `00:41–00:45` (4s) | Unresolved mid-revelation hold for Part 2 hook | `muse_video_2` (720p · 4s + audio) | `$0.432` |

Target complete 45s episode spend (cast turnaround + location keyframes + 8 video shots + `suno-v6` score): **`$2.00` to `$3.50`** on `aiboom.ai` Wholesale Club.

## 3. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to verify live `9:16` model IDs, durations, and `maxRefs`.
2. **Stage A (Cast & Location Anchors):** Quote and render 1 turnaround sheet per lead (`nano_banana_3`) and scene keyframes (`muse_image_2`) so every character and prop stays visually locked.
3. **Stage B (Fast Visual Beats):** Quote and render Act 1, Act 2, and Act 4 beats via `vivix_w12` / `veo31_lite` referencing the cast and scene image URLs.
4. **Stage C (Hero Acting + Original Score):** Quote and render Act 3 & Act 5 hero dialogue (`muse_video_2` / `kling45`) plus `suno-v6` tension score stem, polling `status` for all signed URLs.

## 4. Five-Clause Vertical Prompt Structure

Keep every shot prompt under 900 characters:
1. **Frame & Safe Zone:** `Vertical 9:16, subject eyes in upper-middle third (keep bottom 22% clear for subtitles, right 15% clear for social UI).`
2. **Anchored Subject:** Repeat the exact 3 visual invariants from the cast sheet (hair, signature garment, hero prop) verbatim.
3. **Single Physical Action:** One observable gesture per 4–8s slot — never abstract labels like "betrayed."
4. **One Camera Move:** Strictly one trajectory (`slow dolly-in`, `static tripod`, `lateral tracking`) — never stack camera moves.
5. **Motivated Light & Audio:** Name real light source + exact spoken line (`<= 9` words for 4–5s, `<= 18` words for 8s) + room tone.

## 5. Anti-Drift Continuity Checklist

- **180-Degree Axis Locked:** Speaker A consistently faces screen-right; Speaker B faces screen-left across reverse cuts.
- **Reference Budget:** Keep `imageUrls.length <= maxRefs` from `catalog`.
- **Original IP Only:** Strictly original characters or public-domain stories; automatic 100% credit refunds on upstream render failures.
