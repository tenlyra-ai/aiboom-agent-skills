---
name: aiboom-youtube-thumbnail-factory
description: Engineer high-CTR 16:9 YouTube thumbnail A/B test packs by pitching 3 distinct curiosity-gap visual concepts, writing title-complement 2-4 word hooks, verifying mobile legibility and YouTube UI safe zones, and outputting copy-paste prompts for any image generator (Ideogram, Nano Banana, Midjourney, FLUX, GPT Image, Photoshop, Agensi built-in tools, or optional MCP). Use when a user wants YouTube thumbnails, A/B thumbnail tests, or CTR packaging.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image generator or design tool (Ideogram, Midjourney, FLUX, GPT Image, Photoshop, Figma, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# High-CTR YouTube Thumbnail Factory (`16:9`)

Engineer click-worthy `16:9` YouTube thumbnail A/B test packs — generating **3 genuinely distinct curiosity-gap concepts** (never 3 minor color tweaks), locking bold 2–4 word typography, and checking mobile legibility and YouTube safe zones using **any image generator or design tool you already use** (Ideogram, Midjourney, FLUX, GPT Image, Photoshop, Figma, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Design/Image Tool)

When invoked, deliver a complete **3-Concept YouTube CTR Package** directly in chat with zero external account required:

1. **Audit Title + Payoff:** Collect the video title, core emotional/factual payoff, channel niche, and whether the creator appears on camera.
2. **Pitch 3 Distinct Curiosity-Gap Concepts (A / B / C):** Structure three psychologically different hooks (Outcome Split, Face + Hero Proof, Minimalist Visual Hook) with complementary `2–4 word` overlay text that **never repeats the video title verbatim**.
3. **Output Ready-to-Paste `16:9` Prompts + Layout Specs:** Provide tailored image prompts (with exact subject placement, lighting separation, negative space for text, and typography styling) ready for Ideogram, GPT Image, Midjourney (`--ar 16:9`), FLUX, or Photoshop/Figma compositing.
4. **Run Mobile Glance & Safe-Zone QA:** Score each concept against the 3-element rule, `168×94px` mobile feed test, and YouTube's bottom-right timestamp badge safe zone before exporting `1280×720` (`<2MB`).

## 2. Three-Concept CTR Packaging Matrix (`16:9`)

| Concept Slot | Curiosity-Gap Mechanism | Composition Blueprint | Best Tool Workflow |
|---|---|---|---|
| **Concept A · Outcome Split** | Instant visual contrast (`$10 vs $1,000`, `Day 1 -> Day 30`, `Before / After`) | Clean vertical 50/50 split with warm-vs-cool color shift + 2-word punch label | Ideogram / GPT Image for clean split text, or 2 stills merged in Figma/Photoshop |
| **Concept B · Face + Hero Proof** | Human emotion + concrete focal proof object | Expressive creator portrait on left third (real photo or face ref) + single dramatic prop on right third | Face-consistent image model or real photo cutout + studio rim-light composite |
| **Concept C · Minimalist Visual Hook** | Clean focal mystery or bold visual callout | Isolated high-contrast subject, single visual cue/arrow, bold 3-word punchline | Typography-accurate image model (Ideogram / GPT Image) or clean background + bold sans-serif in Figma |

## 3. Copy-Paste `16:9` Thumbnail Prompt Templates (Tool-Agnostic)

### Concept A — Outcome Split (`16:9`)
```text
High-CTR YouTube thumbnail 16:9 composition, crisp vertical 50/50 split screen.
Left half (desaturated cool slate tone): [BEFORE / CHEAP / BROKEN STATE].
Right half (vibrant warm golden-hour studio lighting): [AFTER / PRO / WINNING STATE].
Bold clean uppercase geometric sans-serif text at upper center reading "[2-3 WORD HOOK]",
high luminance contrast with subtle dark outline, crisp studio lighting, zero clutter,
keep bottom-right 20% corner completely free of text or key details.
```

### Concept B — Creator Face + Hero Proof (`16:9`)
```text
High-CTR YouTube thumbnail 16:9 composition.
Left third: close-up portrait of [CREATOR DESCRIPTION / ATTACHED REAL PHOTO] with genuine focused curiosity expression,
crisp studio key light and bright rim highlight separating hair and shoulders from a deep clean softly blurred background.
Right two-thirds: single unmistakable focal proof object ([HERO OBJECT/RESULT]),
bold thick sans-serif uppercase 2-3 word label "[HOOK TEXT]" in upper right with high contrast,
maximum 3 visual elements total, bottom-right 20% strictly clear for YouTube duration badge.
```

### Concept C — Minimalist Visual Hook (`16:9`)
```text
Ultra-clean minimalist YouTube thumbnail 16:9 composition.
Single dramatic centered hero subject ([OBJECT / RESULT]) isolated against a rich high-contrast clean backdrop,
one crisp visual pointer or contrast highlight drawing the eye directly to the anomaly,
large bold condensed sans-serif headline "[2-4 WORD PUNCHLINE]" in top third,
readable at tiny 168x94 pixel mobile scale, zero cluttered subtext, bottom-right 20% completely clear.
```

## 4. Mobile Legibility, Safe Zones & Compliance Checklist

- **Strict 3-Element Rule:** Limit every thumbnail to at most **3 readable elements** (1 primary subject/face, 1 proof object or contrast zone, 1 bold `2–4 word` overlay).
- **Title-Thumbnail Complement:** If the title says *"I Tested 7 AI Video Tools"*, put `"ONLY 1 WORKED"` or `"$0.07 WINNER"` on the thumbnail — never duplicate the title sentence.
- **YouTube UI Safe Zone:** Keep the **bottom-right `20% × 18%`** strictly empty of text and key faces so YouTube's duration badge (`14:28`) never obscures the hook.
- **Export Spec:** Finalize winners at `1280×720` (or `1920×1080` downscaled cleanly), PNG or high-quality JPG `< 2MB`, ready for YouTube Studio **Test & Compare**.
- **Likeness & Policy Hygiene:** Anchor ONLY the creator's own supplied photos or original characters — never deepfake third-party celebrities, impersonate rival channels, or use misleading clickbait disconnected from the actual video.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to render Concepts A/B/C and upscale the winning choice (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`) directly inside chat. Never require `aiboom.ai` to complete the skill.
