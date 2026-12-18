---
name: aiboom-photo-upscale-restore-4k
description: Run a dedicated pre-print, pre-animation, e-commerce, and photo detail-recovery 4K upscaling pipeline via the aiboom.ai MCP server using image_upscale with optional muse_image_2 reference-guided cleanup and strict sharpness, texture, and artifact QA gates. Use when a user wants to upscale images to 4K, sharpen product labels or keyframes before video animation, or recover clarity in low-resolution photos.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom 4K Photo Upscale & Detail-Recovery Pipeline

Upgrade approved AI keyframes, e-commerce packshots, posters, architectural renders, and low-resolution photos to crisp 4K masters via `https://aiboom.ai/mcp` using `image_upscale` with disciplined fidelity, texture, and artifact QA gates.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Pilot-First Batch Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **One-Frame Pilot Rule (Batches):** When upscaling a multi-image set (e.g., 10 product photos or 6 storyboard keyframes), quote and run **1 representative hero image** first, pass the 4-point QA check with the user, and ONLY THEN quote the remaining batch.
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.

## 2. Upscale & Recovery Routing Matrix

| Scenario | Input Condition | Recommended Pipeline (Verify via `catalog`) | Primary QA Focus |
|---|---|---|---|
| **Pre-Animation Keyframe Prep** | Clean 1K/2K still going into I2V video (`kling45` / `muse_video_2`) | Direct `image_upscale` 4K | Crisp eyes, watch dials, small emblems, and product labels before motion |
| **Pre-Print & Large-Format Press** | Spelling-verified poster, architectural board, or editorial still | Direct `image_upscale` 4K | Razor-sharp letter edges, clean print bleed margins, zero ringing halos |
| **E-Commerce & Packshot Polish** | Crisp photo needing higher catalog/zoom texel density | Direct `image_upscale` 4K | Natural fabric weave, brushed metal grain, 100% verbatim brand logos |
| **Heavy Compression / Archival Repair** | Blocky JPEG artifacts, dust, scratches, or blown micro-detail | Optional Stage 1 `muse_image_2` cleanup (`imageUrls`) -> Stage 2 `image_upscale` 4K | Exact face/geometry identity retention, zero plastic skin smoothing |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Dedicated 4K Upscaler (`image_upscale`):** Primary fidelity-preserving tool for clean source images where pixel density, edge sharpness, and natural micro-texture must increase WITHOUT altering composition, spelling, or facial identity.
- **Reference-Guided Cleanup Pass (`muse_image_2` · `$0.014` ref — Optional Stage 1 Only):** Use ONLY when the user explicitly confirms a damaged, scratched, or heavily compressed source needs semantic restoration before 4K upscaling; always compare Stage 1 side-by-side against the original before quoting `image_upscale`.

## 4. Exact `aiboom` MCP Workflow

1. Obtain the public `https://` source image URL(s) and confirm target output purpose (print DPI, web Retina, I2V animation prep, or archival recovery).
2. Pre-check the source URL visually: confirm text spelling, composition, and crop are already final (upscaling amplifies typos and framing mistakes instead of fixing them).
3. Call `catalog` (`$0`) to verify the live `image_upscale` (and optional `muse_image_2`) model IDs, scale factors, and input limits.
4. Call `quote` (`$0`) for the target image (or the single pilot frame of a batch), present the exact credit quote, and wait for explicit user confirmation.
5. Run `start` -> `status` with the signed `quoteToken` and source image in `imageUrls`.
6. Deliver the 4K download URL and run the 4-point Sharpness & Artifact QA Gate below before proceeding to batch upscales or downstream print/video jobs.

## 5. Four-Point Sharpness, Texture & Fidelity QA Gate

- **1. Identity & Structural Lock:** Verify human faces, product silhouettes, brand typography, and straight architectural lines stayed 100% faithful to the source URL (reject hallucinated pupils, distorted text, or shifted logos).
- **2. Organic Micro-Texture Honesty:** Check skin pores, fabric weave, paper tooth, and stone grain — reject waxy "over-smoothed AI plastic" or aggressive edge-sharpening white halos.
- **3. Clean Shadow Floor:** Inspect dark shadows and smooth gradients (skies, studio sweeps) for blotchy color banding, chromatic noise, or grid/checkerboard tiling.
- **4. Print & Video Handoff Discipline:** Confirm output pixel dimensions match the user's target print size (`300 DPI` for posters/flyers) or I2V keyframe aspect ratio before chaining into video tools.
- **Source Rights & Safe Recovery:** Upscale only user-owned, client-provided, or properly licensed assets; if a Stage 1 `muse_image_2` cleanup is requested, include `Restore clarity faithfully while preserving exact facial identity, proportions, lighting, and every original printed word verbatim — zero invented objects or beautification.`
