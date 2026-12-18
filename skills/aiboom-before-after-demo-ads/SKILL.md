---
name: aiboom-before-after-demo-ads
description: Direct high-converting before-and-after problem-to-payoff transformation video ads for home gadgets, cleaning tools, workspace organizers, and lifestyle products via the aiboom.ai MCP server using locked identical-camera Before and After keyframes in Meta Muse Image 2.0, Kling 4.5 bookend sweeps, Meta Muse Video 2.0 hand demos, and Veo 3.1 Lite foley. Use when a user wants before-after demo ads.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Before & After Transformation Demo Ads (`9:16` / `1:1`)

Produce high-trust direct-response before-and-after demonstration video ads for home gadgets, cleaning gear, kitchen tools, and workspace organizers via `https://aiboom.ai/mcp` — locking identical room geometry, daylight direction, and real product design so every transformation feels undeniably authentic.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Transformation-Continuity Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while designing the mess-to-payoff demo arc and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Matched Before/After Keyframe Rule:** Viewers instantly distrust before-and-after ads when the countertop, lighting, or camera angle shifts. Always generate BOTH a matched **`KF-BEFORE`** and **`KF-AFTER`** still from the exact same perspective (`muse_image_2`, anchoring the user's real product photo) and verify continuity BEFORE quoting video animation.

## 2. Eighteen-Second Direct-Response Demo Architecture

| Beat | Window | Direct-Response Function | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Matched Pair · `KF-BEFORE` & `KF-AFTER`** | `2K` × 2 | Identical tripod camera, surface & light — ONLY clutter/stain resolves | `muse_image_2` (2 stills) | `$0.028` (`$0.014` × 2) |
| **01 · Visceral Problem Hook** | `00:00–00:05` (5s) | Relatable everyday mess, tangled desk, or stubborn spill in natural light | `vivix_w12` (720p · 5s) | `$0.068` |
| **02 · Physical Product Mechanism** | `00:05–00:13` (5s–8s) | Real hands operating the locked product across the mess (`[BEFORE, AFTER]` refs) | `kling45` (`480p` -> `1080p`) or `muse_video_2` | `$0.33` / `$0.432`–`$0.864` |
| **03 · Tactile Payoff & Offer Hold** | `00:13–00:18` (5s–8s) | Crisp spotless reveal + satisfying click/wipe foley + clean CTA lower margin | `veo31_lite` (8s + audio) or `vivix_w12` (5s) | `$0.203` / `$0.068` |
| **Hook Variant B (Optional A/B)** | `5s` | Alternate split-screen or proof-first opener paired with Beats 02–03 | `vivix_w12` (720p · 5s) | `$0.068` |

A complete 18s transformation ad (2 matched `muse_image_2` keyframes + 3 video beats + 1 alternate `vivix_w12` A/B hook) typically runs **`$0.57` to `$1.23`** total on `aiboom.ai` Wholesale Club.

## 3. Exact `aiboom` MCP Workflow

1. Request 1–3 clear public HTTPS photos of the real product (`front`, `in-hand or operating head`) plus the concrete everyday mess/problem it genuinely solves (`tangled desk cables`, `spilled coffee on quartz counter`, `cluttered spice drawer`).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `kling45`, `muse_video_2`, `veo31_lite`, `vivix_w12`, `image_upscale`) and `maxRefs`.
3. Call `quote` (`$0`) for `KF-BEFORE` and `KF-AFTER` first, along with the 3-beat transformation video estimate.
4. Present the **Transformation Storyboard + Exact Credit Total** and wait for explicit user approval.
5. Render and inspect `KF-BEFORE` and `KF-AFTER` (`start` -> `status`) to confirm exact surface, light, and product match, then animate Beats 01–03 (passing `[KF-BEFORE, KF-AFTER]` into `kling45` `480p` draft first, or product refs into `muse_video_2` for tactile hand demos) and deliver signed URLs.

## 4. Locked-Camera Continuity & Satisfaction Grammar

- **Identical-Environment Lock:** Specify verbatim across both keyframes and motion prompts: `Locked tripod 35mm lens angled 30 degrees down over light matte oak kitchen counter, natural overcast daylight from left window, exact same mug and ceramic bowl position in background — zero lighting shift or room drift between Before and After.`
- **Tangible Proof Action:** Describe one crisp physical pass (`a single smooth left-to-right wipe lifting dark espresso residue into a spotless dry streak`, `loose USB cords clicking cleanly into matte walnut magnetic channel slots`) — avoid magical sparkles or unrealistic instant vanishes.
- **Crisp Satisfying Audio (`veo31_lite` / `muse_video_2`):** Prompt natural everyday foley (`clean silicone squeegee glide`, `crisp magnetic snap`, `soft microfiber buff`) rather than loud generic music beds.
- **Social Ad Safe Zones (`9:16`):** Keep transformation action centered between `top 18%` and `68%`; reserve top `16%` for subtle `"Before"` / `"After"` labels and keep bottom `28%` + right `16%` clear of TikTok/Reels UI and captions.

## 5. Ad-Platform Policy & Truth Guardrails

- Strictly comply with Meta, TikTok, and Google Ads policies: use before-and-after transformation creatives for home, kitchen, automotive, cleaning, and workspace objects — avoid prohibited personal-attribute body, weight-loss, or unverified medical before-after ad claims.
- Represent only real physical outcomes the actual product delivers; keep product shape, nozzle, and brand logo locked verbatim to user photos.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
