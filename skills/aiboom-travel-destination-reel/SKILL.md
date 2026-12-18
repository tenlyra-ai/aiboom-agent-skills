---
name: aiboom-travel-destination-reel
description: Direct golden-hour street-level and aerial travel destination reels via the aiboom.ai MCP server with natural 35mm film texture, unified sunlight color cohesion, ambient location acoustics, and live models (muse_image_2, nano_banana_3, vivix_w12, veo31_lite, kling45, muse_video_2, image_upscale, and suno-v6) backed by pre-render credit quotes. Use when a user wants travel reels, hospitality showcases, or destination promo packs.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Travel & Destination Reel Director

Craft evocative golden-hour travel destination reels (`9:16` Reels/TikTok/Shorts or `16:9` hospitality promos) via `https://aiboom.ai/mcp` — combining authentic street-level texture, sweeping aerial geography, natural location acoustics, and cohesive film color across every cut.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Color-Lock Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during itinerary shot-listing, film-look selection, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Single-Sun Continuity:** Lock one time of day (e.g., `late-afternoon Mediterranean golden hour`) and one film-stock reference keyframe BEFORE quoting the full reel so street, cafe, and aerial shots intercut like one real trip.
- **100% Auto-Refund:** Failed upstream renders automatically refund credits on `aiboom.ai`.

## 2. Five-Shot Destination Reel Architecture (`28s–33s`)

| Shot | Duration | Editorial Purpose | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **01 · Master Color Anchor** | Still | Lock architectural palette, sky warmth & 35mm film grain | `muse_image_2` (optional `image_upscale` for hero cover) |
| **02 · Aerial Geography Sweep** | `10s` | Slow coastal ridge, alpine valley, or old-town roof glide | `kling45` (start+end keyframe path) or `veo31_lite` (8s) |
| **03 · Street-Level Immersion** | `8s` | Cobblestone walk, tram passing, sunlit alley + real foley | `veo31_lite` (720p · 8s with native ambient audio) |
| **04 · Tactile Local Detail** | `5s` | Espresso crema, linen curtain breeze, ceramics, market fruit | `vivix_w12` (720p · 5s low-cost sensory cutaway) |
| **05 · Traveler POV / Stay** | `4s–8s` | Consistent traveler/suite terrace moment with room audio | `muse_video_2` (multi-ref anchor) or `vivix_w12` (5s) |
| **06 · Horizon Closer + Title** | `5s` | Twilight sea/mountain panorama with open sky for location tag | `vivix_w12` (5s) + optional `nano_banana_3` postcard cover |
| **Acoustic Destination Bed** | Full track | Regional acoustic guitar, warm strings, or sunlit downtempo | `suno-v6` (2 stereo versions per run) |

## 3. Exact `aiboom` MCP Workflow

1. Confirm destination, target format (`9:16` / `16:9`), lighting mood (`golden hour`, `misty dawn`, or `blue hour`), and any real hotel/property HTTPS photos the user wants anchored.
2. Call `catalog` (`$0`) to verify live model IDs, durations, aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for the master color keyframe (`muse_image_2`), the 5 reel clips, optional cover title still (`nano_banana_3`), and `suno-v6` acoustic bed.
4. Present the **Destination Reel Shot & Credit Table** and wait for explicit human approval.
5. Render the color anchor still first (`start` -> `status`), confirm warmth and authenticity with the user, then pass that anchor URL (plus any user property photo URLs) into the approved video shots and run `suno-v6` in parallel.

## 4. Natural Travel Film & Acoustic Prompting Rules

- **Real Film Optics (Zero Oversaturated HDR):** Use `35mm film texture, Kodak Portra 400 warm sunlit highlights, soft natural shadow roll-off, 28mm street lens or 50mm candid frame, subtle handheld micro-drift` — never use `hyper-saturated neon HDR postcard`.
- **Ambient Location Acoustics:** Pair `veo31_lite` / `muse_video_2` shots with grounded sound cues (`distant espresso cups clinking, light Mediterranean breeze in olive leaves, gentle harbor water lapping, soft footsteps on stone`).
- **Organic Pacing:** Vary scale deliberately across cuts (`Wide Aerial -> Medium Street -> Tight Macro Texture -> Wide Horizon`) so the edit breathes like an editorial travel film.
- **Social Safe Zones:** Reserve upper `20%` sky or clean margin for destination pins (`KYOTO · AUTUMN`) and keep bottom `25%` (`9:16`) clear of key landmarks for captions.

## 5. Authenticity & Safety Guardrails

- When showcasing a real hotel, tour, or property, anchor from the user's real HTTPS photography via `muse_image_2` so room layouts and views remain honest and never misrepresent booked amenities.
- Never fabricate nonexistent landmarks inside real cities or use trademarked airline/hotel logos without user authorization.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never request credentials in chat.
