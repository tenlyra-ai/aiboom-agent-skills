---
name: aiboom-draft480p-cost-optimizer
description: Eliminate the AI video Retry Tax by routing every shot through a disciplined 3-tier funnel on the aiboom.ai MCP server using a $0.014 still framing lock (muse_image_2), $0.068-$0.33 low-res motion draft (vivix_w12 720p or kling45 480p), and 1080p/hero master promotion (muse_video_2, veo31_lite, kling45, image_upscale) strictly after 5 quality gates pass.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Anti-Retry-Tax Pipeline (`480p/720p` Draft -> Master Lock)

Stop burning 70–85% of your AI filmmaking budget on **Retry Tax** — rolling blind `1080p` takes four times in a row just to discover crooked framing or conflicting camera moves. Enforce a strict three-tier spend funnel across `https://aiboom.ai/mcp`.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Hard Anti-Waste & Spend-Control Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Draft-First Lock:** NEVER quote or launch a `1080p` video take on a brand-new, untested prompt unless the user explicitly overrides this gate. Failed upstream renders receive **100% automatic credit refunds** on `aiboom.ai`, and unused USD wallet funds never expire.

## 2. Three-Tier Anti-Retry-Tax Funnel

Prove every creative variable at the cheapest tier capable of testing it (verify live resolution spreads and prices via `catalog` & `quote`):

| Tier | Variable Proven | Recommended Model & Spec | Club Reference | Blind `1080p` Retry Cost |
|---|---|---|---|---|
| **Tier 1 · Composition & Cast Lock** | Framing, lens feel, lighting, signage spelling, face/wardrobe invariants | `muse_image_2` (2K) or `nano_banana_3` (2K portrait) | **`$0.014`–`$0.085`** | `$1.50–$2.50` wasted on bad video framing |
| **Tier 2 · Motion & Camera Draft** | Blocking direction, limb physics, beat timing, camera velocity, cut flow | `vivix_w12` (`720p · 5s` `$0.068`) or `kling45` (`480p · 5s` `$0.330`) | **`$0.068`–`$0.330`** | `~4×` costlier per attempt at `1080p` |
| **Tier 3 · Winner Master Promotion** | Final theatrical polish ONLY on prompt + keyframe already proven in Tiers 1–2 | `veo31_lite` (`$0.203`), `muse_video_2` (`$0.432/$0.864`), or `kling45` (`1080p`) | **1× clean take** | `3–5×` blind takes = `$6–$14+` |

- **Verified Spread Ratio:** On `kling45`, `480p` Draft (`80` credits / `$0.33` Club) is nearly **4× cheaper** than `1080p` (`315` credits). Locking framing on a `$0.014` `muse_image_2` still typically cuts Tier 2 drafts to 1–2 attempts.

## 3. Exact `aiboom` MCP Sequence (Draft -> Inspect -> Promote)

1. Call `catalog` (`$0`) to verify live `480p`/`720p`/`1080p` tiers, durations, and `maxRefs`.
2. **Tier 1:** Quote `muse_image_2` (`$0.014`) or `nano_banana_3` (`$0.085`) -> User Approve -> `start` -> `status` -> verify composition and signage.
3. **Tier 2:** Quote `vivix_w12` (`720p · 5s`) or `kling45` (`480p · 5s`) passing the Tier 1 signed URL (`refCount: 1`) -> User Approve -> `start` -> `status`.
4. Inspect the Tier 2 render against all **Five Promotion Gates** below.
5. **Tier 3 (Optional):** Only if all 5 gates pass AND final delivery truly needs `1080p`/hero audio, optionally sharpen the Tier 1 still with `image_upscale` (4K), re-quote the exact Tier 3 delta cost (plus `suno-v6` `$0.081` score if needed), get explicit approval, and run `start` -> `status`.

## 4. Five Promotion Gates (Before Touching Tier 3)

1. **Gate 1 · Motion Axis:** Did both subject and camera travel along the exact intended screen direction?
2. **Gate 2 · Anatomy & Prop Integrity:** Zero extra fingers, disappearing props, or melting collars?
3. **Gate 3 · Beat Timing:** Did the key physical reveal land cleanly inside the `4–8s` window (not clipped at the final frame)?
4. **Gate 4 · Audio & Lip-Sync Fit:** If dialogue is present, did vocal emotion and mouth cadence align naturally?
5. **Gate 5 · Delivery Fit:** Does this cut actually need `1080p` promotion, or is the `720p` (`vivix_w12` / `veo31_lite` / `muse_video_2`) take already sharp enough for social/web delivery?

## 5. Draft-to-Master Prompt Parity Grammar

- **Deterministic Reference Lock:** Feed the exact same approved Tier 1 `imageUrls` into BOTH Tier 2 Draft and Tier 3 Master so lighting, framing, and identity stay matched across resolutions.
- **Freeze What Works:** When promoting Tier 2 -> Tier 3, change `resolution` (or target hero model) ONLY — never rewrite five adjectives at once unless fixing a diagnosed defect.
- **Failure Triage Rule:** If any Tier 2 gate fails, NEVER blindly re-roll the exact same prompt — strip competing camera axes, simplify blocking, or re-anchor the still before re-quoting Tier 2.

## 6. Anti-Drift & Spend-Hygiene Checklist

- **Draft Cap per Shot:** Hard ceiling of `2` drafts per shot (`$0.136` on `vivix_w12` or `$0.66` on `kling45` 480p); if attempt 2 still misses, split the action into two simpler cuts.
- **Running Spend Tally:** Print `Spent so far: $X.XX / Budget cap: $Y.YY` after every Tier 2 or Tier 3 completion so total spend remains transparent.
- **Zero Sunk-Cost Polishing:** Never try to salvage broken blocking by paying for `1080p` — fix blocking in text or Tier 1 still first, and keep all content original and policy-compliant.
