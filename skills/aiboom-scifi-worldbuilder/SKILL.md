---
name: aiboom-scifi-worldbuilder
description: Design and render grounded hard-sci-fi worlds via the aiboom.ai MCP server featuring industrial megastructure scale cues, tactile weathered surfaces, diegetic HUD/cockpit optics, and atmospheric sci-fi soundscapes (muse_image_2, nano_banana_3, image_upscale, veo31_lite, vivix_w12, kling45, muse_video_2, suno-v6). Use for sci-fi films and worldbuilding.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Grounded Hard-Sci-Fi Worldbuilder

Design and film believable "used-future" hard-sci-fi worlds (`16:9` widescreen cinema or `9:16` concept reels) via `https://aiboom.ai/mcp` — replacing glossy neon clichés with brutalist megastructure scale, weathered engineering, legible diegetic HUD optics, and tactile industrial acoustics.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during world-bible design, material palette locking, and shot quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **World-Bible Plates First:** Lock architectural materials, typography, and crew wardrobe on `$0.014–$0.085` stills BEFORE animating wide megastructure or hero cockpit scenes (`100%` automatic refunds on upstream failures).

## 2. Grounded Hard-Sci-Fi Shot & Scale Matrix

Every shot must prove physical engineering and believable human scale (verify live model IDs, durations, and `maxRefs` via `catalog`):

| Sci-Fi Shot Role | Lens & Scale Anchor | Material & Lighting Signature | Recommended `aiboom` Route | Club Reference |
|---|---|---|---|---|
| **Megastructure Establish** | `EWS 24mm` anamorphic; tiny 2m tech/rover + 3 atmospheric haze layers | Weathered matte titanium, rust streaks, caution stencils, overcast sun | `muse_image_2` (+ `image_upscale`) -> `veo31_lite` (`8s`) | `$0.014` + `$0.203` |
| **Industrial Interior** | `MS 35mm` eye-level; layered hydraulic conduits in foreground blur | Chipped bulkhead paint, oil patina, warm sodium worklamps vs cool gauge glow | `muse_image_2` -> `vivix_w12` (`5s`) / `veo31_lite` (`8s`) | `$0.068`–`$0.203` |
| **Diegetic HUD / Visor** | `MCU / Macro 50mm` through micro-scratched polycarbonate glass | Crisp amber/cyan vector numerals (`ALT 1420M`, `O2 64%`), subtle eye reflection | `muse_image_2` (HUD lock) -> `muse_video_2` (`4s`) / `vivix_w12` | `$0.014` + video |
| **Crew Cockpit Acting** | `CU / OTS 65mm` shallow DoF; helmet interior rim-light on real skin | Worn mission patches, rubber seal condensation, natural breath fog | `nano_banana_3` -> `muse_video_2` (`8s` + comms audio) | `$0.085` + `$0.864` |
| **Vehicle / Zero-G Kinetics** | `35mm` tracking; cold-gas thruster puff & heavy inertial drift | Hard directional solar key + deep vacuum shadow (zero ambient space fog) | `kling45` (`480p` draft -> `1080p` winner) | `$0.330` / 5s |
| **Atmospheric Soundscape** | Deep analog synth swell, low sub-reactor hum, restrained choral/brass texture | Spacious cinematic mix with clean low-mid room for radio comms | `suno-v6` (2 stereo stems) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow (World-Bible First)

1. Call `catalog` (`$0`) to verify live `16:9` / `9:16` specs, `480p`/`720p`/`1080p` tiers, and `maxRefs`.
2. **Stage A (World Bible & Typography Plates):** Quote 3–4 world plates (`muse_image_2` `$0.014` each: megastructure exterior, industrial corridor, readable cockpit HUD console) + crew turnaround (`nano_banana_3` `$0.085`). Optionally run `image_upscale` (4K) on the hero megastructure plate so distant gantry details stay razor-sharp -> wait for approval -> render.
3. **Stage B (Scale & Vehicle Motion):** Quote `veo31_lite` (`8s` colossal tracking reveals) and `vivix_w12` (`5s`) / `kling45` (`480p` draft) anchored to Stage A URLs -> approve -> render (`start` -> `status`).
4. **Stage C (Crew Dialogue + Soundscape):** Quote `muse_video_2` (`4s`/`8s`, combining crew turnaround + cockpit HUD keyframe refs) + `suno-v6` analog sci-fi soundscape -> approve -> render & poll `status`.

## 4. Hard-Sci-Fi "Used-Future" Prompt Grammar

1. **Mandatory Scale Anchor:** Never prompt "giant spaceship" alone — place a concrete human ruler in frame (`a solitary 2-meter technician in dusty ochre thermal suit crossing a 400-meter floodlit orbital drydock gantry, atmospheric dust haze separating three massive structural planes`).
2. **Tactile Wear-and-Tear:** Replace "futuristic sleek chrome" with physical wear (`scratched matte ceramic plating, chipped yellow hazard striping, carbon scorch marks around thruster nozzles, recessed bolt seams — zero gratuitous glowing neon circuit lines`).
3. **Legible Diegetic Optics:** Lock short real telemetry strings (`DOCK 04`, `PRESSURE 1.02`, `O2 64%`) on `muse_image_2` first; describe faint amber glass reflection on scratched visor lenses.
4. **Grounded Industrial Acoustics:** Prompt authentic engineering foley (`low reactor rumble, pressurized airlock hiss, muffled helmet comms crackle, heavy magnetic boot clanks — zero arcade laser sounds, zero background music`).

## 5. Anti-Drift & Worldbuilding Safety Checklist

- **Unified Material & Color Grammar:** Hold one consistent world palette across every shot (e.g., oxidized ochre dust + brutalist slate + amber telemetry) so cuts belong to one universe.
- **Credible Physical Laws:** Keep gravity and atmosphere consistent (heavy ballistic dust fall on airless moons, zero billowing flame smoke in vacuum, sluggish inertia on massive hulls).
- **Original Sci-Fi IP Only:** Design strictly original vessels, insignia, armor silhouettes, and worlds — never clone copyrighted franchises or studio trademarks; keep `imageUrls.length <= maxRefs`.
