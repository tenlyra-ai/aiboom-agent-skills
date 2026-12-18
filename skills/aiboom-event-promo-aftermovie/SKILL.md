---
name: aiboom-event-promo-aftermovie
description: Build conference, summit, concert, and meetup promo kits via the aiboom.ai MCP server—combining stage-lit energy teaser reels, legible speaker announcement cards, venue hero sweeps, and a custom Suno V6 anthem bed using live models (muse_image_2, nano_banana_3, vivix_w12, kling45, veo31_lite, muse_video_2, image_upscale, and suno-v6) with pre-render credit quotes. Use when a user wants event teasers, lineup graphics, or aftermovie cutaways.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Event Promo, Speaker Cards & Aftermovie Kit

Launch high-energy conference, concert, hackathon, and meetup marketing assets in one unified campaign via `https://aiboom.ai/mcp` — locking venue lighting, crisp speaker cards, dynamic stage teaser cuts, and an original `suno-v6` event anthem under one transparent credit quote.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Typography Accuracy Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during campaign architecture, lighting palette lock, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Date & Name Sign-Off:** Always verify event title, dates, city, and speaker spelling on stills BEFORE upscaling or rendering animated announcements.
- **100% Auto-Refund:** Failed upstream renders automatically refund credits on `aiboom.ai`.

## 2. Event Marketing & Aftermovie Deliverable Matrix

| Campaign Asset | Format / Duration | Event Function | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Stage & Palette Anchor** | `16:9` / `9:16` still | Lock venue lighting wash, haze & brand accent colors | `muse_image_2` (brand logo/venue refs) |
| **Speaker / Lineup Cards** | `1:1` / `4:5` / `9:16` | Crisp speaker portrait composite + name/date typography | `nano_banana_3` + `muse_image_2` (real headshots) |
| **LED Wall / Print Master** | `4K PNG` | Sharp large-format poster or venue display graphic | `image_upscale` on verified key art |
| **Fast Stage Energy Cuts** | 3× `5s` (`720p`) | Volumetric light sweeps, backstage prep, lanyard macro | `vivix_w12` (rapid high-tempo teaser b-roll) |
| **Auditorium / Crowd Sweep** | `8s`–`10s` | Wide crane sweep over stage beams + room applause | `kling45` (10s cinema sweep) or `veo31_lite` (8s + audio) |
| **Host / Keynote Invite** | `4s–8s` | Multi-ref host or stage walk-on with realistic reverb | `muse_video_2` (up to 10 photo refs + spatial audio) |
| **Event Anthem & Stinger** | Stereo track | High-energy build + drop for teaser & aftermovie edit | `suno-v6` (2 stereo anthem mixes per run) |

## 3. Exact `aiboom` MCP Workflow

1. Gather event metadata (title, date, venue city, 2 brand lighting colors) and any real HTTPS speaker headshots, logo marks, or venue reference photos.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios, durations, and `maxRefs`.
3. Call `quote` (`$0`) for the stage anchor still, speaker card(s), 3–4 teaser video cuts, optional `image_upscale`, and `suno-v6` anthem bed.
4. Present the **Event Campaign Production & Credit Table** and wait for explicit approval.
5. Render and inspect the stage anchor and speaker card(s) first (`start` -> `status`), then pass the stage anchor URL in `imageUrls` across all teaser video clips while generating the `suno-v6` anthem in parallel.

## 4. Stage Lighting & Crowd Energy Prompting Rules

- **Real Concert / Conference Lighting:** Specify physical fixtures (`overhead truss beam lights cutting through light atmospheric haze, deep cobalt backlight, crisp warm 3200K tungsten key on podium, subtle anamorphic lens flare`) rather than generic `epic glowing neon`.
- **Edit-Ready Energy Cuts:** Mix tight kinetic details (`hand gripping dynamic microphone`, `wristband scan at sunlit entrance`) with wide architectural sweeps so editors can cut cleanly on the `suno-v6` downbeat.
- **Speaker Card Hierarchy:** Reserve a clean dark or gradient `35%` text band for Speaker Name, Role, and Event Date; keep text under 8 words per card so mobile feed thumbnails remain sharp.
- **Anthem Cueing:** Prompt `suno-v6` with exact tempo and vibe (e.g., `modern tech keynote anthem, driving warm analog synth pulse, crisp percussive clap build at 12s, uplifting triumphant drop, clean instrumental`).

## 5. Honesty, Likeness & Safety Guardrails

- Never fabricate celebrity speakers, unauthorized sponsor logos, or fake attendance proof for real ticketed events; clearly mark pre-event teaser visuals as conceptual when venue footage is illustrative.
- Only composite real speaker headshots provided and authorized by the user via public `https://` URLs.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never share tokens in shared agency scripts.
