---
name: aiboom-course-lesson-visuals
description: Create cohesive online course, bootcamp, and cohort visual packs via the aiboom.ai MCP server—including clean chapter title plates, visual metaphor diagrams, 5-second micro-demo clips, and module audio stings using live models (nano_banana_3, muse_image_2, vivix_w12, veo31_lite, muse_video_2, kling45, image_upscale, and suno-v6) with pre-render credit quotes. Use when a user wants lesson graphics, LMS thumbnails, or course video B-roll.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Course & Cohort Lesson Visuals

Design clean, consistent instructional assets for online courses, cohort bootcamps, and video lectures via `https://aiboom.ai/mcp` — producing unified chapter title plates, conceptual metaphor diagrams, and 5-second micro-demo clips that fit seamlessly into slides, LMS portals, and picture-in-picture instructor layouts.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Instructional Review Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while mapping module outline, color system, and visual metaphors).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Two-Stage Sign-Off:** Always inspect title spelling and diagram accuracy on cheap stills BEFORE spending credits on motion clips or 4K upscales.
- **Zero Risk on Failures:** Failed upstream jobs automatically refund 100% of credits on `aiboom.ai`.

## 2. Course Module Deliverable Matrix (`16:9` LMS Standard)

| Lesson Asset | Spec | Instructional Purpose | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Chapter Title Plate** | `16:9` still | Module header & LMS lesson thumbnail with clean title | `nano_banana_3` (crisp typography + brand accents) |
| **Visual Metaphor Diagram** | `16:9` still | Simplify abstract frameworks (flywheel, funnel, stack) | `muse_image_2` (multi-ref style lock) / `nano_banana_3` |
| **5s Micro-Demo Loop** | `720p · 5s` | Subtle physical desk demo or animated concept state | `vivix_w12` (lowest-cost lesson cutaway) |
| **Applied Scenario Clip** | `720p · 8s` | Real-world workplace/learner context with subtle foley | `veo31_lite` (8s + audio) or `muse_video_2` (multi-ref) |
| **Continuous Process Glide** | `10s · 1080p` | Smooth step-A to step-B visual transition | `kling45` (start+end keyframe lock) |
| **Slide / Workbook 4K Export** | `4K PNG` | Razor-sharp diagram for Keynote, Figma, or PDF guides | `image_upscale` on approved still |
| **Module Bumper Sting** | Stereo track | Crisp 10–15s intro/outro cue reused across all lessons | `suno-v6` (2 stereo versions per run) |

## 3. Exact `aiboom` MCP Workflow

1. Capture the course visual identity: 1 neutral backdrop (`warm paper`, `matte slate`, or `soft studio off-white`), 2 brand accent colors, and instructor camera corner (`bottom-right` or `bottom-left`).
2. Call `catalog` (`$0`) to verify live model IDs, `16:9` availability, durations, and `maxRefs`.
3. Call `quote` (`$0`) for the Lesson 1 master style plate, metaphor diagram(s), 5s micro-demo(s), optional `image_upscale`, and one shared `suno-v6` course sting.
4. Present the **Lesson Asset & Credit Budget Table** and wait for explicit human approval.
5. Render Lesson 1's plate and diagram first (`start` -> `status`), verify typography and visual clarity with the user, then reuse that master plate URL in `imageUrls` across remaining lesson assets for cohort-wide visual consistency.

## 4. Instructional Design & Prompting Rules

- **Instructor PiP Safe Zone:** Keep the bottom-right `22% × 28%` corner (or user-specified corner) completely calm and free of key labels so the instructor webcam never covers diagram elements.
- **Cognitive Load Discipline:** One clear visual idea per frame — matte paper or minimalist isometric studio craft, crisp directional daylight, generous `35–40%` negative space for slide bullet overlays.
- **Short Title Text Only:** Keep text baked into `nano_banana_3` plates under **5 words** (`MODULE 02: PRICING`, `THE RETENTION LOOP`); place dense paragraphs in the slide deck editor instead.
- **Calm Motion:** For `vivix_w12` micro-demos, use `steady locked tripod, gentle subtle motion, zero camera shake` so learners absorb information without visual fatigue.

## 5. Continuity, Licensing & Safety Guardrails

- Reuse one `suno-v6` bumper stem and one `muse_image_2` style anchor across the entire 6–12 lesson curriculum to keep production costs lean and cohesive.
- Never copy proprietary textbook diagrams, trademarked software UI screenshots without permission, or unlicensed stock illustrations.
- Authenticate strictly through OAuth 2.1 PKCE or local `AIBOOM_MCP_TOKEN`; never paste credentials into prompts or LMS scripts.
