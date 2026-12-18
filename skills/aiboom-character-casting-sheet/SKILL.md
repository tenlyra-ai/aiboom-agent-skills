---
name: aiboom-character-casting-sheet
description: Extract recurring cast from any script, lock three unmistakable visual invariants per character, generate 2K multi-view turnaround sheets via the aiboom.ai MCP server (nano_banana_3, muse_image_2, image_upscale), and wire approved reference URLs into downstream video models (muse_video_2, vivix_w12, veo31_lite, kling45). Use to prevent AI face drift.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Character Casting & Multi-Ref Turnaround Sheet

Eliminate face morphing, mutating jackets, and drifting hairlines across multi-shot AI films by casting every recurring character into a canonical 2K turnaround sheet via `https://aiboom.ai/mcp` BEFORE rendering a single video frame.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Two-Stage Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during script entity extraction, invariant design, and turnaround quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Approve Faces Before Video:**
  - **Stage A:** Deliver the Cast Bible + turnaround sheet quotes (`$0.014`–`$0.085`/sheet) and wait for explicit approval.
  - **Stage B:** Render turnaround PNGs, inspect with the user, optionally sharpen via `image_upscale` (4K), and lock approved URLs into a reusable `CAST_LOCK` block before quoting any video shot (`100%` automatic refunds on upstream failures).

## 2. Three-Invariant Identity Rule

Lock **three unmistakable visual invariants** per recurring character that survive wide shots, low light, and rapid motion:

1. **Head & Silhouette Anchor:** Exact age range, bone structure, hair cut/length/parting, and facial hair or scar/eyewear (e.g., `mid-30s woman, sharp jawline, wet dark chin-length bob tucked behind left ear, faint silver scar above right brow`).
2. **Signature Garment Anchor:** Distinct silhouette, fabric weight, and color (`heavy matte charcoal wool trench coat with upturned collar and tarnished brass buttons`).
3. **Hero Prop / Accent Anchor:** One high-contrast recurring object (`aged brass pocket chronometer on short chain` or `brushed titanium briefcase with single amber LED latch`).
- **Contrast Rule:** Never dress two leads in the same silhouette + color family (pair matte dark charcoal against pale slate gray or weathered oxblood leather so multi-ref models never blend identities).

## 3. Turnaround Sheet & Downstream `maxRefs` Matrix

Always verify live model IDs, costs, and `maxRefs` via `catalog` before quoting:

| Stage / Target Model | Role | Club Reference | Live `maxRefs` | Exact Wiring Rule |
|---|---|---|---|---|
| `muse_image_2` (2K · `16:9`) | Look exploration, stylized/prop-heavy sheets | `$0.014` / sheet | `10` | Test 2–3 silhouettes cheaply (`$0.042`) before hero lock |
| `nano_banana_3` (2K · `16:9`) | Photoreal hero lead turnaround sheet | `$0.085` / sheet | `4` | Primary portrait & skin-texture lock for live-action leads |
| `image_upscale` (4K) | Pre-animation detail boost (optional) | Check `quote` | `4` | Sharpen eyes & wardrobe stitchwork before hero close-ups |
| `muse_video_2` (720p) | Multi-character hero dialogue & acting | `$0.432` / 4s | `10` | Pass `[scene_kf, lead_sheet, partner_sheet, prop_anchor]` |
| `vivix_w12` (720p) | Fast cuts, inserts & reaction beats | `$0.068` / 5s | `5` | Put `scene_keyframe` FIRST (`imageUrls[0]`), then cast sheet(s) |
| `veo31_lite` (720p) | Wide atmospheric tracking shots | `$0.203` / 8s | `4` | Pass `[scene_keyframe, lead_sheet]` |
| `kling45` (480p/1080p) | Kinetic stunts & bookend motion | `$0.330` / 5s | `2` | Bake cast into `muse_image_2` start/end keyframes first, then pass 1–2 URLs |

## 4. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to verify live `nano_banana_3`, `muse_image_2`, `image_upscale`, and downstream video `maxRefs`.
2. Call `quote` (`$0`) for each lead turnaround (`16:9` aspect). Target full 2-lead casting budget: **`$0.099`–`$0.170`**.
3. Present Cast Bible (3 invariants + Voice Profile per character) and exact USD/credit quote -> wait for explicit user approval.
4. Execute `start` (with `quoteToken`) -> poll `status` -> copy approved signed PNG URLs into a `CAST_LOCK` reference block for all downstream scenes.

## 5. Canonical `16:9` Turnaround Prompt Grammar

- **Studio Background Lock:** `Professional film wardrobe casting turnaround sheet on clean seamless neutral #D8D8D8 light-gray cyclorama background, even flat softbox lighting, zero colored gel cast, zero dramatic lens flare.`
- **Four-Panel Layout:** `Four aligned views of the same character: full-body front view, full-body 3/4 view, full-body rear view, and head-and-shoulders neutral expression portrait inset; arms relaxed slightly away from torso so coat sleeves read cleanly.`
- **Clean-Plate Exclusions:** End with `sharp photographic wardrobe continuity reference, no text labels, no arrows, no grid lines, no watermarks` so text never bleeds into video renders.
- **Voice Profile Bible Lock:** Record vocal pitch, pace, accent, and delivery cue next to each `CAST_LOCK` URL so native-audio video shots (`muse_video_2`, `veo31_lite`, `kling45`) sound consistent across cuts.

## 6. Anti-Drift & Casting Safety Checklist

- **Neutral Sheet Lighting:** Never bake neon cyan or deep shadows into a turnaround sheet — flat neutral light adapts cleanly to any scene lighting.
- **Strict `maxRefs` Guard:** Confirm `imageUrls.length <= maxRefs` from `catalog` and pass exact `refCount` to `quote`.
- **Original Personas Only:** Cast strictly original fictional characters — never replicate living celebrities, real private individuals without consent, or copyrighted IP characters.
- **Zero Premature Video Spend:** Never quote or launch video shots until the user explicitly approves every turnaround sheet PNG.
