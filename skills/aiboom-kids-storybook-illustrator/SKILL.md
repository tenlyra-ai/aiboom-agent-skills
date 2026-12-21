---
name: aiboom-kids-storybook-illustrator
description: Plan and illustrate consistent children's picture book character bibles, cohesive watercolor/gouache/colored-pencil spreads with spine-gutter text zones, gentle 5-second animated bedtime loops, and lullaby prompt specs that work in any image, video, or music generator (Midjourney, FLUX, GPT Image, Suno, Udio, Agensi built-in tools, or optional MCP). Use when a user wants children's book art, character sheets, or animated bedtime stories.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image, video, or music generator (Midjourney, FLUX, GPT Image, ComfyUI, Suno, Udio, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Kids Storybook Illustrator & Bedtime Loops

Design cohesive, print-ready children's picture book spreads with rock-solid character consistency across every page — plus gentle 5-second animated bedtime loops and soft lullaby prompts — using **any image, video, or music tool you already have** (Midjourney, FLUX, GPT Image, ComfyUI, Suno, Udio, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Creative Tool)

When invoked, deliver a complete **Picture Book Production Bible** directly in chat with zero external sign-up required:

1. **Build the Hero Character Bible:** Define exact species/age, 3 signature colors, tactile outfit details (`mustard knit scarf, patched denim overalls, tiny brass lantern`), and one locked traditional illustration medium (`hand-painted gouache on 300gsm cold-press watercolor paper, warm colored-pencil outlines`).
2. **Generate the Turnaround Sheet Prompt First:** Output a `16:9` multi-view Character Sheet prompt so the user locks proportions and palette BEFORE illustrating individual pages, then reuses that image as a reference (`--cref`/`--sref`, img2img, or multi-ref) on every spread.
3. **Output Page-by-Page Spread Prompts:** Write every double-page spread prompt with built-in **8% center spine safety** and a calm **35% text zone** for book typography, plus optional gentle bedtime animation and instrumental lullaby prompts.

## 2. Picture Book & Bedtime Deliverable Matrix

| Storybook Deliverable | Format | Design Function | Best Tool Workflow |
|---|---|---|---|
| **Character Turnaround Sheet** | `16:9` still | Front, 3/4, side views + 3-color swatch lock | Any high-consistency illustration model (generate & approve FIRST) |
| **Book Cover Illustration** | `3:4` / `1:1` | Warm hero scene with clean top `30%` sky reserved for title | Illustration model + typography in Canva/Figma/InDesign or Ideogram |
| **Double-Page Story Spreads** | `16:9` (`300 DPI` target) | Sequential story scenes referencing the approved Character Sheet | Character-reference image generation + 2×/4× print upscaler |
| **Gentle 5s Bedtime Loop** | `16:9` · `5s` | Subtle drifting clouds, soft fireflies, swaying grass on locked tripod | Any image-to-video generator on low-motion setting |
| **Bedtime Lullaby Stem** | Instrumental stereo | Felt piano, acoustic harp, or soft music-box melody (`60–72 BPM`) | Suno, Udio, or royalty-free acoustic DAW stems |

## 3. Copy-Paste Storybook Prompt Templates (Tool-Agnostic)

### Master Medium & Palette Lock (Prepend to Every Page)
```text
Hand-painted children's picture book illustration in warm gouache and soft watercolor blooms
on visible 300gsm cold-press watercolor paper with gentle colored-pencil linework,
cozy matte traditional pigments, soft golden afternoon light, storybook warmth,
no glossy 3D plastic rendering, no text, no watermarks.
```

### Character Turnaround Sheet (`16:9` — Generate First)
```text
[MASTER MEDIUM LOCK]
Children's book character design sheet on plain warm cream watercolor paper background:
three matching views (front standing pose, 3/4 walking pose, gentle smiling close-up) of
[ORIGINAL HERO: e.g., a small curious red fox cub wearing a mustard-yellow knit scarf and carrying a tiny brass lantern],
identical proportions, fur markings, and outfit details across all three poses, no text labels.
```

### Double-Page Story Spread (`16:9` — Pass Approved Turnaround as Reference)
```text
Match the exact character design, proportions, scarf color, and gouache paper texture from the attached Character Sheet.
[MASTER MEDIUM LOCK]
Wide double-page picture book spread: [HERO ACTION & SETTING, e.g., fox cub tiptoeing across stepping stones in a twilight meadow with glowing fireflies],
hero positioned clearly in the left third (away from the center 8% vertical book spine crease),
open calm pale-cream twilight sky occupying the right 35% of the frame as clean negative space for story text.
```

### Gentle Bedtime Video Loop & Lullaby Prompt
```text
Video motion (locked static camera): Soft ambient bedtime loop — fireflies drift slowly upward,
meadow grass sways gently in a quiet breeze, lantern light pulses softly; character breathes calmly, zero camera shake.

Music prompt (Instrumental, 65 BPM): Gentle felt piano and soft acoustic harp bedtime lullaby,
warm cozy major-seventh chords, sparse slow melody, zero drums, zero vocals, calm sleep-ready dynamics.
```

## 4. Print Layout, Pacing & Child-Safety Checklist

- **Spine & Bleed Safety:** Keep character faces clear of the center `8%` vertical gutter and keep key details `0.25 in` inside trim margins for KDP / offset print.
- **300 DPI Print Readiness:** Upscale approved spreads to at least `3600px` wide (for 12-inch wide double spreads at 300 DPI) and convert to CMYK proof before press.
- **Strictly Original Characters:** Create original storybook heroes only — never imitate copyrighted franchises, trademarked studios, or existing published book characters.
- **Warm Age-Appropriate Tone:** Keep lighting, expressions, and environments cozy and reassuring — zero frightening imagery or harsh flashing motion.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to generate the character sheet, spreads, 4K print upscales, 5s bedtime loops, and lullaby tracks directly (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`). Never require `aiboom.ai` to complete the skill.
