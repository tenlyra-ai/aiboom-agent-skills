---
name: aiboom-podcast-clip-visualizer
description: Turn podcast audio excerpts and static talking-head segments into retention-engineered 9:16 Shorts, Reels, and TikTok clips via the aiboom.ai MCP server using audio-driven visual metaphors, cohesive kinetic B-roll inserts via Vivix W1.2, Veo 3.1 Lite, and Kling 4.5, Meta Muse Image 2.0 palette anchors, and subtitle-safe framing. Use when a user wants podcast B-roll, audio clip visuals, or Shorts cutaways.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Podcast Clip Visualizer & B-Roll Director (`9:16`)

Upgrade audio-only or static studio podcast excerpts into high-retention `9:16` vertical Shorts, Reels, and TikTok clips via `https://aiboom.ai/mcp` — mapping spoken ideas to tactile visual metaphors on a 3–5 second visual rhythm with clean subtitle safe zones.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Spend-Safety Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while timecoding the transcript, mapping visual metaphors, and calculating quotes).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed single-use `quoteToken`) -> `status`.
- **Style-Anchor First:** Lock one visual art direction (`warm 35mm documentary grain`, `moody nocturnal noir`, or `editorial paper-craft diorama`) in a single `muse_image_2` / `nano_banana_3` style anchor BEFORE animating B-roll so all cutaways belong to the same film.

## 2. Thirty-Second Podcast Clip B-Roll Architecture (`9:16`)

Timecode every spoken hook to concrete 5s–8s visual inserts (verify live durations via `catalog`):

| Timecode Beat | Transcript Trigger | Visual Role | Recommended Route | Club Reference |
|---|---|---|---|---|
| **Style Anchor Frame** | Pre-production | Locks color palette, grain, and lens feel for all cutaways | `muse_image_2` or `nano_banana_3` | `$0.014` / live quote |
| **00:00–00:05 · Cold Metaphor Hook** | Bold claim / counter-intuitive line | Immediate physical visual interrupt matching opening phrase | `vivix_w12` (720p · 5s · `9:16`) | `$0.068` |
| **00:05–00:13 · Core Concept B-Roll** | Explanation / story setup | Atmospheric slow tracking shot illustrating speaker's mental model | `veo31_lite` (720p · 8s · `9:16`) | `$0.203` |
| **00:13–00:23 · Dual Proof Inserts** | Evidence, contrast, or turning point | Two brisk 5s cutaway metaphors alternating cleanly with speaker | `vivix_w12` (720p · 5s × 2) | `$0.136` |
| **00:23–00:30 · Payoff / Loop Closer** | Punchline or memorable takeaway | Resolved visual image that loops smoothly back to opening tone | `kling45` (`480p` draft) or `vivix_w12` | `$0.33` / `$0.068` |
| **Subtle Underscore (Optional)** | Full clip bed | Low-frequency ambient pulse mixed `-24 dB` under podcast voices | `suno-v6` (instrumental only) | `$0.081` |

## 3. Exact `aiboom` MCP Workflow

1. Ask the user for the 20–45 second transcript (with timestamps if available), show mood/aesthetic, and whether the final edit intercuts real host video or runs full-bleed B-roll over audio.
2. Call `catalog` (`$0`) to confirm live `9:16` model IDs (`muse_image_2`, `nano_banana_3`, `vivix_w12`, `veo31_lite`, `kling45`, `suno-v6`) and `maxRefs`.
3. Map each 5s–8s transcript beat to one concrete physical metaphor and call `quote` (`$0`) for the Style Anchor + B-roll clips.
4. Present the **Timecoded Metaphor Sheet + Exact Credit Total** and wait for explicit user approval.
5. Render the Style Anchor first (`start` -> `status`), pass its URL via `imageUrls` across the approved B-roll renders, poll `status`, and deliver signed MP4/MP3 URLs indexed by timecode.

## 4. Metaphor Design & Caption Safe-Zone Grammar

- **Concrete Objects Over Abstract Clichés:** Translate abstract audio ideas into grounded tactile imagery — e.g., *"compounding invisible effort"* -> `macro shot of water droplets carving a thin channel into dark basalt stone` rather than generic glowing brains or stock neon charts.
- **Subtitle Safe-Zone Framing (Critical):** Place primary visual focal action strictly inside the **upper-middle band (`top 15% to 56%`)**. Keep the **caption zone (`56% to 74%`)** darker or uncluttered so dynamic animated word captions stay effortlessly legible, and keep **bottom `24%`** + **right `16%`** clear of Shorts/Reels/TikTok controls.
- **Calm Camera Cadence:** Use slow, intentional motion (`gentle dolly-in`, `macro lock-off with drifting dust/steam`, `steady overhead top-down pan`) so B-roll reinforces spoken comprehension instead of fighting subtitles.
- **Audio Restraint:** Prompt `suno-v6` for `minimal sparse low-register ambient tension instrumental, zero vocals, no sharp snare hits, open midrange frequency space for spoken podcast voiceover`.

## 5. Continuity & Attribution Guardrails

- Reuse the Style Anchor URL across every `vivix_w12` / `veo31_lite` / `kling45` shot to prevent jarring shifts in grain, color grade, or aspect feel.
- Only repurpose podcast clips the user owns or holds explicit license to distribute; credit original guests and shows accurately.
- Never synthesize deceptive documentary-style "real news footage" for stylized conceptual metaphors.
- Any failed upstream render automatically refunds 100% of credits on `aiboom.ai`.
