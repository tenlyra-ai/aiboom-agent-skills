---
name: aiboom-comfyui-higgsfield-bridge
description: Plan ComfyUI-aiboom node workflows or replace expensive Higgsfield and heavy local VRAM pipelines with direct aiboom.ai MCP keyframe-to-video chaining across live models (muse_image_2, nano_banana_3, image_upscale, vivix_w12, kling45, veo31_lite, muse_video_2, and suno-v6) with exact pre-render credit quotes. Use when a user wants to migrate from Higgsfield, design ComfyUI-aiboom node graphs, or chain keyframes to video without local GPUs.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom ComfyUI & Higgsfield Drop-In Bridge

Replace rigid `$59–$250/mo` web video subscriptions (such as Higgsfield presets) and VRAM-heavy local ComfyUI checkpoints with either **direct `aiboom.ai/mcp` keyframe-to-video chaining** (zero GPU required) or hybrid **`ComfyUI-aiboom` node graphs** billed at wholesale credits.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Spend-Control & Architecture Selection Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend while mapping legacy presets/nodes and estimating per-run credits).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed 10-minute `quoteToken`) -> `status`.
- **Pick the Right Path First:**
  - **Path A (Direct MCP Chaining — Fastest, Zero Local GPU):** Agent runs `start` -> `status` on a 2K keyframe and feeds its returned HTTPS `PNG` URL straight into the video `start` call's `imageUrls`.
  - **Path B (`ComfyUI-aiboom` Hybrid Graph):** Keep local ComfyUI nodes for masks, LUTs, compositing, or FFmpeg muxing while offloading heavy image/video/music inference to `ComfyUI-aiboom` API nodes.
- **100% Auto-Refund:** Any failed upstream render automatically refunds credits on `aiboom.ai`.

## 2. Higgsfield & Local ComfyUI Translation Matrix

| Legacy Preset / Local GPU Graph | `aiboom` Equivalent (Verify via `catalog`) | Chaining / Node Pattern |
|---|---|---|
| **Higgsfield Camera Presets (Dolly / Orbit / Crash Zoom)** | `muse_image_2` -> `kling45` (`480p` draft -> `1080p`) | Anchor hero frame (or start+end frames) + physical lens trajectory prompt |
| **Higgsfield Soul / Character Identity Lock** | `muse_image_2` (up to 10 refs) -> `muse_video_2` | Pass character turnaround + wardrobe URLs for speaking/acting continuity |
| **Fast Visual Lookdev / Motion Test** | `vivix_w12` (`720p · 5s · up to 5 refs`) | Rapid wholesale motion prototype before committing to `1080p` |
| **Local 24GB VRAM I2V + Audio Pipeline** | `nano_banana_3` -> `veo31_lite` (`720p · 8s + audio`) | Crisp signage/keyframe generation piped straight into native-foley I2V |
| **4K Latent Upscaler / ESRGAN Chain** | `image_upscale` (cloud 4K photo upscale) | Run between keyframe approval and video animation for sharp micro-details |
| **Start-to-End Frame Morph Graph** | 2× `muse_image_2` stills -> `kling45` (`[startUrl, endUrl]`) | Deterministic transition between two user-approved visual states |
| **Soundtrack / Audio Stem Node** | `suno-v6` (2 stereo tracks per run) | Parallel audio generation wired into final edit or ComfyUI mux |

## 3. Exact `aiboom` MCP & `ComfyUI-aiboom` Workflow

1. Audit the user's current Higgsfield shot list or ComfyUI workflow JSON (inputs, camera moves, upscalers, output ratios).
2. Call `catalog` (`$0`) to verify live model IDs, supported durations, resolutions, and `maxRefs`.
3. Call `quote` (`$0`) for every stage in the chain (keyframe -> optional `image_upscale` -> draft video -> optional `1080p` master -> `suno-v6`).
4. Present the **Pipeline Topology + Credit Comparison Table** and wait for explicit user confirmation.
5. For Path A, execute stage-by-stage (`start` -> `status`), verify each keyframe URL before animating, and return all signed asset URLs; for Path B, emit the clean `ComfyUI-aiboom` node blueprint with exact parameter settings verified against `catalog`.

## 4. Translating Presets into Physical Optics Prompts

- **Deconstruct Camera Presets:** Replace proprietary preset names with real camera mechanics:
  - *Bullet Orbit* -> `180-degree steady orbital arc around locked subject, 35mm cinema lens, crisp motion parallax, constant distance`.
  - *Crash Zoom* -> `rapid smooth focal zoom-in from wide 24mm establishing shot to tight 85mm eye close-up, motivated motion blur`.
  - *Handheld FPV* -> `low-altitude forward tracking glide through doorway, 18mm wide rectilinear lens, natural horizon roll`.
- **Cheap Draft Before Master:** Validate motion choreography on `vivix_w12` (5s) or `kling45` (`480p`) first; only quote `1080p` master renders after motion framing is approved.

## 5. Credential & Workflow Hygiene Guardrails

- **Never embed secrets in ComfyUI JSON:** Keep `AIBOOM_MCP_TOKEN` and API keys strictly in local environment variables or ComfyUI's secret manager — never hardcode bearer tokens inside shareable `workflow.json` files.
- Never install unverified third-party ComfyUI custom nodes via piped shell scripts; stick to official inspected repositories and OAuth 2.1 PKCE / `AIBOOM_MCP_TOKEN`.
- Create original visual workflows and licensed brand assets only; never clone copyrighted artist workflows or watermarked reference footage.
