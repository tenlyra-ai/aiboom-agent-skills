---
name: aiboom-kids-storybook-illustrator
description: Illustrate consistent children's picture book character spreads in cohesive watercolor, gouache, or colored-pencil styles plus gentle 5-second animated bedtime loops and soft lullaby stems via the aiboom.ai MCP server using live models (muse_image_2, nano_banana_3, image_upscale, vivix_w12, kling45, veo31_lite, and suno-v6) with exact pre-render credit quotes. Use when a user wants children's book art, character sheets, or animated bedtime stories.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Kids Storybook Illustrator & Bedtime Loops

Create print-ready children's picture book spreads with rock-solid character consistency across every page — plus gentle 5-second animated bedtime loops and soft lullaby beds — using `https://aiboom.ai/mcp`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Character-Lock Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during character design, page breakdown, and cost estimation).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Turnaround-First Rule:** NEVER render 8–12 book pages before approving the Character Sheet. Lock the hero's exact proportions, clothes, and watercolor medium in 1–2 stills first, then reuse that URL on every spread.
- **100% Auto-Refund:** Failed upstream jobs automatically refund credits on `aiboom.ai`.

## 2. Picture Book & Bedtime Loop Production Matrix

| Storybook Deliverable | Format | Role | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Character Turnaround Sheet** | `16:9` still | Front, side, and expressive pose + color swatch lock | `muse_image_2` (master identity anchor) |
| **Book Cover Illustration** | `3:4` / `1:1` | Warm hero scene with clean top 30% sky for title | `nano_banana_3` (with title) or `muse_image_2` (art only) |
| **Double-Page Story Spreads** | `16:9` still | Sequential story scenes referencing turnaround URL | `muse_image_2` (up to 10 refs for multi-character scenes) |
| **Print-Ready 4K Page Master** | `4K PNG` | Sharp cold-press paper texture for 300 DPI printing | `image_upscale` on approved spreads |
| **Gentle 5s Bedtime Loop** | `720p · 5s` | Subtle fireflies, swaying leaves, drifting clouds | `vivix_w12` (5s) or `kling45` (start=end seamless loop) |
| **Ambient Story Moment** | `720p · 8s` | Gentle rain on window, crackling hearth, or speaking buddy | `veo31_lite` (8s + soothing audio) or `muse_video_2` (multi-ref) |
| **Bedtime Lullaby Stem** | Stereo track | Felt piano, acoustic harp, or soft music-box melody | `suno-v6` (2 stereo instrumental mixes) |

## 3. Exact `aiboom` MCP Workflow

1. Define the **Hero Character Bible** (exact species/age, 3 signature colors, outfit details like `mustard knit scarf and tiny brass lantern`) and **Illustration Medium** (`hand-painted gouache and cold-press 300gsm watercolor paper, visible dry-brush grain`).
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios, and `maxRefs`.
3. Call `quote` (`$0`) for the Character Turnaround Sheet first, plus an itemized estimate for planned spreads, optional `image_upscale`, animated loops, and `suno-v6` lullaby.
4. Present the **Storybook Production & Credit Table** and wait for explicit approval.
5. Render and approve the Character Turnaround (`start` -> `status`), then pass its public HTTPS URL into `imageUrls` for every spread (attaching secondary character refs when siblings or animal companions appear together).

## 4. Storybook Composition & Gentle-Motion Rules

- **Text Gutter & Spine Safety:** On double-page spreads, keep the center `8%` vertical spine crease clear of character faces and reserve a calm `35%` cream-sky or meadow margin on one side for readable story text.
- **Tactile Traditional Media:** Specify real paper and pigment cues (`soft watercolor blooms, warm colored-pencil outlines, gentle matte gouache highlights`) and reject glossy plastic 3D buzzwords.
- **Soothing Bedtime Pacing:** For `vivix_w12` / `kling45` loops, animate ONLY ambient nature (`slowly drifting clouds, gently twinkling stars, soft lantern flicker, subtle breathing`) on a completely locked camera so children wind down calmly.
- **Recurring Props:** Keep signature props (red umbrella, striped plush bear, patchwork quilt) consistent by referencing earlier approved spread URLs in `imageUrls`.

## 5. Child Safety & Originality Guardrails

- **Strictly Original Characters:** Create original storybook heroes only — never imitate copyrighted franchises, trademarked animated studios, or existing published picture-book characters.
- **Age-Appropriate Tone:** Keep lighting, expressions, and environments warm, cozy, and reassuring — zero frightening imagery or harsh flashing motion.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never expose secrets in book metadata or prompts.
