---
name: aiboom-interior-design-visualizer
description: Restyle real client room photos via imageUrls across Japandi, Brutalist, Warm Minimalist, and Industrial palettes while strictly preserving architectural room geometry, walls, ceiling beams, and window positions via the aiboom.ai MCP server using muse_image_2, nano_banana_3, image_upscale, vivix_w12, and veo31_lite. Use when an interior designer, homeowner, or real-estate agent wants virtual staging or renovation visualizations.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Interior Design & Room Restyle Visualizer

Transform real client room photos (`imageUrls`) into photorealistic Japandi, Brutalist, Warm Minimalist, or Industrial staging concepts via `https://aiboom.ai/mcp` while keeping load-bearing walls, window mullions, doors, and camera perspective locked 1:1.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Geometry-First Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Concept Stills Before 4K or Video:** Quote 2–4 style concept stills (`$0.014` ref each via `muse_image_2`) FIRST so the client picks a single palette and verifies intact room geometry BEFORE spending credits on `image_upscale` 4K or walkthrough video pans.
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.

## 2. Interior Style Palette & Material Matrix

| Design Direction | Core Architectural Surfaces | Furniture & Textile Anchors | Lighting Mood |
|---|---|---|---|
| **Japandi** | Pale oiled oak planks, hand-troweled off-white limewash walls, vertical ash slats | Low-profile linen/bouclé sofa, solid ash coffee table, stoneware vessels | Soft diffused window daylight + warm 2700K washi paper pendant |
| **Soft Brutalist** | Board-formed raw concrete walls, honed dark basalt floor, recessed shadow-gap trim | Monolithic travertine block table, cognac saddle leather lounge chair | Crisp directional window shaft + hidden architectural wall grazers |
| **Warm Minimalist** | Matte sand microcement floor, curved plaster wall niches, champagne brushed brass | Oatmeal wool flatweave rug, sculptural walnut dining chairs, fluted glass | Airy bounced afternoon daylight + subtle alabaster wall sconces |
| **Refined Industrial** | Exposed matte black steel mullions, sealed troweled concrete, smoked oak shelving | Distressed olive leather sectional, blackened steel shelving, raw Belgian linen | Natural loft daylight + warm filament brass task lamps |

## 3. Model Routing (`aiboom.ai` Club — Verify Live IDs via `catalog`)

- **Room Geometry Lock & Multi-Ref Staging (`muse_image_2` · `$0.014` ref):** Primary staging engine — accepts up to 10 `imageUrls` so you can pass the original room photo PLUS specific client furniture, rug, or cabinetry finish references in one shot.
- **Editorial Interior Exploration (`nano_banana_3`):** Great for atmospheric architectural daylight mood studies when exploring blank-slate room concepts.
- **4K Client Presentation Board (`image_upscale`):** Upgrades the client's winning still to crisp 4K for large-format pitch decks, print boards, and MLS listings.
- **Slow Interior Pan Reveal (`vivix_w12` · `$0.068` ref / `veo31_lite` · `$0.203` ref):** Animates the approved still with a gentle 5s–8s dolly pan and natural sunlight drift (strictly static walls and furniture).

## 4. Exact `aiboom` MCP Workflow

1. Request 1–2 well-lit public HTTPS photos of the real room (eye-level, clean framing) plus optional client furniture/material reference URLs and target palettes.
2. Call `catalog` (`$0`) to verify live model IDs, aspect ratio matching the room photo (`16:9`, `4:3`, or `3:2`), and `maxRefs`.
3. Call `quote` (`$0`) for the requested style concept stills (`muse_image_2`, attaching the room URL in `imageUrls`), present the itemized budget table, and wait for explicit user approval.
4. Run `start` -> `status`, audit wall geometry, window placement, and realistic furniture scale against the source photo, then quote `image_upscale` 4K or a slow video pan for the winning direction only.
5. For iterative client revisions (e.g., swapping only the rug or sofa fabric), pass the approved restyled still URL PLUS the new material swatch URL in `imageUrls` so the rest of the room stays locked.

## 5. Geometry Lock & Architectural Realism Guardrails

- **Verbatim Structural Lock Clause:** Always open prompts with `Preserve the exact room architecture, camera position, eye-level perspective, ceiling height, wall boundaries, door openings, and window frame positions of the referenced room photo verbatim — do not move, resize, or invent windows or structural walls.`
- **Architectural Optics:** Specify `24mm tilt-shift architectural interior photography, strictly vertical wall lines, zero wide-angle distortion, natural realistic bounce light matching existing window direction.`
- **Daylight & Practical Light Coherence:** Match new lamp color temperatures (`2700K–3000K` warm bulbs) to real fixtures and keep shadows cast strictly away from the original room's actual windows.
- **Scale & Honesty Checks:** Verify sofa height, rug clearance, and pendant drop against real door heights (`~2.1m`), avoid floating lamps or melted wall frames, and remind real-estate users to label virtually staged listings transparently as visual concepts.
- **Client Privacy & Rights:** Work strictly from client-owned or licensed room photography; never alter structural disclaimers for construction or real-estate compliance.
