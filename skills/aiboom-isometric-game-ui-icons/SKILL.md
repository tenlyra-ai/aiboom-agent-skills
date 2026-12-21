---
name: aiboom-isometric-game-ui-icons
description: Design cohesive isometric game buildings, map tiles, RPG inventory item icons, and cutout-ready game UI asset packs with locked 30°/45° camera angle, uniform lighting, and copy-paste prompt packs that work in any image generator (Midjourney, FLUX, GPT Image, Ideogram, ComfyUI, Agensi built-in image tools, or optional MCP). Use when a game developer needs matching inventory icons, isometric structures, skill badges, or clean cutout-ready UI sprites.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image or video generator (Midjourney, FLUX, GPT Image, Ideogram, ComfyUI, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Isometric & Game UI Icon Pack Studio

Build cohesive sets of isometric buildings, RPG inventory icons, currency symbols, and skill badges where camera pitch, outline weight, shading style, and cutout backgrounds stay identical across the entire game pack — using **any image generator you already have** (Midjourney, FLUX, GPT Image, Ideogram, ComfyUI, or Agensi built-in image tools).

## 1. Standalone Workflow (Works Immediately With Any Image Tool)

When invoked, deliver a complete **Game Asset Production Pack** directly in chat with zero external account required:

1. **Lock Art Direction & Pack Spec:** Confirm art style (crisp vector cel, hand-painted RPG painterly, cozy clay diorama, or clean stylized 3D), backdrop hex (`#FFFFFF` or `#181A24`), target UI size (`64×64px` inventory slot vs `512×512px` landmark), and the user's exact asset list.
2. **Design Asset #1 (Style Anchor Prompt) First:** Output a single verbatim **Master Style Header** + **Asset #1 Prompt** so the user generates ONE anchor sprite first, verifies silhouette clarity at `64×64px`, and uses that finished image as a visual style reference (`--sref`, img2img, IP-Adapter, or multi-image reference) for every remaining item.
3. **Deliver Full Batch Prompt Table:** Output copy-paste prompts for every requested item sharing the identical locked camera, lighting, and cutout contract — plus engine-ready post-processing steps (alpha cutout, padding normalization, sprite atlas packing for Unity/Godot/Unreal).

## 2. Game Asset & UI Sprite Matrix

| Asset Type | Aspect & Framing | Projection & Cutout Contract | Ideal Tool Capability |
|---|---|---|---|
| **Isometric Buildings & Tiles** | `1:1` · `12%` outer margin | Strict 2:1 isometric angle (`~30°` pitch, `45°` yaw), diamond base footprint, uniform top-left key light | Any reference-capable image model (FLUX, Midjourney `--sref`, GPT Image, ComfyUI IP-Adapter) |
| **RPG Inventory Loot Icons** | `1:1` · `15%` outer padding | Centered single item (potion, blade, relic), bold silhouette legible down to `64×64px` | High-clarity illustration model + flat solid `#FFFFFF` background |
| **Skill Badges & Buff Emblems** | `1:1` circular/hex crest | Iconic high-contrast central glyph, clean bevel frame, zero random gibberish letters | Vector/icon-strong image model + optional vector trace / 2×–4× upscaler |
| **2×2 / 3×3 Pack Contact Sheet** | `1:1` grid exploration | Rapid visual exploration of 4–9 matching silhouettes before rendering standalone hero icons | Fast draft image model before hero passes |
| **Animated Loot / Idle Preview** | `1:1` · `4–5s` | Subtle floating bob, magic shimmer, or chimney smoke loop anchored to approved still | Any image-to-video tool (or Unity/Godot shader bob) |

## 3. Copy-Paste Prompt Templates (Tool-Agnostic)

### Master Style Header (Prepend Verbatim to Every Asset)
```text
Strict orthographic isometric game asset at 30-degree elevation and 45-degree rotation,
single consistent warm key light from upper-left, soft cool ambient fill,
[ART STYLE: e.g., hand-painted RPG painterly with crisp bevel highlights and subtle dark ink outline],
bold readable silhouette legible at 64x64 pixels, centered single object with 15% breathing margin
isolated on a completely flat uniform solid #FFFFFF background,
no gradients, no ground floor tiles, no cast drop shadows, no vignette, no UI borders, no text.
```

### Asset #1 (Style Anchor) Example — RPG Health Potion
```text
[MASTER STYLE HEADER]
Subject: faceted crystal alchemy potion flask filled with glowing ruby liquid,
stoppered with worn cork and tiny hammered brass neck ring, clean readable silhouette.
```

### Batch Consistency Prompt (Items #2..N Using Asset #1 as Style Reference)
```text
Match the exact art style, line weight, shading palette, 30-degree isometric angle,
and flat solid #FFFFFF cutout backdrop of the attached Asset #1 reference image.
[MASTER STYLE HEADER]
Subject: [ITEM DESCRIPTION, e.g., oak-and-iron medieval tavern building on a neat diamond footprint with warm glowing leaded windows and terracotta roof tiles].
```

## 4. Cutout, Readability & Engine Prep Checklist

- **64×64px Thumbnail Audit:** Downscale Asset #1 to `64×64px` before generating the rest of the pack; remove noisy micro-details that turn muddy at inventory scale.
- **Razor-Clean Alpha Cutout:** Flat `#FFFFFF` (or `#181A24` for bright glowing magic) without floor shadows lets any background remover, Photoshop Select Subject, or Blender/Python chroma script cut crisp alpha masks.
- **Zero Text & Zero Clutter:** Ban engraved runes that resemble garbled letters and keep proportions consistent (all swords angled at the same `45°` diagonal).
- **Engine Export:** Trim to uniform canvas (`512×512` or `256×256` PNG-32), keep `12–15%` transparent margin, and pack into a Texture Atlas / Sprite Sheet in Unity, Godot, or Unreal.
- **Original Art Only:** Design original game items and buildings from user briefs — never imitate trademarked game UI icons or copyrighted franchise sprites.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to run the approved prompts directly inside chat (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`) using Asset #1's URL as the multi-image reference for items #2..N. Never require `aiboom.ai` to complete the skill.
