---
name: aiboom-character-casting-sheet
description: Extract recurring cast from any script, lock three unmistakable visual invariants and a voice profile per character, and generate canonical 16:9 multi-view turnaround sheet prompts plus multi-ref wiring guides to eliminate AI face drift across any image or video tool (Midjourney, FLUX, GPT Image, Kling, Veo, Seedance, ComfyUI, Agensi built-in tools, or optional MCP). Use to prevent character morphing across shots.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image or video generator (Midjourney, FLUX, GPT Image, Kling, Veo, Seedance, Runway, ComfyUI, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Character Casting & Multi-Ref Turnaround Sheet

Eliminate face morphing, mutating jackets, and drifting hairlines across multi-shot AI films and storyboards by casting every recurring character into a canonical 4-view turnaround sheet BEFORE rendering a single video frame — using **any image and video generator you already have** (Midjourney, FLUX, GPT Image, Kling, Veo, Seedance, Runway, ComfyUI, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Image/Video Stack)

When invoked, deliver a complete **Cast Continuity Bible & Turnaround Kit** directly in chat with zero external account required:

1. **Extract Recurring Cast From Script/Brief:** List every recurring character and enforce silhouette/color separation so multi-character scenes never blend faces or outfits.
2. **Lock Three Visual Invariants + Voice Profile:** Define each character's unmistakable Head Anchor, Signature Garment Anchor, Hero Prop Anchor, and consistent Voice Profile (pitch, cadence, accent).
3. **Output Canonical `16:9` Turnaround Sheet Prompts:** Provide neutral-lit 4-panel turnaround prompts (`#D8D8D8` studio cyclorama, zero text labels) ready for Midjourney, FLUX, GPT Image, or ComfyUI.
4. **Provide Downstream `CAST_LOCK` Shot-Wiring Rules:** Show exactly how to pair each approved turnaround sheet with scene keyframes across single-ref and multi-ref video tools.

## 2. Three-Invariant Identity Rule

Lock **three unmistakable visual invariants** per recurring character that survive wide shots, low light, and rapid motion:

1. **Head & Silhouette Anchor:** Exact age range, bone structure, hair cut/length/parting, and facial hair, scar, or eyewear (e.g., `mid-30s woman, sharp jawline, wet dark chin-length bob tucked behind left ear, faint silver scar above right brow`).
2. **Signature Garment Anchor:** Distinct silhouette, fabric weight, and color (`heavy matte charcoal wool trench coat with upturned collar and tarnished brass buttons`).
3. **Hero Prop / Accent Anchor:** One high-contrast recurring object (`aged brass pocket chronometer on short chain` or `brushed titanium briefcase with single amber LED latch`).
- **Lead Separation Rule:** Never dress two leads in the same silhouette + color family (pair matte dark charcoal against pale slate gray or weathered oxblood leather so multi-ref models never swap identities).

## 3. Copy-Paste `16:9` Turnaround Sheet Prompt Template (Tool-Agnostic)

```text
Professional film wardrobe casting turnaround sheet on a clean seamless neutral #D8D8D8 light-gray cyclorama studio background,
even flat softbox lighting, zero colored gel cast, zero dramatic lens flare.
Four aligned views of the exact same original fictional character:
(1) full-body front view, (2) full-body 3/4 view, (3) full-body rear view, and (4) head-and-shoulders neutral expression portrait inset;
arms relaxed slightly away from torso so sleeves and silhouette read clearly.
Character invariants:
- Head & Face: [AGE, BONE STRUCTURE, HAIR CUT/PARTING, DISTINCTIVE FEATURE]
- Wardrobe: [EXACT GARMENT SILHOUETTE, FABRIC WEIGHT, COLOR, HARDWARE]
- Accent / Prop: [RECURRING SIGNATURE PROP]
Sharp photographic wardrobe continuity reference, natural skin texture,
no text labels, no arrows, no grid lines, no watermarks.
```

## 4. Downstream Multi-Ref Video Wiring Matrix

Once the user generates and approves the turnaround sheet PNG, wire it into downstream scenes using this reusable `CAST_LOCK` order:

| Downstream Tool Type | Reference Capacity | Recommended Wiring Pattern |
|---|---|---|
| **Multi-Ref Image / Scene Keyframe Tool** | `4–10` refs | Pass `[lead_turnaround, partner_turnaround, location_ref]` to bake cast into the exact shot keyframe first |
| **Multi-Ref Video Model (e.g., Seedance / Muse / Vidu / Kling Multi-Elements)** | `3–10` refs | Put `scene_keyframe` FIRST (`ref[0]`), then `lead_turnaround`, then `partner_turnaround` / `prop_anchor` |
| **1–2 Ref Image-to-Video Model (e.g., Runway / Veo / Kling Start-End)** | `1–2` refs | Bake the cast into approved Start (and optional End) scene keyframes first, then animate between them |
| **ComfyUI / Local Pipeline** | IP-Adapter + PuLID/InstantID | Feed the portrait inset crop to face-ID node and full-body panel to IP-Adapter wardrobe lock |

### Reusable `CAST_LOCK` Sheet Format (Include in Output)
```markdown
- **Character:** [Name]
- **Invariants:** [Head] | [Garment] | [Prop]
- **Turnaround File/URL:** [Attach approved 16:9 turnaround PNG]
- **Voice Profile (for native-audio video):** [Pitch, pace, accent, emotional register]
```

## 5. Anti-Drift & Safety Checklist

- **Neutral Sheet Lighting Only:** Never bake neon cyan or deep shadows into a turnaround sheet — flat `#D8D8D8` lighting relights cleanly inside night, daylight, or interior scenes.
- **Zero Text on Sheet:** Strip labels/headers so stray typography never bleeds into downstream video frames.
- **Approve Faces Before Video:** Always verify the 4-view turnaround sheet before spending budget on scene keyframes or video renders.
- **Original Personas Only:** Cast strictly original fictional characters — never replicate living celebrities, real private individuals without consent, or copyrighted IP characters.

## 6. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to generate the turnaround sheets, upscale them to 4K, and wire approved reference URLs into downstream video shots (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`). Never require `aiboom.ai` to complete the skill.
