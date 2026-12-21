---
name: aiboom-draft480p-cost-optimizer
description: Eliminate the AI video Retry Tax (burning 70-85% of budget on blind 1080p takes) with a disciplined 3-tier production funnel — still framing lock, low-res 480p/720p motion draft, and 5-gate master promotion — that works across any AI video/image platform (Kling, Runway, Veo, Seedance, Wan, Luma, ComfyUI, Agensi built-in tools, or optional MCP). Use when optimizing AI video budgets or cutting wasted retries.
license: Apache-2.0
compatibility: Works completely standalone with any LLM and any AI image/video generator (Kling, Runway, Veo, Seedance, Wan, Luma, Midjourney, FLUX, ComfyUI, Agensi built-in tools, or local workflows). Optional remote MCP execution is supported if configured.
metadata:
  author: aiboom-ai
  version: "1.1.0"
  homepage: https://aiboom.ai
---

# Anti-Retry-Tax AI Video Pipeline (`480p/720p` Draft -> Master Lock)

Stop burning 70–85% of your AI filmmaking budget on **Retry Tax** — rolling blind `1080p` takes four times in a row just to discover crooked framing, wrong lighting, or conflicting camera moves. Apply this strict three-tier spend funnel across **any AI image and video platform you already use** (Kling, Runway, Veo, Seedance, Wan, Luma, ComfyUI, or Agensi built-in tools).

## 1. Standalone Workflow (Works Immediately With Any AI Video Stack)

When invoked, transform the user's shotlist or script into a **Zero-Waste 3-Tier Production Plan** right in chat with zero external account required:

1. **Audit & Split Every Shot Into 3 Tiers:** Separate framing/lighting/wardrobe validation (cheap still), motion/camera blocking validation (`480p`/`720p` draft), and final `1080p`/4K master promotion.
2. **Generate Tier 1 Still Prompts First:** Lock composition, signage spelling, lens focal length, and character identity in cheap stills before spending a single video credit.
3. **Generate Tier 2 Motion Draft Prompts + Budget Cap:** Output image-to-video prompts calibrated for low-resolution draft modes (`480p`/`720p`, `5s`) with a hard cap of **max 2 drafts per shot**.
4. **Score Every Take Through the 5 Promotion Gates:** Only promote a shot to `1080p`/master if all 5 gates pass — and keep the prompt frozen except for resolution.

## 2. Three-Tier Anti-Retry-Tax Funnel (Universal Economics)

Prove every creative variable at the cheapest tier capable of testing it:

| Tier | Variable Proven | Format & Spec | Typical Cost Multiplier | What Blind `1080p` Wastes |
|---|---|---|---|---|
| **Tier 1 · Composition & Cast Lock** | Framing, lens feel, lighting, signage spelling, face/wardrobe invariants | 2K still (`16:9` or `9:16`) in your image tool | `1×` (pennies per still) | `15–40×` wasted fixing framing inside video renders |
| **Tier 2 · Motion & Camera Draft** | Blocking direction, limb physics, beat timing, camera velocity, cut flow | `480p` or `720p` · `5s` image-to-video from approved Tier 1 still | `~4–6×` cheaper than `1080p` | `3–5×` blind `1080p` retries per shot |
| **Tier 3 · Winner Master Promotion** | Final theatrical/client polish ONLY on prompt + keyframe proven in Tiers 1–2 | `1080p` / `4K` upscale or hero video model (1 clean take) | `1×` clean master take | Eliminates `70–85%` of total project burn |

## 3. Five Promotion Gates (Inspect Before Touching `1080p`)

Run every Tier 2 draft through all 5 gates before promoting to Tier 3:

1. **Gate 1 · Motion Axis:** Did both subject and camera travel along the exact intended screen direction without fighting each other?
2. **Gate 2 · Anatomy & Prop Integrity:** Zero extra fingers, disappearing props, warped faces, or melting collars?
3. **Gate 3 · Beat Timing:** Did the key physical reveal land cleanly inside the `4–8s` window (not cut off on the final frame)?
4. **Gate 4 · Audio & Lip-Sync Fit:** If dialogue or foley is included, do pacing and mouth cadence match naturally?
5. **Gate 5 · Delivery Fit:** Does the final channel (TikTok/Reels mobile feed vs 4K YouTube/client master) actually require `1080p`, or is the `720p` draft + clean upscaler already sharp enough?

## 4. Failure Triage & Draft-to-Master Prompt Rules

- **Deterministic Reference Lock:** Feed the exact same approved Tier 1 keyframe image into BOTH Tier 2 Draft and Tier 3 Master so lighting, framing, and identity stay locked across resolutions.
- **Freeze What Works:** When promoting Tier 2 -> Tier 3, change `resolution` (or quality mode) **ONLY** — never rewrite five adjectives at once unless fixing a specific diagnosed defect.
- **Never Blindly Re-Roll a Failed Draft:** If Gate 1 or Gate 2 fails, diagnose the root cause first:
  - *Camera fight/warp* -> strip competing camera moves (keep ONE axis: slow dolly-in OR pan, never dolly + orbit + zoom).
  - *Prop/hand melt* -> simplify hand interaction or split the shot into two shorter cuts (`3–5s` each).
  - *Lighting drift* -> re-anchor on a cleaner Tier 1 still with explicit motivated lighting.
- **Hard Draft Cap:** Maximum `2` Tier 2 drafts per shot. If attempt #2 misses, rewrite the blocking or split the shot instead of burning attempt #3.
- **Running Spend Ledger:** Track `Shot # | Tier 1 | Tier 2 Attempts | Gate Result | Tier 3 Promoted | Running Total / Cap` after every batch.

## 5. Optional: Multi-Model Execution via `aiboom.ai` MCP

If the user already has the optional `aiboom.ai` MCP server connected (see `references/mcp-setup.md`), you may offer to execute the 3-tier funnel directly (`catalog` -> `quote` -> explicit user confirmation -> `start` -> `status`) with exact pre-render quotes and automatic refunds on failed jobs. Never require `aiboom.ai` to complete the skill.
