---
name: aiboom-anime-sakuga-director
description: Direct high-impact 2D Japanese anime sakuga duels, impact frames, smear motion, and multi-beat action sequences via the aiboom.ai MCP server using Meta Muse Image 2.0 cel start/end bookend keyframes, Kling 4.5 480p draft choreography passes, and Suno V6 battle OST stems. Use when a user wants anime fight scenes, anime shorts, or cel-shaded kinetic action.
license: Apache-2.0
compatibility: Requires remote MCP server https://aiboom.ai/mcp (OAuth 2.1 PKCE or AIBOOM_MCP_TOKEN). Works with Claude Code, Claude Desktop, Cursor, Codex CLI, ChatGPT, and Antigravity.
metadata:
  author: aiboom-ai
  version: "1.0.0"
  homepage: https://aiboom.ai
  mcp_server: https://aiboom.ai/mcp
---

# aiboom Anime Sakuga & Action Choreography Director

Direct studio-grade 2D anime combat, chase, and power-release sequences (`16:9` theatrical or `9:16` vertical anime shorts) via `https://aiboom.ai/mcp` without off-model faces, melted limbs, or stiff slideshow pacing.

> Setup takes under 60 seconds (45 free starter credits at `https://aiboom.ai`) — see `references/mcp-setup.md`.

## 1. Execution & Draft-First Spend Gate

- **Default Phase:** `plan-and-quote` (`$0` generation spend until explicit user approval).
- **Mandatory MCP Order:** `catalog` -> `quote` -> **Explicit User Confirmation** -> `start` (with signed `quoteToken`) -> `status`.
- **Two-Pass Choreography Rule:** Always test high-velocity fight blocking in `kling45` `480p` draft (`$0.33` / 5s) or `vivix_w12` `720p` (`$0.068` / 5s) first. Promote a take to `kling45` `1080p` ONLY after limb arcs, contact beats, and camera whip lock cleanly — saving ~75% in retry costs.

## 2. Three-Beat Sakuga Physics Grammar (Per 5s Cut)

Never write vague prompts like "epic fast anime sword fight." Structure every 5-second beat strictly as **Anticipation -> Impact -> Follow-Through**:

| Beat Window | Principle | Concrete Visual Direction |
|---|---|---|
| `0.0s–1.4s` | **Anticipation (Tame)** | Coiled stance, weight dropped low, weapon/fist coiled behind center of mass, fabric pulled taut by wind |
| `1.4s–2.8s` | **Contact & Impact (Tsume)** | Two-frame stark monochrome flash silhouette on clash, directional white smear arc, radial shockwave dust ring |
| `2.8s–5.0s` | **Follow-Through & Recoil** | Sliding heel sparks across wet asphalt, cape/hair snapping forward from inertia, camera settling into tight low-angle hold |

## 3. Bookend Keyframe + Model Routing (`aiboom.ai` Club)

- **Start + End Keyframe Bookends (`muse_image_2` · `$0.014` each):** Generate BOTH the opening stance (`KF-START`) and final landing pose (`KF-END`) in identical 2D cel linework. Passing both URLs (`imageUrls: [start_url, end_url]`) into `kling45` (`maxRefs: 2`) locks exact character silhouettes across the full stunt.
- **Hero Sakuga Choreography (`kling45`):** Supports `3–45s` single-take action with native battle foley; start at `480p` draft and promote winning takes to `1080p`.
- **Reaction Cuts & Debris Inserts (`vivix_w12` · `$0.068` / 5s):** Eye-narrowing close-ups, footwork slides, and charge-up inserts.
- **Character Dialogue + Intricate Armor (`muse_video_2`):** Up to 10 photo references for rock-solid emblems and scarves.
- **Anime Battle OST (`suno-v6` · `$0.081`):** 2 stereo orchestral-rock / synth-taiko tracks per run.

## 4. Exact `aiboom` MCP Workflow

1. Call `catalog` (`$0`) to verify live anime-capable model IDs, `480p`/`1080p` options, and `maxRefs`.
2. Call `quote` (`$0`) for `KF-START`, `KF-END`, and the `kling45` `480p` draft pass.
3. Show the itemized draft budget table and wait for explicit user approval.
4. Render `KF-START` and `KF-END` first (`start` -> `status`), verify cel linework and weapon hand match, then pass both URLs into `kling45` `start` -> `status`.
5. Review the 480p motion physics with the user before quoting a `1080p` master or `suno-v6` OST.

## 5. Cel & Continuity Discipline

- **Art-Style Header Lock:** `Hand-drawn 2D Japanese theatrical anime cel style, crisp variable-weight dark ink outlines, hard two-tone shadow planes, painted gouache background (no 3D CGI plastic shading, no airbrushed semi-realism).`
- **Weapon Hand & Screen Direction:** Keep the same weapon hand across `KF-START`, `KF-END`, and motion text; keep at most 2 combatants per 5s cut (`1v1`) and join multi-fighter scenes with reaction inserts.
- **100% Auto-Refund Safety:** Upstream failures refund automatically on `aiboom.ai`.
