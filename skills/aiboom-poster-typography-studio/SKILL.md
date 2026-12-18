---
name: aiboom-poster-typography-studio
description: Design film posters, concert flyers, album covers, and book covers with exact legible verbatim typography lock and 4K print-ready delivery via the aiboom.ai MCP server using muse_image_2 and image_upscale. Use when a user needs an indie movie poster, gig flyer, vinyl album sleeve, or book cover with crisp graphic layout, real art-direction styles, and zero misspelled text.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Poster & Editorial Typography Studio

Create print-grade film posters, concert flyers, album sleeves, and book covers via `https://aiboom.ai/mcp` with exact quoted typography rendered cleanly by `muse_image_2` and sharpened to press-ready 4K via `image_upscale`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Letter-by-Letter Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Verify Spelling Before 4K Print Upscale:** NEVER run `image_upscale` on a poster until both you and the user have audited every single rendered character, kerning pair, and date on the `muse_image_2` proof (`$0.014` ref each).
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.

## 2. Print & Cover Format Matrix

| Deliverable | Aspect Ratio | Typography Hierarchy Budget | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Film / Festival Poster** | `2:3` vertical | Main Title + optional 1 short tagline (leave dense billing blocks for vector post) | `muse_image_2` (`$0.014` ref) -> `image_upscale` 4K |
| **Concert / Club / Event Flyer** | `4:5` or `2:3` | Headliner Name + Date + City/Venue (max 3 crisp text blocks) | `muse_image_2` -> `image_upscale` 4K |
| **Album & Single Cover Art** | `1:1` square | Artist + Album Title legible at both `300×300px` streaming thumb & vinyl sleeve | `muse_image_2` -> `image_upscale` 4K |
| **Book & Editorial Cover** | `2:3` vertical | Strong central visual metaphor + Book Title + Author Name + clean margin bleed | `muse_image_2` -> `image_upscale` 4K |
| **Motion Poster / Story Teaser** | `9:16` / `2:3` · `5s` | Optional subtle ambient flicker/smoke behind locked static poster title | Approved 4K poster -> `vivix_w12` (`5s` · `$0.068` ref) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Precision Typography & Graphic Layout (`muse_image_2` · `$0.014` ref):** Mandatory primary model for posters and covers — excels at exact quoted text fidelity, geometric Swiss grids, screenprint registration, and matching style series via `imageUrls` (`maxRefs: 10`).
- **4K Print-Ready Upscaling (`image_upscale`):** Enlarges the spelling-verified proof to 4K resolution with razor-sharp letterforms, halftone paper grain, and ink edges ready for print layout or Spotify/Apple Music distribution.
- **Optional Motion Teaser (`vivix_w12` · `$0.068` ref):** Animates only ambient light or background texture while keeping the locked title crisp.

## 4. Exact `aiboom` MCP Workflow

1. Lock EVERY exact text string verbatim with the user (capitalization, punctuation, dates, accents) plus format aspect ratio (`2:3`, `4:5`, `1:1`) and graphic movement (Swiss International Grid, two-ink Risograph, 1970s editorial illustration, stark minimalist photography).
2. Call `catalog` (`$0`) to verify live `muse_image_2` and `image_upscale` IDs and supported poster aspect ratios.
3. Call `quote` (`$0`) for 2–3 distinct typographic layout directions (`muse_image_2`), present the exact credit quote, and wait for explicit approval.
4. Run `start` -> `status`, audit every letter and word against the user's verbatim copy list, and refine if any phantom glyph, typo, or cramped edge appears.
5. Once spelling and hierarchy pass 100%, call `quote` -> confirm -> `start` -> `status` with `image_upscale` for the final 4K print master.

## 5. Typography Lock, Bleed & Copyright Guardrails

- **Exact Verbatim Quote Rule:** Wrap EVERY desired word in double quotes with explicit placement and typeface style (e.g., `Bold condensed grotesque white sans-serif title "MIDNIGHT TRANSIT" aligned cleanly across top third; small tracked uppercase subtitle "OCTOBER 18 · ALMATY" at bottom center; zero other text, zero mock credits, zero barcodes`).
- **Safe Print Bleed & Thumbnail Check:** Keep all critical text at least `10%` inside outer canvas borders for safe print trim; verify `1:1` album titles remain bold and readable when shrunk to mobile player thumbnails.
- **No Unwanted Fine Print:** For theatrical credits blocks, QR codes, sponsor rows, or ISBN barcodes, reserve a clean negative-space footer band and instruct the user to typeset tiny vector copy in Figma, Illustrator, or InDesign.
- **Original Rights Hygiene:** Create original art and copy from user briefs or licensed brand photography only — never imitate copyrighted studio logos, trademarked movie/band posters, or unauthorized celebrity likenesses.
