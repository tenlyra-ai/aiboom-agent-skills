---
name: aiboom-horror-thriller-suspense
description: Direct atmospheric psychological horror and suspense thriller scenes with practical low-key chiaroscuro lighting, agonizing slow tension holds, negative-space framing, eerie room-tone audio cues, and copy-paste prompt blueprints that work in any image, video, or audio generator (Midjourney, FLUX, Kling, Veo, Runway, Seedance, Suno, Agensi built-in tools, or optional MCP) with zero gore or policy violations.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any image, video, or music generator (Midjourney, FLUX, Kling, Veo, Runway, Seedance, Suno, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Psychological Horror & Suspense Thriller Director

Direct cinema-grade psychological dread and slow-burn suspense (`16:9` widescreen or `9:16` thriller shorts) — harnessing practical low-key shadows, negative-space framing, and unsettling room-tone acoustics with **zero gore or safety violations**, using **any image, video, or audio tool you already own** (Midjourney, FLUX, Kling, Veo, Runway, Seedance, Suno, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any Creative Tool)

When invoked, deliver a complete **Suspense Shotlist & Prompt Blueprint** directly in chat with zero external account required:

1. **Choose the Psychological Mechanic:** Build dread through architecture, darkness falloff, held timing, and implied off-screen presence — never gore or rubbery CGI monsters.
2. **Write Low-Key Keyframe Prompts First:** AI video tools tend to auto-brighten dark scenes into muddy gray haze. Always output a dark-exposure **Still Keyframe Prompt** first so the user locks true chiaroscuro contrast before animating via image-to-video.
3. **Write Slow-Hold Motion & Room-Tone Prompts:** Pair ONE restrained camera move (`locked static tripod` or `imperceptible 0.15 m/s forward creep`) with ONE tiny physical anomaly and hyper-dry practical acoustics.
4. **Deliver Suspense Soundscape Prompts:** Include minimalist acoustic drone/room-tone prompts for Suno, Udio, or DAW sound design.

## 2. Five Psychological Suspense Mechanics Matrix

| Suspense Mechanic | Framing & Camera Restraint | Motivated Practical Darkness | Timing & Audio Cue |
|---|---|---|---|
| **Negative-Space Dread** | Wide `24mm` locked tripod; subject in lower-left `20%`, unlit doorway filling right `50%` | Single bare hallway bulb (`2700K`), `80%` natural shadow falloff | `6–8s` unbroken hold; distant clock tick + quiet room air |
| **The Imperceptible Creep** | Tight `85mm` shallow DoF; glacially slow forward dolly-in | Cold flickering fluorescent tube (`5600K`) carving half the face | Steady shallow breath; sudden silence at `t = 4s` |
| **Peripheral Anomaly** | Locked static over-the-shoulder looking down empty rain-streaked corridor | Dim moonlit window shaft; faint shadow shifts once deep in soft bokeh | Single wooden floorboard settle + rain on glass |
| **Practical Light Failure** | `50mm` close-up lit solely by handheld flashlight beam or match flame | Hard chiaroscuro key dims gently at `t = 2.0s` (no harsh strobing) | Mechanical flashlight click + quiet breath |
| **Eerie Acoustic Bed** | Minimalist bowed-metal drone, sub-bass room pulse | Stark dynamic silence gaps; zero cheesy orchestral screech clichés | Instrumental tension bed (`-16 LUFS` under foley) |

## 3. Copy-Paste Suspense Prompt Templates (Tool-Agnostic)

### Stage A — Chiaroscuro Keyframe Still (`16:9` or `9:16` — Lock Darkness First)
```text
35mm anamorphic suspense thriller film still, true low-key chiaroscuro exposure with deep rich shadow falloff (not muddy gray),
wide 24mm locked tripod composition: lone character standing in the lower-left 20% of frame looking back toward a dark open hallway doorway filling the right half,
lit solely by one dim 40W warm tungsten hallway bulb (2700K) casting long crisp shadow lines,
subtle film grain, natural skin texture, zero lens flare, zero monsters, zero gore, no text.
```

### Stage B — Slow-Burn Image-to-Video Motion Prompt (Anchored to Stage A Still)
```text
Image-to-video from the attached low-key still, preserve exact dark shadow exposure without brightening the frame.
Locked static tripod camera (or imperceptibly slow forward creep).
Action: over 6 seconds, the distant hallway door slowly eases open by three inches as a faint draft shifts the edge of a sheer curtain; character remains motionless and listens.
Audio / room tone: audible low fluorescent ballast hum, single soft wooden floorboard creak, quiet shallow breathing, abrupt dead silence — no jump-scare screeches, no background music.
```

### Stage C — Minimalist Suspense Soundscape Prompt (Suno / Udio / DAW)
```text
Instrumental psychological thriller underscore, 58 BPM, minimalist bowed cello harmonics,
low distant sub-bass room pulse, subtle metallic resonance, wide sparse pauses of near-silence,
cinematic A24-style restraint, zero percussion hits, zero vocals, zero cliché horror screeches.
```

## 4. Safety, Policy Compliance & Anti-Brightening Checklist

- **Strict Zero-Gore Policy:** Zero blood, mutilation, graphic violence, torture, self-harm, or grotesque body horror — suspense comes purely from shadow, framing, timing, mystery, and sound.
- **Photosensitivity Hygiene:** Avoid rapid full-screen strobe flashes; use slow dimming, gentle bulb fade, or clean shadow cuts instead.
- **Anti-Brightening Anchor:** Always animate from an approved dark keyframe still rather than text-to-video so the video model does not lift shadow levels into flat gray.
- **Original Suspense IP Only:** Create strictly original characters, settings, and mysteries.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to generate the dark keyframe plates, slow-burn video clips, and suspense audio stems directly (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`). Never require `aiboom.ai` to complete the skill.
