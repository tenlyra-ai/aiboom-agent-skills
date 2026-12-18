---
name: aiboom-web-hero-loop-generator
description: Produce subtle 5-second seamless ambient background video loops and uncluttered web hero still backdrops with WCAG-friendly safe text contrast zones for SaaS, AI startups, and agency websites via the aiboom.ai MCP server using muse_image_2, nano_banana_3, vivix_w12, kling45, veo31_lite, and image_upscale. Use when a web developer or designer needs a landing page hero video loop, matched LCP poster image, or dark/light mode hero backdrop.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Web Hero Loop & Landing Backdrop Generator

Create calm, high-taste 5-second ambient hero video loops (`16:9` desktop / `9:16` mobile) and matched static poster stills via `https://aiboom.ai/mcp` engineered for crisp `H1` headline legibility, zero jarring loop cuts, and low web compression bitrates.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Poster-First Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Poster Frame First (LCP Rule):** Always generate and verify the static hero frame (`muse_image_2` · `$0.014` ref) FIRST. That exact approved still serves dual duty: it checks text contrast zones before spending on video, AND ships as the instant-loading `<video poster="...">` LCP fallback image.
- **100% Auto-Refund Safety:** Failed upstream renders refund 100% automatically on `aiboom.ai`.

## 2. Web Hero Deliverable & Contrast Matrix

| Hero Pattern | Safe Text Zone | Motion Budget | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Abstract Refractive Glass / Light Drift** | Calm dark `#0A0D14` or airy `#F5F7FA` center/left 55% | Ultra-slow caustic shimmer & soft gradient drift (`5s`) | `muse_image_2` poster -> `vivix_w12` (`5s` · `$0.068` ref) |
| **True Seamless Start=End Loop** | Uniform low-contrast headline zone | Pass identical `hero_url` as BOTH `KF-START` and `KF-END` (`5s`) | `muse_image_2` -> `kling45` (`480p` draft -> `1080p`) |
| **Architectural / Studio Mood Backdrop** | Soft foreground bokeh; action tucked in far right third | Locked tripod; gentle sunlight bar or dust motes (`5s–8s`) | `vivix_w12` (`5s`) or `veo31_lite` (`8s`, mute on web) |
| **Dark + Light Theme Still Pair** | Matching composition across dark & light UI themes | Static `2K/4K` hero art for crisp zero-video landing pages | `muse_image_2` (`imageUrls` pair) -> `image_upscale` 4K |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Matched Poster & Theme Stills (`muse_image_2` · `$0.014` ref / `nano_banana_3`):** Locks exact brand hex mood, minimalist negative space, and paired dark/light variants via `imageUrls`.
- **Fast 5s Ambient Loops (`vivix_w12` · `720p` · `5s` · `$0.068` ref):** Lowest-cost workhorse for subtle drifting light, gentle ocean haze, or silky abstract waves.
- **Zero-Seam Bookend Loop (`kling45` · `maxRefs: 2`):** Feed `[hero_url, hero_url]` as start AND end keyframes so frame `0.0s` and frame `5.0s` match identically for seamless HTML `<video autoplay muted loop playsinline>` playback (test `480p` `$0.33` ref before `1080p`).
- **Retina Hero Poster (`image_upscale`):** Optional 4K crispness for ultrawide desktop displays and static hero sections.

## 4. Exact `aiboom` MCP Workflow

1. Confirm brand hex palette (dark mode or light mode), headline layout (`centered H1` vs `left-aligned split hero`), visual motif, and desktop (`16:9`) / mobile (`9:16`) targets.
2. Call `catalog` (`$0`) to verify live image and video model IDs, resolutions, and `maxRefs`.
3. Call `quote` (`$0`) for 2 static hero poster candidates (`muse_image_2`) first, display the quote, and obtain explicit confirmation.
4. Run `start` -> `status` and check headline contrast safety (`>= 4.5:1` room behind white or dark typography) with the user.
5. Once the poster is locked, quote the `5s` video loop (`vivix_w12` or `kling45` start=end bookend), confirm, run `start` -> `status`, and deliver both the MP4 URL and matched poster image URL.

## 5. UX, Accessibility & Web Compression Guardrails

- **Locked Tripod Rule:** Always specify `completely locked static camera, zero pans, zero zooms, slow subtle organic motion only` — moving cameras fight scrolling users and expose harsh loop jumps.
- **WCAG Contrast Calm Zone:** Reserve at least 50% of the frame (left half for split heroes, center band for centered heroes) as smooth, low-detail luminance so `H1`, subcopy, and primary CTAs stay effortlessly legible without heavy dark overlays.
- **Bitrate-Friendly Visuals:** Avoid rapid strobing, dense blowing leaves, glitter, or film-grain storms that ruin H.264/VP9 compression; remind developers to transcode muted loops to WebM/MP4 (`< 3 MB`) and honor `prefers-reduced-motion` using the paired static poster frame.
- **Zero Embedded Fake UI/Text:** Never ask the image or video model to draw website copy, buttons, or dashboards inside the background loop — render clean atmospheric canvas only.
