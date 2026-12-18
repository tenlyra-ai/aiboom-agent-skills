---
name: aiboom-suno-soundtrack-producer
description: Produce structured original stereo soundtracks, seamless game loop beds, boss battle themes, cinema tension cues, and commercial music beds with Suno V6 via the aiboom.ai MCP server (suno-v6, 2 full stereo tracks per run) plus optional matching cover art via muse_image_2. Use when a user needs BPM-locked game OST, voiceover-friendly video scores, or structured AI music production.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Suno V6 Soundtrack & Game OST Producer

Produce clean, mix-ready original stereo music beds, game loop themes, trailer scores, and commercial cues via `https://aiboom.ai/mcp` using `suno-v6` — with disciplined BPM, instrumentation hierarchy, voiceover headroom, and predictable intro/outro phrasing.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Audio-Brief Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Built-In A/B Auditioning:** Each `suno-v6` generation (`$0.081` club ref — verify via `catalog`/`quote`) returns **2 full stereo tracks**, so always refine the musical specification BEFORE running additional variations.
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.

## 2. Soundtrack & Cue Production Matrix

| Cue Role | Tempo & Meter | Arrangement & Mix Density | Structure & Edit Readiness |
|---|---|---|---|
| **Game Exploration / Menu Loop** | `78–104 BPM` · `4/4` or `3/4` | Sparse acoustic/synth motif, warm pad glue, steady groove without sudden cymbal crashes | Strictly instrumental; even energy plateau for clean DAW crossfade looping |
| **Boss Battle / Action OST** | `136–164 BPM` · `4/4` or `7/8` | Driving percussion/taiko, brass ostinato, distorted bass pulse, heroic lead melody | Intro riser -> main combat motif -> brief tension breakdown -> full climax |
| **Cinema & Voiceover Tension Bed** | `66–88 BPM` · `4/4` | Deep cello/sub-bass pulse, dark textural drones; carved `1kHz–4kHz` midrange for clear VO | Uncluttered 4-bar entry, slow harmonic swell, clean resonant final ring-out |
| **Commercial / Tech Product Bed** | `112–126 BPM` · `4/4` | Crisp muted guitar/plucks, tight electronic kick, subtle snap percussion, bright modern mix | Instant hook by bar 2, upbeat steady groove, resolved final downbeat button |
| **Ambient / Lo-Fi Focus Bed** | `72–86 BPM` · `4/4` | Warm Rhodes chords, soft brushed snare, gentle tape warmth, rolled-off highs | Strictly instrumental, flat dynamic ceiling with zero jarring transitions |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Stereo Music Generation (`suno-v6` · `$0.081` ref):** Primary engine returning 2 stereo mixes per run. Check live `catalog` parameters for instrumental flags, duration capabilities, or style fields before quoting.
- **Optional Release / OST Cover Art (`muse_image_2` · `$0.014` ref -> `image_upscale` 4K):** Generate matching `1:1` streaming/album artwork only when the user asks for visual packaging alongside the soundtrack.

## 4. Exact `aiboom` MCP Workflow

1. Clarify the cue's target medium (game loop, trailer, YouTube/ad voiceover bed, standalone song), exact mood arc, tempo range, vocal vs strictly instrumental requirement, and target mix space.
2. Call `catalog` (`$0`) to verify the live `suno-v6` model ID and exact supported arguments.
3. Draft the structured 6-axis Music Production Brief and call `quote` (`$0`) for 1 run (2 stereo A/B tracks).
4. Show the exact credit quote and structured brief, then wait for explicit user approval.
5. Run `start` -> `status`, deliver both stereo MP3/WAV URLs, and guide the user on A/B selection (tempo fit, midrange room for dialogue, clean intro/outro edit points).

## 5. Six-Axis Prompt Grammar & Rights Hygiene

- **Structured Prompt Formula:** Always compose `suno-v6` prompts using 6 explicit layers instead of vague adjectives:
  1. **Genre & Sonic Era:** e.g., `Nordic dark-fantasy chamber orchestra with subtle analog modular synth`.
  2. **BPM, Meter & Key Feel:** e.g., `92 BPM, 4/4, D minor modal tension`.
  3. **Lead vs Support Instruments:** Name 3–5 concrete instruments (`solo bowed cello lead, muted felt piano arpeggio, low frame drum pulse, airy string harmonics`).
  4. **Mix Density & VO Headroom:** e.g., `clean modern studio mix, wide stereo pads, uncluttered midrange leaving space for spoken narration`.
  5. **Vocals Rule:** State `strictly instrumental, zero vocals, zero choir lyrics` whenever dialogue, narration, or gameplay SFX sits on top (or specify exact lyric themes only when vocals are requested).
  6. **Intro / Outro Timing:** Request `clean 2-bar atmospheric intro, steady rhythmic core, resolved final chord fade with clean silence tail` so editors can cut cleanly.
- **Zero Artist / Franchise Cloning:** Never name living artists, bands, composers, or copyrighted film/game OSTs in prompts — describe pure musical devices, harmonies, instruments, and production aesthetics instead.
