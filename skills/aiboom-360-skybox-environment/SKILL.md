---
name: aiboom-360-skybox-environment
description: Design equirectangular-ready 2:1 horizon plates, time-of-day weather mood studies, lighting skybox references, and seamless wrap checklists for Unity, Unreal Engine, Blender, and Three.js using copy-paste prompt blueprints that work in any image or video generator (Midjourney, FLUX, GPT Image, ComfyUI, Agensi built-in tools, or optional MCP). Use when a user needs 360 environment backdrops, skybox concepts, or time-of-day mood studies.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image or video generator (Midjourney, FLUX, GPT Image, ComfyUI, Blender, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# 360° Skybox & Environment Plate Studio

Produce seamless-ready `2:1` equirectangular horizon plates, cohesive time-of-day lighting studies, and animated sky backdrops for Unity, Unreal Engine, Blender, Three.js, and VFX lookdev — using **any image/video tool you already own** (Midjourney, FLUX, GPT Image, ComfyUI, Blender, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Image/3D Tool)

When invoked, deliver a complete **360° Skybox Production Kit** directly in chat with zero external sign-up required:

1. **Define World & Engine Spec:** Confirm biome, time of day, primary sun/moon azimuth (`0°–360°`), weather mood, target engine (Unity `Skybox/Panoramic`, Unreal `SkyLight`, Blender `World Environment Texture`, or Three.js `EquirectangularReflectionMapping`), and LDR vs HDRI requirements.
2. **Generate Master Horizon Prompt (`2:1`):** Provide a strict equirectangular prompt locked to a flat `50%` vertical horizon, uncluttered zenith/nadir poles, and matching left/right wrap edges.
3. **Generate Time-of-Day Variant Prompts:** Provide Dawn, Midday, Golden Hour, Overcast, and Night prompt variants anchored to the master horizon silhouette.
4. **Deliver Seam-Fix & Engine Wiring Guide:** Include exact `50%` horizontal offset seam-blending steps (Photoshop/GIMP/Blender/Python) and 1-minute shader wiring for the user's target engine.

## 2. Skybox & Atmospheric Deliverable Matrix

| Deliverable | Aspect / Format | Technical & Visual Contract | Ideal Tool Capability |
|---|---|---|---|
| **Equirectangular Skybox Plate** | `2:1` (`2048×1024` or `4096×2048`) | Horizon locked at `50%` vertical midline, clean zenith dome, uncluttered ground plane | Panoramic-capable image generator (FLUX, Midjourney `--ar 2:1 --tile`, GPT Image, ComfyUI) + 2×/4× upscaler |
| **Time-of-Day Mood Series** | `2:1` / `16:9` set | Identical mountain/city skyline across Dawn, Noon, Golden Hour, Storm, and Night | Image-to-image / style-reference pass anchored on Master Plate #1 |
| **Lighting Key-Direction Study** | `2:1` | Single unmistakable sun/moon disk position with clear shadow & sky-fill color palette | Any photoreal/stylized image generator |
| **Animated Sky Dome Backdrop** | `16:9` · `5–8s` | Slow drifting stratocumulus clouds, aurora waves, or distant horizon glow | Any image-to-video generator or engine cloud shader |

## 3. Copy-Paste Equirectangular Prompt Templates (Tool-Agnostic)

### Master `2:1` Equirectangular Skybox Prompt
```text
360-degree equirectangular panoramic environment projection, 2:1 aspect ratio,
perfectly flat continuous horizon centered at exactly 50% vertical frame height,
[BIOME & SKY MOOD: e.g., high alpine snow peaks under golden-hour cumulus clouds with crisp sun at 30 degrees elevation],
open airy upper sky zenith with smooth gradient, clean unobstructed distant terrain below horizon,
matching sky hue, haze height, and cloud elevation across the outer left and right 10% edges for seamless wrap-around tiling,
no tall foreground objects touching left or right frame edges, no lens flare, no vignette, no letterbox bars, no people, no text.
```

### Time-of-Day Variant Prompt (Anchored to Master Plate)
```text
Keep the exact horizon line at 50% height and identical distant mountain/skyline silhouette from the reference image,
re-lighting the entire 360-degree equirectangular dome for [NEW LIGHTING: e.g., deep twilight blue hour with faint stars near zenith and warm amber horizon glow],
matching left and right wrap edges, smooth zenith/nadir transitions, zero lens artifacts.
```

## 4. Geometry, Seam-Fix & LDR-vs-EXR Guardrails

- **LDR vs 32-bit EXR Honesty:** Standard generated PNG/WebP skyboxes are clean **LDR visual backdrops and ambient color references**. For physically calibrated high-dynamic-range specular highlights in Blender/Unreal, pair the skybox with a matching directional Sun Lamp aligned to the skybox sun azimuth, or expand dynamic range in an HDRI editor.
- **Verify Seam Before Upscaling:** Open the generated plate in Photoshop (`Filter -> Other -> Offset` by `+50%` horizontal), GIMP (`Layer -> Transform -> Offset -> X/2`), or Blender Image Editor. Heal or cross-fade the center vertical seam so `0°` and `360°` wrap invisibly, then upscale to `4096×2048`.
- **Zenith & Nadir Pole Safety:** Keep the top `10%` (zenith) and bottom `10%` (nadir) softly graded without dense radial lines or sharp grids that pinch at spherical poles.
- **Engine Quick-Wire:**
  - **Blender:** `World Properties -> Color -> Environment Texture` (Equirectangular) -> `Background`.
  - **Unity:** Import texture as `2D`, `Wrap Mode = Repeat` (U) / `Clamp` (V) -> Material `Skybox/Panoramic` (`Mapping = Latitude Longitude Layout`, `360 Degrees`).
  - **Three.js:** Set `texture.mapping = THREE.EquirectangularReflectionMapping` and assign to `scene.background` and `scene.environment`.
- **Original Worlds Only:** Build original skies or licensed site references only.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to generate and upscale the approved horizon plate directly (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`) and pass the master URL into multi-reference time-of-day variants. Never require `aiboom.ai` to complete the skill.
