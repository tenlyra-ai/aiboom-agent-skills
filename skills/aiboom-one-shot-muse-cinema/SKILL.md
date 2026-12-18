---
name: aiboom-one-shot-muse-cinema
description: Direct unbroken single-take 4s to 30s Steadicam cinema scenes in Meta Muse Video 2.0 via the aiboom.ai MCP server using up to 10 curated photo references (muse_image_2, nano_banana_3), time-sliced choreography, native spatial dialogue and foley, and optional Suno V6 score stems. Use when a scene demands a continuous zero-cut cinematic oner.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom One-Shot Meta Muse Video 2.0 Cinema Director

Direct continuous `4–30s` single-take Steadicam "oners" with synchronized spatial dialogue, natural foley, and up to `10` simultaneous visual reference anchors via `https://aiboom.ai/mcp` — delivering live-action fluidity without stitched 3-second cut seams.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Duration-Discipline Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during blocking, time-slicing, and reference design).
- **Mandatory MCP Order:** `catalog` -> `quote` (exact `seconds` + `refCount`) -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **4-Second Proof Before Long Takes:** Because `muse_video_2` bills linearly per second (`720p · 4s = $0.432`, `720p · 8s = $0.864`), ALWAYS lock framing on `$0.014` `muse_image_2` stills and validate face/voice lock in a `4s` or `8s` take BEFORE quoting a `15s–30s` oner (`100%` automatic refund on upstream failures).

## 2. One-Shot vs Multi-Cut Routing Matrix

Always verify live `durationRange`, resolutions, and `maxRefs` via `catalog` before quoting:

| Scene Requirement | Best `aiboom` Route | Club Reference | Why It Wins |
|---|---|---|---|
| **Unbroken Confrontation / Walk-and-Talk** | `muse_video_2` (`4s` or `8s` oner) | `$0.432` / `$0.864` | Zero cut seams, native synchronized acoustics, up to 10 simultaneous photo refs |
| **Readable Signage / Document Mid-Shot** | `muse_image_2` -> `muse_video_2` | `$0.014` + video | Locks exact crisp lettering/emblems in the opening frame before motion starts |
| **6-Location Fast Action Montage** | `vivix_w12` + `veo31_lite` multi-cut | `$0.068` / `$0.203` | Cheaper per second and crisp editorial rhythm across locations |
| **Stunt Bookend / Rapid Whip Action** | `kling45` (`480p` draft -> `1080p`) | `$0.330` / 5s | Start + end frame interpolation locks high-velocity physical trajectory |

## 3. Curated 10-Reference Packing Strategy (`imageUrls`)

`muse_video_2` supports up to `10` HTTPS image references (`maxRefs: 10`), but **`2–5` tightly curated refs** outperform 10 redundant angles:

1. **`imageUrls[0]` — Opening Frame Keyframe (`muse_image_2` · `$0.014`):** Fixes exact `t = 0.0s` lens, lighting temperature, and starting blocking.
2. **`imageUrls[1]` — Lead Turnaround (`nano_banana_3` · `$0.085`):** Locks lead face, hair, and wardrobe across camera orbits or push-ins.
3. **`imageUrls[2]` — Scene Partner Turnaround (optional):** Prevents identity swapping between two speakers mid-take.
4. **`imageUrls[3..5]` — Hero Props & Architecture (`muse_image_2` · `$0.014` each):** Dedicated readable watch face, badge, dashboard, or room detail revealed later in the take (optionally sharpened with `image_upscale`).

## 4. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to confirm live `muse_video_2` `durationRange` (`4–30s`), `720p` spec, and `maxRefs` (`10`).
2. Call `quote` (`$0`) for the opening keyframe (`muse_image_2`), any missing prop/cast sheet (`nano_banana_3`), and the `muse_video_2` oner with exact `seconds` and `refCount`.
3. Present the combined quote (`$0.014 + $0.864 = $0.878` for an 8s hero oner) + second-by-second choreography table -> wait for explicit approval.
4. Render stills first (`start` -> `status`), verify composition, then pass signed still URLs in `imageUrls` into `muse_video_2` `start` -> `status`; optionally pair with an external `suno-v6` (`$0.081`) underscore stem.

## 5. Time-Sliced One-Shot Prompt Anatomy

Write every `muse_video_2` prompt as deterministic second-by-second choreography so pacing never stalls or jumps:

- **Zero-Cut Header:** `Unbroken <N>-second single-take <rig> cinema shot, <aspect>, <lens>, zero cuts, continuous physical motion.`
- **Explicit Time Slices:** Split `4s` into 2 slices (`0.0–2.0s`, `2.0–4.0s`) and `8s` into 3 slices (`0.0–2.5s`, `2.5–5.5s`, `5.5–8.0s`).
- **Single Continuous Camera Arc:** Specify ONE smooth path (`slow forward Steadicam push-in settling to stillness` or `continuous 90-degree semicircle glide from profile to frontal close-up`).
- **Spatial Audio Direction:** Put spoken words in single quotes with vocal cue (`calm, unhurried, breath mist`), list two concrete environmental foley layers (`rain patter, wet wool rustle`), and write `zero background music` when mixing `suno-v6` cleanly in post.

## 6. Anti-Drift & Safety Checklist

- **Explicit Zero-Cut Lock:** Always include `unbroken single take, zero cuts` so the model does not inject a mid-clip jump cut.
- **Spoken Line Budget + Edit Tails:** `4s <= 8` words, `8s <= 18` words; leave a `1.0s` natural silence beat at start or end for clean editorial dissolves.
- **Cheap Pre-Vis First:** Iterate 3–4 lighting/framing ideas on `muse_image_2` (`$0.056` total) before launching `$0.432–$0.864` video takes.
- **Original IP & Consent:** Keep characters, dialogue, and visible signage strictly original or public-domain; verify `imageUrls.length <= maxRefs`.
