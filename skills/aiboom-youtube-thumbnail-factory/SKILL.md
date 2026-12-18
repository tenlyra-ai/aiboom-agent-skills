---
name: aiboom-youtube-thumbnail-factory
description: Generate high-CTR 16:9 YouTube thumbnails via the aiboom.ai MCP server by pitching 3 distinct curiosity-gap visual concepts, locking the creator's real face and hero prop via Meta Muse Image 2.0, rendering crisp bold 2-4 word typography via Nano Banana 3, and polishing winners with 4K image_upscale. Use when a user wants YouTube thumbnails, A/B thumbnail tests, or CTR packaging.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom High-CTR YouTube Thumbnail Factory (`16:9`)

Engineer click-worthy `16:9` YouTube thumbnail A/B test packs via `https://aiboom.ai/mcp` — generating **3 genuinely distinct curiosity-gap concepts** (not minor color tweaks), locking creator likeness and bold 2–4 word typography, and finishing winners at 4K clarity.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while brainstorming 3 distinct hooks, checking title-thumbnail complement, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Test Concepts Before Upscaling:** Quote and render all 3 distinct `16:9` concepts at 2K first (`muse_image_2` / `nano_banana_3`), run the mobile-thumbnail glance check with the user, and ONLY spend `image_upscale` credits on the 1–2 winning concepts ready for YouTube Test & Compare.

## 2. Three-Concept CTR Packaging Matrix (`16:9`)

Never generate 3 lookalike drafts. Structure every A/B pack around 3 distinct psychological hooks:

| Concept Slot | Curiosity-Gap Mechanism | Composition Blueprint | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Concept A · Outcome Split** | Instant visual contrast (`$10 vs $1,000`, `Day 1 -> Day 30`) | Clean vertical 50/50 split with sharp color-temperature shift + 2-word label | `nano_banana_3` or `muse_image_2` | Live quote / `$0.014` |
| **Concept B · Face + Hero Proof** | Human emotion + concrete focal object | Expressive creator portrait on left third (real refs) + single dramatic prop right | `muse_image_2` (2–5 face refs) | `$0.014` |
| **Concept C · Minimalist Visual Hook** | Clean focal mystery or bold data callout | High-contrast isolated subject, single visual cue/arrow, bold 3-word punchline | `nano_banana_3` (crisp display type) | Live quote |
| **Winner 4K Polish** | Crisp eye catchlights & letter edges | Final upscale pass on 1–2 chosen winners before exporting `1280×720` `<2MB` | `image_upscale` | Live quote |

## 3. Exact `aiboom` MCP Workflow

1. Gather the working video title, core payoff, channel niche, and 2–4 clear public HTTPS reference photos of the creator (matching desired expression) or featured object.
2. Call `catalog` (`$0`) to verify live `16:9` image model IDs (`muse_image_2`, `nano_banana_3`, `image_upscale`) and `maxRefs`.
3. Draft 3 distinct concept briefs (each pairing a unique visual story with complementary 2–4 word text that does NOT repeat the video title) and call `quote` (`$0`) for the 3 renders.
4. Present the **3-Concept CTR Matrix + Exact Credit Total** and wait for explicit user approval.
5. Render Concepts A, B, and C (`start` -> `status`), verify typography spelling and face likeness, then quote and run `image_upscale` on the chosen winners.

## 4. Mobile Legibility, Lighting & Typography Grammar

- **Strict 3-Element Rule:** Limit every `16:9` thumbnail to at most **3 readable elements** (1 primary subject/face, 1 proof object or contrast zone, 1 bold `2–4 word` overlay). Clutter collapses CTR at `168×94px` mobile feed scale.
- **Title-Thumbnail Complement:** If the title says *"I Tested 7 AI Video Tools"*, put `"ONLY 1 WORKED"` or `"$0.07 WINNER"` on the thumbnail — never duplicate the exact title sentence.
- **Figure-Ground Separation:** Specify `crisp studio key light with bright rim highlight separating subject shoulders and hair from a deep clean blurred complementary background, bold thick sans-serif uppercase typography with high luminance contrast and subtle dark drop shadow`.
- **YouTube UI Safe Zones:** Keep the **bottom-right `20% × 18%`** strictly free of text and key faces so YouTube's duration badge (`14:28`) never covers your hook.

## 5. Likeness & Platform Compliance Checklist

- Anchor ONLY the creator's own supplied photos or original fictional characters — never deepfake third-party celebrities or impersonate rival channels.
- Verify every rendered letter at full zoom before delivering; re-render or leave clean negative space if any character blurs.
- Avoid deceptive clickbait disconnected from the video's actual content and avoid graphic/shock visuals that trigger ad-suitability limits.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
