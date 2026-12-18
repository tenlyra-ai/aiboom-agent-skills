---
name: aiboom-saas-launch-video
description: Direct punchy 45-second Product Hunt, X, and LinkedIn SaaS startup launch videos via the aiboom.ai MCP server combining a sharp workflow pain hook, UI-safe kinetic product keyframe reveals anchored from real screenshots via Meta Muse Image 2.0, rhythmic multi-beat pacing via Vivix W1.2 and Veo 3.1 Lite, and an upbeat Suno V6 tech soundtrack. Use when a user wants a SaaS launch film or startup promo.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom SaaS & Product Hunt Launch Video Director (`45s`)

Produce a crisp, launch-day `16:9` (or `1:1` / `9:16` social cutdown) 45-second startup promo via `https://aiboom.ai/mcp` — opening on a relatable workflow pain, revealing real UI screenshots cleanly without garbled AI text, and closing with kinetic proof and an upbeat `suno-v6` tech soundtrack.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & UI-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during narrative beat-sheet scripting, UI frame selection, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Zero Garbled-UI Rule:** Video models melt tiny dense dashboard tables if prompted from text alone. Always anchor real high-res app screenshots into clean 2K hero device/card plates via `muse_image_2` + `image_upscale` first, then apply slow linear camera motion (`5–12%` push or subtle tilt) so UI chrome stays sharp.

## 2. 45-Second Launch Film Beat Architecture

| Beat | Window | Narrative Role | Recommended Route | Club Reference |
|---|---|---|---|---|
| **01 · Workflow Pain Hook** | `00:00–00:05` (5s) | Visceral desk/tab-overload frustration in crisp natural daylight | `vivix_w12` (720p · 5s) | `$0.068` |
| **02 · Brand & Hero Reveal** | `00:05–00:13` (8s) | Clean workspace pull-in revealing main app UI on sleek laptop/glass stage | `veo31_lite` (720p · 8s + subtle click audio) | `$0.203` |
| **03 · Core Feature 1 Plate** | `00:13–00:18` (5s) | Zoomed single-widget UI card anchored from real screenshot | `muse_image_2` -> `vivix_w12` (5s) | `$0.014` + `$0.068` |
| **04 · Core Feature 2 Flow** | `00:18–00:26` (8s) | Smooth studio camera sweep across floating dark/light UI layers | `kling45` (`480p` draft -> `1080p`) | `$0.33` draft |
| **05 · Core Feature 3 / Team** | `00:26–00:34` (8s) | Founder/operator smiling as automated workflow finishes cleanly | `muse_video_2` (720p · 8s) or `veo31_lite` | `$0.203`–`$0.864` |
| **06 · Proof & Fast Recap** | `00:34–00:39` (5s) | Crisp kinetic bento visual summarizing speed/outcome metric | `nano_banana_3` -> `vivix_w12` (5s) | Live + `$0.068` |
| **07 · Logo & CTA End Slate** | `00:39–00:45` (5s) | Minimalist brand backdrop with `40%` center space for URL & tagline | `vivix_w12` (720p · 5s) | `$0.068` |
| **Upbeat Tech Soundtrack** | Full stereo track | Crisp `122 BPM` minimalist electronic pluck + percussive build | `suno-v6` (2 tracks) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Collect the startup's 1-line positioning, 3 concrete product features, brand colors (`light` or `dark` theme), and 2–4 clean public HTTPS screenshots (ideally zoomed on one hero panel each).
2. Call `catalog` (`$0`) to verify live model IDs (`muse_image_2`, `nano_banana_3`, `image_upscale`, `vivix_w12`, `veo31_lite`, `kling45`, `muse_video_2`, `suno-v6`) and `maxRefs`.
3. Call `quote` (`$0`) for Stage A (3–4 anchored UI/brand 2K plates via `muse_image_2` / `nano_banana_3`) and Stage B (7 video beats + `suno-v6` soundtrack).
4. Present the **45s Launch Beat Sheet + Exact Credit Table** and wait for explicit user approval.
5. Render and verify Stage A UI plates (`start` -> `status`) first so every button and headline matches the real product, then execute approved Stage B video renders and `suno-v6` score, delivering organized signed download URLs.

## 4. Kinetic Pacing, UI Framing & Copy Grammar

- **One Hero UI Module Per Shot:** Crop or spotlight a single clear component (command bar, chart card, canvas preview) rather than a full 1440p sidebar table — small text stays crisp on mobile feeds.
- **Controlled Camera Trajectories:** Use `slow 8% linear dolly-in on locked matte aluminum monitor`, `gentle 10-degree lateral parallax over dark slate surface`, or `clean static macro hold with soft ambient cursor/light sheen` — never chaotic 360-degree spins.
- **On-Screen Title Copy:** Keep kinetic headline overlays to **3–6 crisp words per beat** (`Stop stitching five tools.`, `Quote in two seconds.`, `Ship before lunch.`), reserving clean bottom/center margins for crisp vector titles in the final edit.
- **Soundtrack Energy (`suno-v6`):** Prompt for `clean modern SaaS product-launch instrumental, 124 BPM, crisp marimba-synth plucks, tight soft kick, clear lift at 0:13, zero vocals, bright optimistic studio mix`.

## 5. Continuity & Launch Compliance Guardrails

- Use real user-supplied UI frames and verified metrics only — never fabricate customer logos, fake G2/Product Hunt badges, or unverified compliance seals (`SOC 2`, `HIPAA`, `ISO 27001`).
- Keep color theme (dark obsidian vs. airy warm paper), desk material, and typography weight identical across Beats 02–07.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
