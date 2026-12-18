---
name: aiboom-hook-cliffhanger-doctor
description: Diagnose and rewrite flat short-film, Reels, Shorts, and vertical micro-drama openings into scroll-stopping 3-second visual hooks and irreversible cliffhangers at $0 generation spend before quoting renders via the aiboom.ai MCP server (vivix_w12, muse_video_2, kling45, veo31_lite). Use when scripts drag, lose viewers in seconds 0-3, or end softly.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom 3-Second Hook & Cliffhanger Retention Doctor

Diagnose and rewrite flat openings, expository dialogue, and soft endings BEFORE spending a single credit on video rendering. Built for `9:16` vertical micro-dramas, Shorts, Reels, and 30–60s thriller shorts routed through `https://aiboom.ai/mcp`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Zero-Cost Triage Gate

- **Default Phase:** `plan-only` (**`$0` generation spend**). Iterate scripts, pacing, and hook rewrites in text before quoting a single frame.
- **Mandatory MCP Order (only if user promotes to render):** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Hard Guardrail:** NEVER call `start` during a hook audit. Present the rewritten variants and optional read-only `quote` table, wait for explicit approval, and rely on `aiboom.ai` **100% automatic credit refunds** if an upstream render fails.

## 2. Five Retention Killers (Audit Seconds `0.0–3.0`)

Score every incoming script against these five drop-off traps before rewriting:

1. **Backstory Throat-Clearing:** Openings that begin with "Three years ago...", waking up, or silent landscapes without conflict. Enter *in media res* two seconds before impact.
2. **Invisible Stakes:** Frames 1–72 (at 24fps) fail to show who holds power and what can be lost. Place a physical contradiction in frame zero (wedding ring dropped in rain, handcuff key slipped into coffee).
3. **Passive Camera Opening:** Static wide shot with unreadable tiny faces. Open on an `ECU` insert or kinetic macro moving straight into the lead's eyes.
4. **Overwritten Dialogue:** Opening line explains what the frame already shows. Trim strictly to subtext (`<= 9` English words / `<= 14` CJK chars / `<= 7` Russian words).
5. **Polite Ending:** Scene resolves emotionally or lets characters exit cleanly. Cut `0.5s` AFTER a new irreversible fact enters the frame.

## 3. Three Hook Archetypes & Live Model Routing

Always deliver three distinct hook rewrites so the creator chooses tone before quoting renders (always verify live model IDs, durations, and `maxRefs` via `catalog`):

| Archetype | Opening Frame (`0.0s–1.5s`) | Interrupt Trigger (`1.5s–3.0s`) | Recommended `aiboom` Route | Club Reference |
|---|---|---|---|---|
| **A · Physical Contradiction** | Macro insert of an out-of-place object at full contrast | Crisp mechanical SFX + 5-word accusation | `vivix_w12` (720p · 5s) | `$0.068` |
| **B · Status Reversal** | Low-angle close-up on cornered lead smiling calmly | Deadpan line flipping who holds leverage | `muse_video_2` (720p · 4s + audio) | `$0.432` |
| **C · Countdown / Collision** | Lateral handheld whip toward closing doors or timer | Breathless warning + rising alarm tone | `kling45` (480p Draft · 5s) | `$0.330` |
| **D · Slow-Burn Cold Open** | Atmospheric wide tracking revealing anomaly mid-shot | Quiet foley spike leading into abrupt cut | `veo31_lite` (720p · 8s + audio) | `$0.203` |

- **Cheap Hook A/B Testing:** Validate two competing 5s openers on `vivix_w12` (`$0.068 × 2 = $0.136`) or lock opening framing first with `muse_image_2` (`$0.014`) before committing `$0.432–$0.864` on `muse_video_2` or adding a `suno-v6` (`$0.081`) sting.

## 4. Exact `aiboom` MCP Workflow

1. Audit the script at `$0` and return: (a) 3-bullet Failure Diagnosis, (b) Hook Variants `A/B/C` (Visual + Spoken Line + SFX), and (c) 1 Cliffhanger Rewrite.
2. Call `catalog` (`$0`) to verify live durations, aspect ratios (`9:16` / `16:9`), and native audio flags.
3. Optionally call `quote` (`$0`) for the winning Hook opener (`vivix_w12` 5s) and Cliffhanger closer (`muse_video_2` 4s) so the user sees exact USD/credit cost.
4. **STOP** until the user picks a variant and replies with explicit approval; only then call `start` (passing `quoteToken`) and poll `status` for signed asset URLs.

## 5. Four-Part Hook & Cliffhanger Prompt Grammar

1. **Frame-Zero Anchor:** State exact visual illumination and pose at `t = 0.0s` — forbid fades from black (AI video wastes `1.2s` fading up).
2. **Mid-Clip Interrupt (`t = 1.5s`):** Specify one crisp state change (lights snap off, glass cracks, head whips toward lens, doors slam).
3. **Spoken Subtext Budget:** Quote exact line with vocal texture (`"Don't open the third vault." Whispered, dry vocal fry, zero background music swell`) for native-audio models.
4. **Cut-On-Peak Exit:** End on a held stare, opening door, or sudden flash so the viewer's brain cannot close the loop.

## 6. Anti-Drift, Retention & Safety Checklist

- **Zero Fade-In Waste:** Frame 1 begins mid-motion at full readable contrast; keep `9:16` bottom 22% clear for captions and right 15% clear for UI icons.
- **Mute-Test Proof:** Mentally mute audio — seconds `0–3` must still pose an unmistakable visual question.
- **Spoken Slot Discipline:** `4s <= 8` words, `5s <= 10` words, `8s <= 18` words; pair quiet lines with harsh ambient foley instead of generic trailer booms.
- **Original & Policy-Safe Hooks:** Build tension from mystery, status flips, and props — strictly original scripts, zero shock-gore clickbait, and no sunk-cost `1080p` retries on weak hooks.
