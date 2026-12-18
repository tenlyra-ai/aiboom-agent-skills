---
name: aiboom-architecture-exterior-render
description: Generate photorealistic daylight, blue-hour twilight, and rainy-night architectural exterior visualizations, 4K competition plates, and slow drone orbit reveals via the aiboom.ai MCP server using muse_image_2, nano_banana_3, image_upscale, vivix_w12, veo31_lite, and kling45. Use when an architect, developer, or ArchViz studio needs exterior renders from massing models, sketches, or site photos.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Architectural Exterior Render & Drone Reveal Studio

Render photorealistic architectural exteriors across crisp daylight, blue-hour twilight, and rainy-night moods — plus smooth drone orbit reveals — via `https://aiboom.ai/mcp` while keeping facade massing, floor count, mullions, and vertical geometry true to client plans.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Elevation-Lock Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Stills First, Drone Second:** Always validate building massing, window grid count, and facade tectonics in 2K stills (`muse_image_2` / `nano_banana_3`) BEFORE quoting 4K `image_upscale` or aerial drone video renders (`veo31_lite` / `kling45`).
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.

## 2. Exterior Lighting & Presentation Deliverable Matrix

| Deliverable | Lighting / Motion Setup | Best Client Use Case | Recommended Route (Verify via `catalog`) |
|---|---|---|---|
| **Crisp Architectural Daylight** | Raking 35° afternoon sun, clean facade shadow depth, pale azure sky | Design reviews, zoning boards, facade material clarity | `muse_image_2` (`$0.014` ref) or `nano_banana_3` |
| **Blue-Hour Architectural Twilight** | Deep cobalt dusk sky + warm 2800K glowing interior glazing & landscape uplights | Real-estate sales hero, competition cover boards | `muse_image_2` (anchor to approved massing ref) |
| **Rainy-Night Atmospheric Study** | Wet dark stone/asphalt specular reflections, warm lobby spill, fine mist | Hospitality, mixed-use urban towers, moody portfolios | `muse_image_2` or `nano_banana_3` |
| **4K Competition / Print Plate** | High-density sharp mullions, foliage, and concrete tie-holes | Billboard signage, large-format client pitch boards | `image_upscale` on approved exterior still |
| **Slow Drone Orbit / Fly-In** | `5s–10s` steady high-altitude gimbal glide, swaying trees, subtle sky drift | Developer promo films, hero website headers | `vivix_w12` (`5s` draft) -> `veo31_lite` (`8s`) or `kling45` (`1080p`) |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **CAD / Massing / Site-Photo Fidelity (`muse_image_2` · `$0.014` ref):** Accepts up to 10 `imageUrls` — pass a white SketchUp/Rhino massing export plus facade cladding references (charred cedar, architectural concrete, anodized bronze) to keep massing locked verbatim.
- **Atmospheric Landscaping & Sky Depth (`nano_banana_3`):** Strong for lush coastal, alpine, or forested context renderings and nuanced wet-pavement reflections.
- **4K ArchViz Upscaling (`image_upscale`):** Sharpens curtain-wall mullions, louvers, and brick courses prior to print delivery or drone animation.
- **Aerial Motion (`vivix_w12` · `$0.068` ref / `veo31_lite` · `$0.203` ref / `kling45`):** Test aerial camera framing in `vivix_w12` `5s` or `kling45` `480p` first; use `veo31_lite` (`8s` + subtle wind/city ambience) or `kling45` `1080p` for the final hero reveal.

## 4. Exact `aiboom` MCP Workflow

1. Collect client massing renders, elevation sketches, or site photo URLs (`https://`), geographic climate, facade materials, and desired lighting time(s).
2. Call `catalog` (`$0`) to verify live image, `image_upscale`, and video model IDs plus supported `16:9`/`4:3` ratios.
3. Call `quote` (`$0`) for the daylight and blue-hour exterior concept stills (`muse_image_2`), present the itemized credit table, and await explicit confirmation.
4. Run `start` -> `status` and inspect exact floor count, structural cantilevers, window grids, and vertical perspective with the user.
5. Only after architectural accuracy passes, quote `image_upscale` 4K and/or a slow drone orbit reveal (`quote` -> confirm -> `start` -> `status`).

## 5. Architectural Optics & Tectonic Guardrails

- **Strict Massing & Verticals Lock:** Open with `Preserve the exact architectural massing, floor count, roof geometry, structural cantilevers, and window mullion rhythm of the referenced model verbatim. Shot on a 24mm tilt-shift architectural lens with strictly parallel vertical building edges (zero converging skyscraper distortion).`
- **Real Facade Tectonics:** Specify genuine construction assemblies (`board-formed concrete with regular tie-rod recesses`, `thermally broken bronze aluminum mullions`, `low-iron structural glazing with subtle sky reflection`, `weathered cedar soffits`) — avoid generic "futuristic luxury mansion" clichés.
- **Human Scale & Drone Physics:** Keep entourage restrained (`1.75m` naturally proportioned pedestrians, native local trees, grounded parked cars) and restrict drone sweeps to slow `< 15-degree` arcs so facade geometry never warps mid-flight.
