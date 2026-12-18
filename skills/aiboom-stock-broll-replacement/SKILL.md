---
name: aiboom-stock-broll-replacement
description: Generate bespoke, brand-matched B-roll clips on demand via the aiboom.ai MCP server to replace generic stock footage—matching your A-roll's exact camera focal length, lighting color temperature, film grain, and wardrobe palette using live models (muse_image_2, vivix_w12, veo31_lite, kling45, muse_video_2, nano_banana_3, image_upscale, and suno-v6) with exact pre-render credit quotes. Use when a user wants custom B-roll cutaways or stock-free edit fills.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Bespoke Brand-Matched B-Roll Replacement

Eliminate jarring, cliché stock clips from interviews, documentaries, YouTube essays, and SaaS promos via `https://aiboom.ai/mcp` — generating custom B-roll on demand that matches your A-roll's exact lens focal length, Kelvin lighting temperature, contrast curve, and brand wardrobe palette.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Optical-Match Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while auditing A-roll visual DNA, listing edit gaps, and quoting shots).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Style-Reference First:** Request 1–2 real A-roll frame grabs (`https://` PNG/JPG) before quoting video so every B-roll clip inherits the exact grade, grain, and color temperature of the main edit.
- **100% Auto-Refund:** Any failed upstream render automatically refunds credits on `aiboom.ai`.

## 2. A-Roll Gap-to-B-Roll Replacement Matrix

| Timeline Gap / Cutaway Need | Duration | Optical Role | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Style-Matched Keyframe Lock** | Still | Lock A-roll Kelvin temp, grain & brand wardrobe tones | `muse_image_2` (passing 1–3 A-roll stills in `imageUrls`) |
| **Hands / Desk / Object Macro** | `5s` | Typing, sketching, coffee pour, hardware detail insert | `vivix_w12` (`720p · 5s`, fastest wholesale cutaway) |
| **Ambient Workspace / Street** | `8s` | Candid documentary environment with real room tone | `veo31_lite` (`720p · 8s` + natural ambient foley) |
| **Smooth Tracking / Establishing** | `10s` | Exterior architecture dolly, sunlit corridor, slow pan | `kling45` (`480p` check -> `1080p` master, start+end refs) |
| **Recurring Person Cutaway** | `4s–8s` | Same host/founder working silently off-camera | `muse_video_2` (anchored to A-roll frames, up to 10 refs) |
| **Crisp Signage / Screen Insert** | Still -> `5s` | Clean whiteboards, street signs, or architectural plaques | `nano_banana_3` (+ optional `image_upscale`) -> `vivix_w12` |
| **Subtle Room / Documentary Bed** | Stereo track | Optional cohesive underscore tying edit gaps together | `suno-v6` (2 stereo instrumental mixes) |

## 3. Exact `aiboom` MCP Workflow

1. Run an **Optical DNA Audit** from the user's A-roll frame URL (or edit notes): record focal length (`35mm` / `50mm` / `85mm`), lighting temperature (`3200K warm tungsten`, `5600K soft overcast`, `4300K mixed studio`), camera mount (`tripod`, `slow slider`, `gentle handheld`), and 2–3 muted wardrobe/brand colors.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratios (`16:9` / `9:16`), durations, and `maxRefs`.
3. Call `quote` (`$0`) for the style-matched reference stills (`muse_image_2`) and the itemized B-roll shot list (`vivix_w12` / `veo31_lite` / `kling45`).
4. Present the **Timecode Gap -> B-Roll Shot & Credit Table** and wait for explicit approval.
5. Render style-anchored stills first (`start` -> `status`) to confirm color match against A-roll, then animate approved frames with `imageUrls` and deliver signed MP4 links mapped cleanly to each timeline marker.

## 4. Anti-Stock-Cliché Prompting Rules

- **Ban Generic Stock Tropes:** Never generate forced eye contact, cheesy thumbs-up handshakes, glowing blue floating holograms, or blinding white empty offices.
- **Candid Observational Camera:** Include `candid documentary observation, subject absorbed in natural task with zero eye contact toward lens, shallow natural depth of field, matched film grain and shadow density` so clips cut invisibly beneath voiceover.
- **Match Color Temperature Explicitly:** Specify exact light warmth (`5600K overcast north window key with cool soft shadow fill` or `3200K warm desk lamp practical against dim slate wall`) matching the A-roll audit.
- **Edit Handles:** Keep camera motion steady from frame 1 through the final second (`continuous slow slider push-in from start to end`) so editors have clean trim handles at both ends.

## 5. Continuity & Licensing Guardrails

- Generate 100% original bespoke scenes — never recreate watermarked stock-agency shots, copyrighted news broadcasts, or unconsented public bystanders' identifiable faces.
- When depicting branded hardware, offices, or team members, anchor strictly from user-supplied HTTPS reference frames.
- Authenticate strictly via OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never embed credentials inside NLE scripts or shot lists.
