---
name: aiboom-social-carousel-designer
description: Design cohesive 5-to-7 slide Instagram (4:5) and LinkedIn PDF educational and product carousels via the aiboom.ai MCP server using a locked visual style master in Meta Muse Image 2.0, crisp editorial typography plates in Nano Banana 3, deliberate swipe hooks, and optional 4K image_upscale polish. Use when a user wants Instagram carousels, LinkedIn slide decks, or multi-card social storytelling.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Social Carousel Designer (`4:5` IG & LinkedIn)

Design cohesive, save-worthy 5–7 slide Instagram (`4:5`) and LinkedIn PDF carousels via `https://aiboom.ai/mcp` — locking one editorial color palette, surface texture, grid rhythm, and typography hierarchy across every card so the entire deck feels art-directed.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Style-Lock Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while outlining all 5–7 slide headlines, visual metaphors, and credit quotes).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Slide 01 Master Lock Rule:** Render and approve **Slide 01 (Cover)** FIRST (`nano_banana_3` or `muse_image_2`). Once the user approves the exact background paper/matte surface, HEX color palette, typography feel, and margins, pass Slide 01's URL via `imageUrls` into `muse_image_2` for Slides 02–07 so zero visual drift occurs across the swipe sequence.

## 2. Six-Slide Educational & Product Carousel Architecture (`4:5`)

| Slide Slot | Retention Job | Copy & Visual Budget | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Slide 01 · Scroll-Stopper Cover** | Earn the first swipe | Bold 4–7 word headline + single iconic visual focal point + subtle swipe cue | `nano_banana_3` (master) | Live quote |
| **Slide 02 · Tension / Problem Setup** | Agitate reader's real pain | Short 1-line problem claim + simple visual contrast diagram | `muse_image_2` (ref Slide 01) | `$0.014` |
| **Slide 03 · Pillar / Step 01** | Deliver concrete value beat 1 | Numbered badge (`01`) + bold headline + 15–22 words + clean spot graphic | `muse_image_2` (ref Slide 01) | `$0.014` |
| **Slide 04 · Pillar / Step 02** | Deliver concrete value beat 2 | Numbered badge (`02`) + bold headline + 15–22 words + visual example | `muse_image_2` (ref Slide 01) | `$0.014` |
| **Slide 05 · Pillar / Step 03 / Proof** | Deliver concrete value beat 3 | Numbered badge (`03`) + metric/product showcase (anchor product photo if DTC) | `muse_image_2` (ref Slide 01 + product) | `$0.014` |
| **Slide 06 · Cheat-Sheet + Save CTA** | Trigger saves, shares & follows | Scannable 3-bullet recap card + crisp `Save for later` / brand handle footer | `muse_image_2` + optional `image_upscale` | `$0.014` + live quote |

## 3. Exact `aiboom` MCP Workflow

1. Gather the carousel topic, target platform (`Instagram 4:5` or `LinkedIn 4:5 / 1:1`), exact brand colors (3 HEX codes max: background, ink, accent), visual aesthetic (`warm editorial cream paper`, `Swiss grid dark obsidian`, `clean tactile product card`), and optional product photo URLs.
2. Call `catalog` (`$0`) to verify live model IDs (`nano_banana_3`, `muse_image_2`, `image_upscale`), aspect ratios (`4:5`), and `maxRefs`.
3. Write the tight slide-by-slide copy deck (under 25 words per slide) and call `quote` (`$0`) for Slide 01 first, plus the full 5–7 slide estimate.
4. Present the **Carousel Outline + Exact Credit Table** and wait for explicit user approval.
5. Render and verify Slide 01 (`start` -> `status`), then generate Slides 02–06/07 referencing Slide 01's locked URL (and product photo URLs where needed), inspect every word for spelling accuracy, and optionally run `image_upscale` for crisp LinkedIn PDF zoom.

## 4. Grid Hierarchy, Typography & Swipe-Hook Grammar

- **Unified Design-System Clause:** Repeat verbatim on every slide prompt: `4:5 vertical editorial graphic card matching the exact background paper texture, 3-color palette, border weight, typography style, and generous 8% outer margins of the referenced cover slide.`
- **Swipe-Bridge Micro-Cues:** End Slides 01–05 with a subtle right-edge directional cue (thin accent arrow, continuing horizontal rule, or `01 / 06` top corner index) that visually pulls the thumb to the next frame.
- **Dense-Text Fallback Rule:** Keep rendered in-image text strictly short (`headline <= 7 words`, `subtext <= 20 words`). If a slide needs dense code snippets, long tables, or fine legal footnotes, generate a clean art-directed background plate with `55%` uncluttered text zone so vector copy can be overlaid cleanly.
- **High-Contrast Mobile Readability:** Maintain crisp dark-on-warm-light or warm-white-on-deep-charcoal contrast; never put pale pastel text over busy photographs.

## 5. Quality & Attribution Checklist

- Proofread every single rendered slide word-for-word before final delivery; regenerate any slide with typo artifacts.
- Keep `imageUrls.length <= maxRefs` from `catalog` (typically Slide 01 style lock + optional product/brand logo ref).
- Cite verified public data sources accurately and never replicate copyrighted third-party decks, trademarked templates, or unowned illustrations.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
