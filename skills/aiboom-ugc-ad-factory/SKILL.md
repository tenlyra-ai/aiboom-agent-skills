---
name: aiboom-ugc-ad-factory
description: Generate high-converting 15-second vertical 9:16 UGC and TikTok/Reels/Shorts performance ad creatives via the aiboom.ai MCP server using a modular 3-hook + 1-shared-body matrix, natural handheld smartphone realism (zero glossy AI look), locked product appearance, and sub-$1.25 total test economics. Use when a user wants UGC video ads, direct-response hook variants, or performance ad creative testing.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom UGC & Performance Ad Variant Factory (`9:16`)

Build scroll-stopping `9:16` 15-second performance ads (TikTok, Instagram Reels, YouTube Shorts) engineered for modular A/B testing via `https://aiboom.ai/mcp`: **3 interchangeable 5-second Hooks (`Hook A / B / C`)** paired with **1 shared Body + CTA**, filmed in natural handheld smartphone aesthetics that blend natively into social feeds.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during hook ideation, scripting, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Modular Economics Rule:** Never render 3 full 15s ads from scratch. Render **1 shared Body + CTA** plus **3 cheap 5s opening hooks** to triple creative test velocity at half the cost.

## 2. The 15-Second Modular Ad Matrix

Align segment lengths directly to live `aiboom` video durations from `catalog`:

| Segment | Duration | Direct-Response Role | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Hook A (Problem Callout)** | `5s` | Raw handheld frustration + immediate visual interrupt | `vivix_w12` (720p · 5s · `9:16`) | `$0.068` |
| **Hook B (Proof-First Demo)** | `5s` | Immediate physical before/after payoff in first 1.5s | `vivix_w12` (720p · 5s · `9:16`) | `$0.068` |
| **Hook C (Pattern Interrupt)** | `5s` | Unexpected candid framing + sharp spoken claim | `vivix_w12` (720p · 5s · `9:16`) | `$0.068` |
| **Shared Body (Demo + Voice)** | `4s–8s` | Creator holding real product + crisp spoken benefit | `veo31_lite` (8s) or `muse_video_2` (4s/8s) | `$0.203`–`$0.864` |
| **Shared CTA / Offer End** | `5s` | Product hero close-up in hand + clean lower CTA space | `vivix_w12` (720p · 5s · `9:16`) | `$0.068` |

With 1 creator persona anchor (`nano_banana_3`) + 2 product-in-hand keyframes (`muse_image_2`), **3 complete testable ad variants** cost roughly **`$0.59` to `$1.25`** total on `aiboom.ai` Wholesale Club.

## 3. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to verify live `9:16` model IDs, durations, and `maxRefs`.
2. Call `quote` (`$0`) for the creator persona keyframe, 3 hook clips, shared body, and shared CTA.
3. Present the **3-Hook Ad Matrix + Exact Credit Total** and wait for explicit user approval.
4. Render the persona & product-in-hand keyframes first (`start` -> `status`), verify visual continuity, then animate Hooks A/B/C, Shared Body, and Shared CTA using the locked image URLs.
5. Poll `status` and deliver all signed MP4/PNG URLs organized cleanly by `Hook A`, `Hook B`, `Hook C`, `Body`, and `CTA`.

## 4. Anti-Ad Smartphone Realism Rules

Glossy "commercial" lighting destroys UGC CTR because viewers recognize ads in 0.4 seconds:

- **Avoid Glossy Buzzwords:** Do NOT use `cinematic`, `anamorphic`, `dramatic rim light`, `studio backdrop`, or `commercial photography`.
- **Use Authentic Phone Tokens:** `Vertical 9:16 handheld smartphone front-camera framing, natural overcast daylight from apartment window, slight handheld micro-drift, lived-in kitchen or desk background, real unretouched skin texture, casual cotton t-shirt.`
- **Tight Spoken Cadence:** Keep every 5-second hook script under **12 conversational words**, starting mid-thought.
- **Social Safe Zones:** Frame creator eyes between top `15%` and `55%`; keep bottom `28%` and right `16%` free of product details so TikTok/Reels UI and captions never cover the demo.

## 5. Continuity & Compliance Guardrails

- Anchor the user's real product photo URL via `muse_image_2` before animating hands.
- Reuse the exact same creator persona anchor URL across Hooks A/B/C and Body so cuts edit cleanly.
- No fabricated medical claims, unverified income guarantees, or unauthorized third-party brand logos.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
