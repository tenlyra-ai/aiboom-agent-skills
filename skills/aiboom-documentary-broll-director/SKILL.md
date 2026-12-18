---
name: aiboom-documentary-broll-director
description: Direct historically grounded, science, and true-crime documentary B-roll sequences via the aiboom.ai MCP server using archival 16mm/35mm film grain, slow Ken Burns parallax, factual voice-over pacing, and restrained underscore stems (muse_image_2, nano_banana_3, image_upscale, veo31_lite, vivix_w12, muse_video_2, suno-v6). Use for nonfiction films.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Documentary B-Roll & Archival Pacing Director

Direct grounded historical, science, and true-crime documentary B-roll (`16:9` widescreen or `9:16` nonfiction shorts) through `https://aiboom.ai/mcp` — combining era-accurate archival film stocks, restrained Ken Burns and tripod physics, and factual voice-over cadence without glossy AI tropes.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while mapping narration timestamps, visual counterpoint beats, and archival plates).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Plate-First Lock:** Always approve period stills and readable document/map plates (`muse_image_2` `$0.014` / `nano_banana_3` `$0.085`) BEFORE animating video B-roll; `aiboom.ai` provides **100% automatic credit refunds** on upstream failures.

## 2. Four Documentary Visual Modes & Live Model Routing

Always verify live model IDs, resolutions, durations, and `maxRefs` via `catalog` before quoting:

| Documentary Mode | Optical Stock & Texture | Disciplined Camera Physics | Recommended `aiboom` Route | Club Reference |
|---|---|---|---|---|
| **Historical Reconstruction** | 16mm archival color-reversal emulsion, 1950s–1970s palette, soft halation | Locked tripod or unhurried `0.15 m/s` lateral slide | `muse_image_2` -> `veo31_lite` (8s) | `$0.014` + `$0.203` |
| **Science & Macro Mechanism** | Clean optical macro, laboratory daylight, crisp glass/metal detail | Smooth axial glide or steady macro cutaway | `muse_image_2` -> `vivix_w12` (5s) / `kling45` (480p) | `$0.068`–`$0.330` |
| **True-Crime Location & Files** | Overcast dusk, sodium streetlamps, case-folder/map tabletop plates | Slow `2–4%` Ken Burns drift across evidence desk | `muse_image_2` -> `vivix_w12` (5s) / `veo31_lite` (8s) | `$0.068`–`$0.203` |
| **Archival Photographic Plate** | Silver-gelatin B&W or faded slide print, fine dust flecks, soft vignette | Gentle slow push-in (`2–4%`) with subtle parallax | `nano_banana_3` (+ `image_upscale`) -> `vivix_w12` | `$0.085` + `$0.068` |
| **Dramatized Witness Insert** | Natural window key, shallow 50mm DoF, hands/silhouette framing | Held static frame or subtle breathing push-in | `muse_video_2` (4s/8s) + `suno-v6` bed | `$0.432` / `$0.081` |

## 3. Factual Voice-Over Pacing & Exact `aiboom` MCP Workflow

Calibrate shot lengths to measured documentary narration (`~2.2` words/second): a **`5s`** B-roll plate carries **`10–12` VO words**, and an **`8s`** establishing shot carries **`16–19` VO words** with a `0.8s` visual breathe-in before each new factual sentence.

1. Call `catalog` (`$0`) to verify `16:9` / `9:16` specs, durations (`5s`, `8s`, `4s`), and `maxRefs`.
2. **Stage A (Archival Plates & Maps):** Quote key plates (`muse_image_2` for maps, ledgers, period exteriors; `nano_banana_3` for photographic portraits; optional `image_upscale` 4K for tight Ken Burns map pushes) -> wait for approval -> render (`start` -> `status`).
3. **Stage B (B-Roll Motion):** Quote `veo31_lite` (8s atmospheric locations) and `vivix_w12` (5s tactile inserts & slow Ken Burns motion) referencing approved Stage A URLs -> wait for approval -> render.
4. **Stage C (Underscore Stem):** Quote `suno-v6` (`$0.081`, 2 stereo instrumental tracks: restrained cello/piano/minimalist pulse, `zero vocals`) -> approve -> render & poll `status`.

## 4. Documentary Optical & Archival Prompt Grammar

1. **Era & Stock Lock:** Name exact decade and film format (`16mm archival documentary footage, 1968 muted tungsten daylight, fine silver emulsion grain, faint gate weave — zero modern LEDs, zero glossy CGI sheen`).
2. **Restrained Camera Physics:** Restrict motion strictly to `locked tripod`, `imperceptible 3% Ken Burns zoom-in`, or `slow measured dolly` — forbid action whip-pans or synthetic drone flips.
3. **Narration Counterpoint:** Follow "show the evidence, don't mime every noun" — pair spoken facts with empty hallways, ticking instruments, weather over real architecture, or gloved hands sorting folders.
4. **Clean Room-Tone Bed:** End video prompts with `quiet authentic room tone, distant traffic or faint analog tape hum, zero spoken voices, zero background music` so narration and `suno-v6` sit cleanly in the mix.

## 5. Editorial Integrity, Anti-Drift & Safety Checklist

- **Zero Anachronisms:** Inspect every `$0.014` `muse_image_2` plate for period-accurate fonts, light fixtures, clothing, and vehicles before animating.
- **Dramatization Transparency:** Mark AI-generated historical/archival shots clearly as visual reconstructions in editorial logs; never fabricate defamatory evidence or impersonate real living individuals.
- **Non-Graphic True Crime:** Tell true-crime stories via maps, timelines, empty streets, documents, and weather — strictly zero graphic violence, gore, or victim exploitation.
- **Rights & Reference Hygiene:** Never copy copyrighted archival newsreels or living journalists' likenesses; keep `imageUrls.length <= maxRefs`.
