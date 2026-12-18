---
name: aiboom-faceless-explainer-studio
description: Produce cohesive 60-second faceless YouTube, Shorts, and TikTok educational explainers for history, science, finance, and tech via the aiboom.ai MCP server using locked chapter keyframes, narration pacing math, and live models (muse_image_2, nano_banana_3, vivix_w12, kling45, veo31_lite, image_upscale, and suno-v6) with exact pre-render credit quotes. Use when a user wants faceless explainer videos, educational storyboards, or chapter visual packs.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Faceless Educational Explainer Studio (`60s`)

Build visually unified 60-second faceless explainers (`9:16` Shorts/Reels/TikTok or `16:9` YouTube) for history, science, finance, and technology via `https://aiboom.ai/mcp` — combining locked chapter keyframes, voice-paced visual beats, and subtle documentary music without style drift between scenes.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & MCP Execution Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend during script pacing, visual bible design, and quoting).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Never spend without approval:** Present a complete chapter-by-chapter credit table first; never call `start` until the user explicitly confirms. If a `quoteToken` expires before approval, call `quote` again and reconfirm.
- **Auto-refund protection:** Any failed upstream render automatically refunds 100% of credits to the user's `aiboom.ai` balance.

## 2. 60-Second Explainer Chapter & Pacing Matrix

Target **145–165 spoken words** (~2.5 words/sec) cut across 6 visual beats so viewers see a fresh motivated frame every 5–10 seconds:

| Chapter Beat | Window | Narrative Function | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **01 · Curiosity Hook** | `0–5s` | Bold visual paradox or historical anomaly | `vivix_w12` (720p · 5s) from `muse_image_2` anchor |
| **02 · Context Plate** | `5–15s` | Map, timeline, or macro setting reveal | `kling45` (10s push-in) or 2× `vivix_w12` (5s) |
| **03 · Core Mechanism** | `15–28s` | Clean cutaway diagram or financial/tech metaphor | `nano_banana_3` still -> `vivix_w12` (5s) + `veo31_lite` (8s) |
| **04 · Turning Point** | `28–43s` | Dramatic consequence, scale shift, or case proof | `kling45` (10s–15s, start+end `muse_image_2` refs) |
| **05 · Human / Present Link** | `43–55s` | Modern-day impact or recurring narrator figure | `muse_video_2` (4s–8s, multi-ref) or `veo31_lite` (8s) |
| **06 · Loop-Back Payoff** | `55–60s` | Mirror visual of Beat 01 for seamless replay | `vivix_w12` (5s) anchored to Beat 01 keyframe |
| **4K Detail & Music Bed** | Full `60s` | Sharp map/chart pan + voice-friendly score | `image_upscale` (charts/maps) + `suno-v6` (2 stereo beds) |

## 3. Exact `aiboom` MCP Workflow

1. Draft the 6-beat narration script (word counts timed to each chapter) and define **one Style Bible** (e.g., warm editorial gouache diorama, dark archival parchment & ink, or precision matte 3D cutaway).
2. Call `catalog` (`$0`) to verify live model IDs, durations, aspect ratios (`9:16` / `16:9`), and `maxRefs`.
3. Call `quote` (`$0`) for the master Style Anchor keyframe (`muse_image_2`), chapter stills (`nano_banana_3` for crisp labels/years), animated beats, optional `image_upscale`, and `suno-v6` underscore.
4. Present the **60s Explainer Shot & Credit Table** and STOP for explicit user approval.
5. Render chapter keyframes first (`start` -> `status`), verify dates/spelling and style cohesion with the user, then animate each beat by passing the locked keyframe URLs in `imageUrls` and run `suno-v6` in parallel.

## 4. Visual Cohesion & Prompting Rules

- **One Locked Art Direction:** Pass the Beat 01 `muse_image_2` URL as a style reference into subsequent chapter keyframes so history, science, and finance visuals never jump between cartoon and photoreal CGI.
- **Narration-First Audio:** Prompt `suno-v6` for `minimalist documentary pulse, warm muted cello and soft marimba, sparse midrange leaving clean headroom for voiceover, no vocals`.
- **Caption Safe Zones:** Keep bottom `26%` (`9:16`) or lower-third `18%` (`16:9`) uncluttered for synced bold captions and source attributions.
- **Legible Data & Years:** Limit on-screen still text to 1–4 words (`1929 CRASH`, `2.7 KELVIN`); inspect every `nano_banana_3` still before paying for video motion.

## 5. Continuity, Budget & Safety Guardrails

- Validate factual dates, numbers, and scientific claims with the user before baking text into keyframes.
- Never present synthetic historical recreations as genuine archival footage; label illustrations honestly when needed.
- Respect copyright: generate original illustrations and diagrams only — no watermarked stock frames, trademarked news chyrons, or living-celebrity impersonation.
- Keep credentials out of prompts: authenticate solely via OAuth 2.1 PKCE or `AIBOOM_MCP_TOKEN`, and rely on `aiboom.ai`'s 100% auto-refund on failed upstream jobs.
