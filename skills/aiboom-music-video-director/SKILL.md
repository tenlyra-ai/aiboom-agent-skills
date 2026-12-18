---
name: aiboom-music-video-director
description: Direct beat-synced AI music videos with cohesive visual treatments, performance vignettes, and color-coded verse/chorus lighting shifts paired with Suno V6 stereo stems via the aiboom.ai MCP server (suno-v6, nano_banana_3, muse_image_2, vivix_w12, veo31_lite, kling45, muse_video_2). Use when turning a song concept or lyrics into a music video.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Beat-Synced Music Video Director

Turn a song concept, lyric sheet, or existing BPM grid into a cohesive music video (`16:9` YouTube master or `9:16` vertical visualizer/teaser) via `https://aiboom.ai/mcp` — uniting `suno-v6` stereo stems with color-coded verse/chorus visual worlds and locked artist styling.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during visual treatment, color-script mapping, and BPM cut planning).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Track-First Lock:** Always lock the `suno-v6` master track (or user's exact BPM/section timestamps) + artist turnaround + 3 color-script stills BEFORE quoting video scenes; `aiboom.ai` issues **100% automatic credit refunds** on upstream failures.

## 2. Color-Coded Song Structure & Live Model Routing

Assign each musical section a distinct lighting palette so every chorus drop hits visually even on mute (verify live model IDs, durations, and `maxRefs` via `catalog`):

| Song Section | Bar Grid / Slot | Color & Lighting World | Visual Role | Recommended `aiboom` Route |
|---|---|---|---|---|
| **Intro / Motif** | Bars 1–4 (`8s`) | Desaturated twilight slate + single cool rim | Abstract environmental motif & silhouette reveal | `veo31_lite` (`8s` · `$0.203`) |
| **Verse / Narrative** | Bars 5–12 (`2×5s`) | Grounded warm tungsten (`2900K`) + soft shadows | Intimate story vignette & grounded artist walk | `muse_image_2` -> `vivix_w12` (`$0.068 × 2`) |
| **Pre-Chorus / Build** | Bars 13–16 (`5s`) | Rising amber/magenta cross-key, tightening DoF | Continuous push-in or light-sweep acceleration | `kling45` (`480p` draft `$0.330`) or `vivix_w12` |
| **Chorus / Hero Drop** | Bars 17–24 (`8s + 5s`) | High-contrast complementary palette + bold backlight | Iconic performance centerpiece & kinetic energy | `muse_video_2` (`8s` `$0.864`) + `kling45` (`5s`) |
| **Bridge / Visual Flip** | Bars 25–28 (`4s–5s`) | Stark monochrome or single-hue void contrast | Slow-motion surreal reversal before final drop | `muse_video_2` (`4s` `$0.432`) or `vivix_w12` |

- **Audio & Casting Foundation:** `suno-v6` (`$0.081` for 2 stereo takes) + `nano_banana_3` (`$0.085` artist turnaround) + `3× muse_image_2` (`$0.042` Verse/Chorus/Bridge color-key plates, optionally boosted with `image_upscale`).

## 3. Exact `aiboom` MCP Workflow (BPM-Synced Pipeline)

1. Call `catalog` (`$0`) to verify live `16:9` / `9:16` specs, resolutions, and `maxRefs`.
2. **Stage A (Stereo Track + Artist & Color Script):** Quote `suno-v6` (specifying exact BPM, genre, instrumentation, vocal style) + artist turnaround (`nano_banana_3`) + 3 section color-key stills (`muse_image_2`). Wait for approval -> render -> compute bar lengths (`4/4 bar = 240 / BPM` seconds) to size edit trims cleanly.
3. **Stage B (Verse, Intro & B-Roll Vignettes):** Quote `veo31_lite` (8s atmospheric intro) and `vivix_w12` (5s verse/transition shots) passing the artist sheet + matching section color-key still -> approve -> render.
4. **Stage C (Chorus Performance Centerpiece):** Quote `muse_video_2` (multi-ref artist + stage lock) and `kling45` (`480p` draft first, promote winners) -> approve -> render & poll `status`.

## 4. Music Video Visual Treatment Prompt Grammar

1. **Section Color-Code Header:** Explicitly declare the section's lighting signature (`Chorus palette: electric cobalt backlight cutting haze against warm sodium floor bounce, wet rooftop stage, 35mm anamorphic`).
2. **Artist Three-Invariant Lock:** Repeat hair, signature outfit, and hero accessory verbatim from the `nano_banana_3` turnaround across every Verse, Chorus, and Bridge shot.
3. **Tempo-Matched Single Camera Axis:** Match camera velocity to BPM (`hypnotic 88 BPM slow lateral float` in verse; `assertive 128 BPM steady dolly-in` in chorus) — still strictly ONE camera axis per clip.
4. **Zero Harmonic Clash Audio Rule:** End video prompts with `ambient location air only, zero competing background music` so the `suno-v6` stereo track drives the entire rhythm cleanly; favor expressive performance framing (wide, 3/4 profile, rhythmic silhouettes, slow-mo movement) over brittle close-up rapid syllable lip-sync.

## 5. Anti-Drift & Music Rights Checklist

- **Bar-Aligned Trim Handles:** Generate `4s`, `5s`, and `8s` clips with `0.5s` clean lead-in/out motion so NLE cuts snap cleanly onto downbeats and snare hits.
- **Unmistakable Drop Contrast:** Verify Verse vs Chorus color-key stills side-by-side at `$0.014` each before animating so the drop reads visually instantly.
- **Original Artists & Compositions Only:** Create strictly original fictional personas and original `suno-v6` songs — never clone real living musicians' faces, trademarked voices, or copyrighted lyrics; respect `imageUrls.length <= maxRefs`.
