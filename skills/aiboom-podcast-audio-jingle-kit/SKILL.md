---
name: aiboom-podcast-audio-jingle-kit
description: Produce a complete podcast launch and episode promo kit in one quoted run via the aiboom.ai MCP server—including crisp 1:1 Apple Podcasts and Spotify cover art, 4K directory upscaling, 9:16 animated audiogram loops, and Suno V6 intro/outro jingle stems using live models (nano_banana_3, muse_image_2, image_upscale, vivix_w12, kling45, veo31_lite, muse_video_2, and suno-v6). Use when launching a podcast, refreshing cover artwork, or making audiogram reels.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Podcast Launch, Cover Art & Jingle Kit

Ship a complete, directory-ready podcast identity in one transparent run via `https://aiboom.ai/mcp` — bundling crisp `1:1` cover art (upscaled for Apple Podcasts & Spotify), `9:16` animated audiogram promo loops, and custom `suno-v6` intro/outro jingle stems with exact pre-render credit quoting.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Artwork Legibility Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while locking show title typography, sonic genre, and total bundle quote).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Thumbnail-First Proofing:** Always verify spelling and small-thumbnail legibility (`120×120px` mental check) on the `1:1` cover still BEFORE running `image_upscale` or animating vertical audiogram loops.
- **100% Auto-Refund:** Any failed upstream render automatically refunds credits on `aiboom.ai`.

## 2. Complete Podcast Launch Bundle Matrix

| Kit Deliverable | Format / Spec | Podcast Channel Role | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Master Square Cover Art** | `1:1` still | Bold show title & iconic visual mark (or host composite) | `nano_banana_3` (crisp title) or `muse_image_2` (with host ref) |
| **Directory 4K Cover Master** | `4K PNG` (`1:1`) | Apple Podcasts / Spotify high-res square artwork spec | `image_upscale` on approved `1:1` cover still |
| **`9:16` Animated Audiogram Loop** | `720p · 5s–10s` | Subtle studio mic / vinyl / warm lamp loop for Reels/Shorts | `vivix_w12` (`5s`) or `kling45` (`10s` seamless start=end loop) |
| **Studio Episode Video Teaser** | `8s` (`9:16` / `16:9`) | Moody desk/mic establishing shot or host clip with room tone | `veo31_lite` (`8s` + audio) or `muse_video_2` (host photo ref) |
| **Show Intro Jingle + Talk Bed** | Stereo (`2` tracks) | Punchy hook motif settling into clean voice-over groove | `suno-v6` (Run 1 — intro theme + alternate mix) |
| **Outro & Transition Bumper** | Stereo (`2` tracks) | Warm closing resolution + mid-roll ad/chapter separator | `suno-v6` (Run 2 optional — closing & bumper stems) |

## 3. Exact `aiboom` MCP Workflow

1. Gather show title (max 3–4 words for cover clarity), niche/tone (`tech founders`, `true history`, `mindful wellness`, `indie culture`), 2 brand colors, optional host HTTPS portrait URL, and music genre/BPM.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios (`1:1`, `9:16`, `16:9`), durations, and `maxRefs`.
3. Call `quote` (`$0`) for the complete launch bundle: `1:1` cover (`nano_banana_3` / `muse_image_2`), `image_upscale`, `9:16` audiogram loop (`vivix_w12` / `kling45`), and `suno-v6` intro/outro stem run(s).
4. Present the **Podcast Launch Kit & Total Credit Table** and STOP for explicit user confirmation.
5. Execute in two clean waves: render the `1:1` cover art and `suno-v6` audio stems first (`start` -> `status`), confirm cover typography with the user, then run `image_upscale` and derive the `9:16` animated audiogram loop anchored to the approved palette.

## 4. Cover Art, Audiogram & Jingle Prompting Rules

- **120px Thumbnail Legibility:** Use high foreground-to-background contrast, bold clean geometric or editorial lettering (`<= 4 words`), and one iconic focal motif (vintage ribbon microphone, studio coffee cup, dramatic portrait) — zero tiny subtitles or cluttered collages.
- **Audiogram Waveform Safe Zone:** On `9:16` loops (`vivix_w12` / `kling45`), reserve a calm dark or matte `35%` middle-lower band free of busy highlights so audio waveform bars and bold episode captions pop clearly.
- **Voiceover-Ready Jingle Mix:** Prompt `suno-v6` with `clean instrumental podcast intro theme, memorable 4-bar melodic hook opening into a sparse warm groove, balanced low-mid headroom for host voiceover, zero lead vocals`.
- **Seamless Loop Discipline:** For `kling45` audiogram backgrounds, pass the same studio frame as start and end reference with subtle ambient motion (`gentle dust motes in warm tungsten desk lamp, soft VU-meter needle bounce, locked tripod`).

## 5. Originality & Safety Guardrails

- Generate 100% original show artwork and music stems — never sample copyrighted songs, clone existing podcast network logos, or include unauthorized Apple/Spotify badge graphics inside the cover art.
- Only composite host portraits explicitly supplied by the user via public `https://` URLs.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never store tokens inside RSS feeds or episode templates.
