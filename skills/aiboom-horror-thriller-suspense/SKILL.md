---
name: aiboom-horror-thriller-suspense
description: Direct atmospheric psychological horror and suspense thriller scenes via the aiboom.ai MCP server using practical low-key chiaroscuro lighting, agonizing slow tension holds, negative-space framing, and eerie room-tone acoustics with zero gore or policy violations (muse_image_2, nano_banana_3, veo31_lite, muse_video_2, vivix_w12, kling45, suno-v6).
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Psychological Horror & Suspense Thriller Director

Direct cinema-grade psychological dread and slow-burn suspense (`16:9` widescreen or `9:16` thriller shorts) via `https://aiboom.ai/mcp` — harnessing practical low-key shadows, negative-space composition, and unsettling room-tone acoustics with **zero gore or safety violations**.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while designing shadow layouts, tension beats, and acoustic cues).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Shadow-Exposure Lock First:** AI video models tend to auto-brighten dark scenes into flat gray haze unless anchored. Always lock true low-key exposure on a `$0.014` `muse_image_2` still BEFORE quoting video shots (`100%` automatic refunds on upstream failures).

## 2. Five Psychological Suspense Mechanics & Model Routing

Build dread through architecture, shadows, and held timing — not monsters or gore (verify live IDs, durations, and `maxRefs` via `catalog`):

| Suspense Mechanic | Framing & Camera Restraint | Motivated Practical Darkness | Recommended `aiboom` Route | Club Reference |
|---|---|---|---|---|
| **Negative-Space Dread** | Wide `24mm` locked tripod; subject in lower-left 20%, dark doorway filling right 50% | Single bare hallway bulb (`2700K`), 80% unlit shadow falloff | `muse_image_2` -> `veo31_lite` (`8s`) | `$0.014` + `$0.203` |
| **The Imperceptible Creep** | Tight `85mm` shallow DoF; glacially slow `0.15 m/s` forward dolly-in | Cold flickering fluorescent tube (`5600K`) carving half the face | `muse_video_2` (`8s` + breathing) | `$0.864` |
| **Peripheral Anomaly** | Locked static `OTS` looking down empty rain-streaked corridor | Dim moonlit window shaft; faint shadow shifts once deep in soft blur | `vivix_w12` (`5s` subtle background cue) | `$0.068` |
| **Practical Light Failure** | `50mm` close-up lit solely by handheld flashlight beam or match flame | Hard chiaroscuro key flickers/dims at `t = 2.0s` without harsh strobing | `kling45` (`480p` draft) or `muse_video_2` (`4s`) | `$0.330` / `$0.432` |
| **Eerie Acoustic Bed** | Minimalist bowed-metal drone, sub-bass room pulse, distant clock tick | Stark dynamic silence gaps; zero cheesy orchestral screech clichés | `suno-v6` (2 stereo tension stems) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to verify live low-light video models, allowed durations, and `maxRefs`.
2. **Stage A (Chiaroscuro Keyframes & Cast):** Quote lead sheet (`nano_banana_3` `$0.085`, neutral light) + dark architectural keyframe plates (`muse_image_2` `$0.014` each, optional `image_upscale` 4K for fine shadow grain) -> wait for approval -> render -> verify shadow roll-off is crisp dark cinema, not crushed black or muddy gray.
3. **Stage B (Slow Holds & Environmental Inserts):** Quote `veo31_lite` (`8s` unsettling static/creeping wides) and `vivix_w12` (`5s` physical inserts: slowly turning brass doorknob, draft lifting sheer curtain, water drip) passing Stage A dark keyframe as `imageUrls[0]` -> approve -> render.
4. **Stage C (Hero Micro-Dread + Soundscape):** Quote `muse_video_2` (`4s`/`8s` quiet reaction or whispered line) + `suno-v6` ambient suspense drone -> approve -> render & poll `status`.

## 4. Psychological Suspense Prompt Grammar

1. **Single Motivated Practical Light:** Name the exact low-watt fixture (`sole 40W tungsten lamp casting elongated slat shadows through venetian blinds`, `narrow flashlight beam slicing attic dust`) — forbid vague "dark scary lighting."
2. **Glacial Restraint:** Pair ONE minimal camera move (`locked static tripod` or `barely perceptible slow forward creep`) with ONE tiny physical anomaly (distant door ajar by three inches, breath cloud freezing, eyes sliding slowly off-axis).
3. **Unseen Threat Rule:** Imply an off-screen presence through light interruption, frosted-glass silhouette, or character stillness — never prompt rubbery CGI monsters.
4. **Hyper-Dry Room-Tone Acoustics:** Specify concrete quiet foley (`audible fluorescent ballast hum, single wooden floorboard settle, quiet shallow breath, abrupt dead silence — zero jump-scare screeches, zero background music`).

## 5. Safety, Policy Compliance & Anti-Drift Checklist

- **Strict Zero-Gore Policy:** Zero blood, mutilation, graphic violence, torture, self-harm, or grotesque body horror — suspense must come purely from shadow, timing, mystery, and sound.
- **Photosensitivity Hygiene:** Avoid rapid full-screen strobe flashes; use slow dimming, single lamp flicker, or clean shadow cuts instead.
- **Anti-Brightening Anchor:** Always bind the approved dark `$0.014` `muse_image_2` plate as `imageUrls[0]` so exposure never lifts mid-clip.
- **Original Suspense IP Only:** Strictly original characters, settings, and mysteries; confirm `imageUrls.length <= maxRefs`.
