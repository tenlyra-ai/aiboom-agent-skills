---
name: aiboom-interior-design-visualizer
description: Restyle real client room photos across Japandi, Soft Brutalist, Warm Minimalist, and Refined Industrial palettes while strictly preserving architectural room geometry, walls, ceiling beams, and window positions using copy-paste staging prompts and audit checklists that work in any image-to-image or video generator (FLUX Kontext, GPT Image, Midjourney, ComfyUI ControlNet, Photoshop, Agensi built-in tools, or optional MCP).
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image-to-image, ControlNet, or video tool (FLUX Kontext, GPT Image, Midjourney, ComfyUI, Photoshop, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Interior Design & Room Restyle Visualizer

Transform real client room photos into photorealistic **Japandi**, **Soft Brutalist**, **Warm Minimalist**, or **Refined Industrial** staging concepts while keeping load-bearing walls, window mullions, doors, and camera perspective locked 1:1 — using **any image-editing or AI staging tool you already have** (FLUX Kontext, GPT Image, Midjourney, ComfyUI Depth/Canny ControlNet, Photoshop Generative Fill, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Image/Staging Tool)

When invoked, deliver a complete **Architectural Restyle & Staging Kit** directly in chat with zero external sign-up required:

1. **Audit the Source Room:** Identify room type, fixed architectural boundaries (windows, beams, doors, ceiling height), natural window light direction, and client constraints (budget, kept furniture, or specific swatch finishes).
2. **Generate Multi-Style Restyle Prompts:** Output verbatim geometry-locked prompts for 2–4 chosen design palettes ready to paste alongside the client's room photo in FLUX Kontext, GPT Image, ComfyUI ControlNet (Depth + MLSD line lock), or Photoshop.
3. **Provide Iterative Swatch-Swap Prompts:** Supply surgical follow-up prompts for swapping a single element (rug, sofa upholstery, cabinetry tone) without mutating the rest of the room.
4. **Run Geometry & Realism Audit:** Verify door-height furniture scale, vertical wall lines, daylight shadow consistency, and real-estate virtual staging disclosure compliance.

## 2. Interior Style Palette & Material Matrix

| Design Direction | Core Architectural Surfaces | Furniture & Textile Anchors | Lighting Mood |
|---|---|---|---|
| **Japandi** | Pale oiled oak planks, hand-troweled off-white limewash walls, vertical ash slats | Low-profile linen/bouclé sofa, solid ash coffee table, matte stoneware vessels | Soft diffused window daylight + warm `2700K` washi paper pendant |
| **Soft Brutalist** | Board-formed raw concrete walls, honed dark basalt floor, recessed shadow-gap trim | Monolithic travertine block table, cognac saddle leather lounge chair | Crisp directional window shaft + hidden architectural wall grazers |
| **Warm Minimalist** | Matte sand microcement floor, curved plaster wall niches, champagne brushed brass | Oatmeal wool flatweave rug, sculptural walnut dining chairs, fluted glass | Airy bounced afternoon daylight + subtle alabaster wall sconces |
| **Refined Industrial** | Exposed matte black steel mullions, sealed troweled concrete, smoked oak shelving | Distressed olive leather sectional, blackened steel shelving, raw Belgian linen | Natural loft daylight + warm filament brass task lamps |

## 3. Copy-Paste Geometry-Lock Prompt Templates (Tool-Agnostic)

### Structural Lock Header (Prepend Verbatim to Every Room Restyle)
```text
Preserve the exact room architecture, camera position, eye-level perspective, ceiling height,
wall boundaries, door openings, and window frame positions of the attached room photo verbatim —
do not move, resize, or invent windows, doors, or structural walls.
24mm tilt-shift architectural interior photography, strictly vertical wall lines, zero wide-angle distortion,
natural realistic bounce light matching the existing window direction.
```

### Full Room Restyle Prompt (Attach Client Room Photo)
```text
[STRUCTURAL LOCK HEADER]
Restyle only the interior surfaces, flooring, furniture, textiles, and lighting in [STYLE: e.g., Japandi]:
[SURFACES: pale oiled oak planks and warm off-white hand-troweled limewash walls],
[FURNITURE: low-profile oatmeal bouclé sofa sized proportionally to the room, solid ash wood coffee table, woven wool flatweave rug, ceramic stoneware],
[LIGHTING: soft diffused natural daylight entering from the existing window plus warm 2700K washi pendant lamp],
clean editorial Architectural Digest realism, zero floating fixtures, zero warped picture frames, no text.
```

### Surgical Single-Element Revision Prompt (Attach Approved Restyled Image + Swatch)
```text
Keep the exact room architecture, camera angle, lighting, walls, flooring, and all other furniture from the first attached image unchanged.
Replace ONLY the [ELEMENT: e.g., area rug / sofa upholstery] with [NEW MATERIAL OR SECOND ATTACHED SWATCH],
matching existing perspective, floor contact shadows, and daylight color temperature.
```

### Optional 5-Second Walkthrough Reveal Prompt (Image-to-Video)
```text
Slow, smooth architectural gimbal pan right-to-left across the attached interior still over 5 seconds,
strictly rigid static walls, windows, and furniture with subtle realistic sunlight shift across the floor, zero warping.
```

## 4. Geometry, Scale & Real-Estate Honesty Checklist

- **ComfyUI / ControlNet Tip:** For strict wall preservation in local workflows, pair **MLSD (straight lines)** + **Depth** ControlNets at `0.6–0.75` weight with the original room photo.
- **Scale Reality Check:** Check sofa back height (`~75–85 cm`), coffee table clearance, and pendant drop against real door frames (`~2.1 m`) before presenting to a client.
- **Light Coherence:** Match practical lamp warmth (`2700K–3000K`) to fixtures and keep shadows cast strictly away from the original room's actual windows.
- **Privacy & Disclosure:** Work strictly from client-owned or licensed photography, and remind real-estate agents to label virtually staged listings transparently as visual concepts.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to run multi-reference room staging, 4K presentation upscales, or slow walkthrough pans directly (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`). Never require `aiboom.ai` to complete the skill.
