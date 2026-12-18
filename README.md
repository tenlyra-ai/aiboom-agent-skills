# aiboom Agent Skills — 50 Official Free AI Media Skills (`aiboom.ai`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![MCP Server](https://img.shields.io/badge/MCP-aiboom.ai%2Fmcp-black)](https://aiboom.ai/mcp)
[![Agent Skills](https://img.shields.io/badge/skills.sh-50_Free_Skills-brightgreen)](https://skills.sh)

**50 official, production-grade `SKILL.md` workflows for Claude Code, Cursor, OpenAI Codex CLI, Claude Desktop, ChatGPT, and Antigravity** — direct AI video, 2K/4K photography, 4K upscales, and stereo music through one live remote MCP server (`https://aiboom.ai/mcp`) covering **67 live models** (Kling 4.5, Nano Banana 3, Meta Muse 2.0, Seedance 2.6, Vivix W1.2, Veo 3.1 Lite, Suno V6) at **60–80% lower wholesale pricing** (`$9/mo` Wholesale Club + **45 free starter credits** on sign-in).

Every skill enforces a strict **`catalog` -> `quote` -> Explicit Human Confirmation -> `start` -> `status`** spend-control gate and benefits from **100% automatic credit refunds** on upstream render failures.

---

## Install in 10 Seconds (`skills.sh`)

Browse and install any of the 50 skills interactively:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills
```

List all 50 included skills:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills --list
```

Install a specific skill directly:

```bash
npx skills add tenlyra-ai/aiboom-agent-skills --skill aiboom-ai-studio
```

---

## Connect `https://aiboom.ai/mcp` (60 Seconds)

1. Sign in at **[https://aiboom.ai](https://aiboom.ai)** (45 free starter credits on eligible sign-in).
2. Add the official remote MCP server in your agent:

- **Claude Code:**
  ```bash
  claude mcp add --transport http aiboom https://aiboom.ai/mcp
  ```
- **Cursor (`.cursor/mcp.json`):**
  ```json
  {
    "mcpServers": {
      "aiboom": {
        "url": "https://aiboom.ai/mcp"
      }
    }
  }
  ```
- **OpenAI Codex CLI:**
  ```bash
  codex mcp add aiboom --url https://aiboom.ai/mcp --bearer-token-env-var AIBOOM_MCP_TOKEN
  ```
- **ChatGPT / Claude Desktop:** Connect remote MCP URL `https://aiboom.ai/mcp` via OAuth 2.1 PKCE.

---

## Complete 50-Skill Catalog (All Free · Apache-2.0)

### Core Studio, Cinema, Anime & Filmmaking (14 Skills)

| Skill | Role | Summary |
|---|---|---|
| [`aiboom-ai-studio`](./skills/aiboom-ai-studio/SKILL.md) | aiboom AI Studio (Official MCP Skill) | Generate AI videos, 2K/4K images, 4K upscales, and stereo music directly inside Claude Code, Cursor, Codex CLI, ChatGPT, or Antigravity via the... |
| [`aiboom-short-drama-director`](./skills/aiboom-short-drama-director/SKILL.md) | aiboom Vertical Short Drama Showrunner (`9:16`) | Direct a complete 30-60 second vertical 9:16 micro-drama episode or short film inside Claude Code, Cursor, Codex CLI, ChatGPT, or Antigravity via the... |
| [`aiboom-anime-sakuga-director`](./skills/aiboom-anime-sakuga-director/SKILL.md) | aiboom Anime Sakuga & Action Choreography Director | Direct high-impact 2D Japanese anime sakuga duels, impact frames, smear motion, and multi-beat action sequences via the aiboom.ai MCP server using Meta... |
| [`aiboom-hook-cliffhanger-doctor`](./skills/aiboom-hook-cliffhanger-doctor/SKILL.md) | aiboom 3-Second Hook & Cliffhanger Retention Doctor | Diagnose and rewrite flat short-film, Reels, Shorts, and vertical micro-drama openings into scroll-stopping 3-second visual hooks and irreversible... |
| [`aiboom-camera-shot-grammar`](./skills/aiboom-camera-shot-grammar/SKILL.md) | aiboom Cinematic Shot Designer & Camera Grammar Engine | Translate rough story beats or vague emotional cues into camera-ready cinematography prompts specifying focal length, motivated practical lighting,... |
| [`aiboom-character-casting-sheet`](./skills/aiboom-character-casting-sheet/SKILL.md) | aiboom Character Casting & Multi-Ref Turnaround Sheet | Extract recurring cast from any script, lock three unmistakable visual invariants per character, generate 2K multi-view turnaround sheets via the... |
| [`aiboom-storyboard-budget-planner`](./skills/aiboom-storyboard-budget-planner/SKILL.md) | aiboom Storyboard & Exact Runtime Budget Planner | Convert any script, logline, or creative brief into a frame-accurate storyboard JSON with exact shot durations summing to target runtime (15s, 30s,... |
| [`aiboom-one-shot-muse-cinema`](./skills/aiboom-one-shot-muse-cinema/SKILL.md) | aiboom One-Shot Meta Muse Video 2.0 Cinema Director | Direct unbroken single-take 4s to 30s Steadicam cinema scenes in Meta Muse Video 2.0 via the aiboom.ai MCP server using up to 10 curated photo... |
| [`aiboom-draft480p-cost-optimizer`](./skills/aiboom-draft480p-cost-optimizer/SKILL.md) | aiboom Anti-Retry-Tax Pipeline (`480p/720p` Draft -> Master Lock) | Eliminate the AI video Retry Tax by routing every shot through a disciplined 3-tier funnel on the aiboom.ai MCP server using a $0.014 still framing... |
| [`aiboom-documentary-broll-director`](./skills/aiboom-documentary-broll-director/SKILL.md) | aiboom Documentary B-Roll & Archival Pacing Director | Direct historically grounded, science, and true-crime documentary B-roll sequences via the aiboom.ai MCP server using archival 16mm/35mm film grain,... |
| [`aiboom-movie-trailer-cutter`](./skills/aiboom-movie-trailer-cutter/SKILL.md) | aiboom 60-Second Theatrical Movie Trailer Cutter | Cut a complete 60-second theatrical movie trailer via the aiboom.ai MCP server using 4-act trailer architecture (cold tease, world establish, bass-drop... |
| [`aiboom-music-video-director`](./skills/aiboom-music-video-director/SKILL.md) | aiboom Beat-Synced Music Video Director | Direct beat-synced AI music videos with cohesive visual treatments, performance vignettes, and color-coded verse/chorus lighting shifts paired with... |
| [`aiboom-horror-thriller-suspense`](./skills/aiboom-horror-thriller-suspense/SKILL.md) | aiboom Psychological Horror & Suspense Thriller Director | Direct atmospheric psychological horror and suspense thriller scenes via the aiboom.ai MCP server using practical low-key chiaroscuro lighting,... |
| [`aiboom-scifi-worldbuilder`](./skills/aiboom-scifi-worldbuilder/SKILL.md) | aiboom Grounded Hard-Sci-Fi Worldbuilder | Design and render grounded hard-sci-fi worlds via the aiboom.ai MCP server featuring industrial megastructure scale cues, tactile weathered surfaces,... |

### E-Commerce, Ads, Social & Performance Marketing (14 Skills)

| Skill | Role | Summary |
|---|---|---|
| [`aiboom-ugc-ad-factory`](./skills/aiboom-ugc-ad-factory/SKILL.md) | aiboom UGC & Performance Ad Variant Factory (`9:16`) | Generate high-converting 15-second vertical 9:16 UGC and TikTok/Reels/Shorts performance ad creatives via the aiboom.ai MCP server using a modular... |
| [`aiboom-product-commercial`](./skills/aiboom-product-commercial/SKILL.md) | aiboom Studio Product Commercial & Packshot Lock | Produce studio-lit 15-30 second commercial product spots and e-commerce packshots via the aiboom.ai MCP server with zero label hallucination, real... |
| [`aiboom-marketplace-product-cards`](./skills/aiboom-marketplace-product-cards/SKILL.md) | aiboom Marketplace Product Cards & Hero Packshots | Build high-CTR Amazon, Shopify, Wildberries, and Ozon product listing card stacks via the aiboom.ai MCP server using Meta Muse Image 2.0 real-photo... |
| [`aiboom-fashion-lookbook-motion`](./skills/aiboom-fashion-lookbook-motion/SKILL.md) | aiboom Editorial Fashion Lookbook & Motion Director | Direct editorial fashion lookbooks, natural textile drape and wind-physics reels, and runway micro-clips via the aiboom.ai MCP server using Meta Muse... |
| [`aiboom-beauty-skincare-macro`](./skills/aiboom-beauty-skincare-macro/SKILL.md) | aiboom Beauty & Skincare Macro Studio | Direct macro skincare and cosmetic product visuals via the aiboom.ai MCP server featuring realistic viscous serum droplets, cream textures, unretouched... |
| [`aiboom-food-restaurant-cinema`](./skills/aiboom-food-restaurant-cinema/SKILL.md) | aiboom Food & Restaurant Cinema Director | Direct appetizing tabletop food commercials and restaurant reels via the aiboom.ai MCP server with rising translucent steam, slow-motion sauce pour and... |
| [`aiboom-automotive-rolling-shots`](./skills/aiboom-automotive-rolling-shots/SKILL.md) | aiboom Automotive Rolling Shots & Spec Reel Director | Direct commercial automotive rolling-rig shots and car spec reels via the aiboom.ai MCP server featuring wet-asphalt tracking physics, clean... |
| [`aiboom-saas-launch-video`](./skills/aiboom-saas-launch-video/SKILL.md) | aiboom SaaS & Product Hunt Launch Video Director (`45s`) | Direct punchy 45-second Product Hunt, X, and LinkedIn SaaS startup launch videos via the aiboom.ai MCP server combining a sharp workflow pain hook,... |
| [`aiboom-real-estate-flythrough`](./skills/aiboom-real-estate-flythrough/SKILL.md) | aiboom Real Estate Twilight & Interior Flythrough Director | Create golden-hour twilight architectural exteriors and steady interior room-to-room flythrough videos from real property listing photos via the... |
| [`aiboom-youtube-thumbnail-factory`](./skills/aiboom-youtube-thumbnail-factory/SKILL.md) | aiboom High-CTR YouTube Thumbnail Factory (`16:9`) | Generate high-CTR 16:9 YouTube thumbnails via the aiboom.ai MCP server by pitching 3 distinct curiosity-gap visual concepts, locking the creator's real... |
| [`aiboom-podcast-clip-visualizer`](./skills/aiboom-podcast-clip-visualizer/SKILL.md) | aiboom Podcast Clip Visualizer & B-Roll Director (`9:16`) | Turn podcast audio excerpts and static talking-head segments into retention-engineered 9:16 Shorts, Reels, and TikTok clips via the aiboom.ai MCP... |
| [`aiboom-social-carousel-designer`](./skills/aiboom-social-carousel-designer/SKILL.md) | aiboom Social Carousel Designer (`4:5` IG & LinkedIn) | Design cohesive 5-to-7 slide Instagram (4:5) and LinkedIn PDF educational and product carousels via the aiboom.ai MCP server using a locked visual... |
| [`aiboom-brand-mascot-animator`](./skills/aiboom-brand-mascot-animator/SKILL.md) | aiboom Brand Mascot Animator & Loop Studio | Animate an original brand mascot reference sheet into consistent 5-to-8 second social loops, seasonal greetings, reaction stickers, and product... |
| [`aiboom-before-after-demo-ads`](./skills/aiboom-before-after-demo-ads/SKILL.md) | aiboom Before & After Transformation Demo Ads (`9:16` / `1:1`) | Direct high-converting before-and-after problem-to-payoff transformation video ads for home gadgets, cleaning tools, workspace organizers, and... |

### Game Dev, 3D, Architecture, Design & Audio (11 Skills)

| Skill | Role | Summary |
|---|---|---|
| [`aiboom-game-trailer-director`](./skills/aiboom-game-trailer-director/SKILL.md) | aiboom Game Reveal Trailer Director | Direct indie and AAA game reveal trailers via the aiboom.ai MCP server combining world lore cold opens, gameplay-mood hero shots, verbatim game title... |
| [`aiboom-pbr-texture-material-lab`](./skills/aiboom-pbr-texture-material-lab/SKILL.md) | aiboom PBR Texture & Material Lab | Generate seamless tileable orthographic PBR albedo material plates, trim sheets, and surface texture concepts for Blender, Unity, and Unreal Engine via... |
| [`aiboom-360-skybox-environment`](./skills/aiboom-360-skybox-environment/SKILL.md) | aiboom 360° Skybox & Environment Plate Studio | Generate atmospheric equirectangular-ready 2:1 horizon plates, weather mood studies, lighting skybox references, and slow moving sky domes for Unity,... |
| [`aiboom-game-concept-art-sheets`](./skills/aiboom-game-concept-art-sheets/SKILL.md) | aiboom Game Concept Art & Orthographic Turnaround Studio | Produce orthographic front, side, and back game concept art turnaround sheets for weapons, vehicles, props, and creatures with locked silhouettes and... |
| [`aiboom-isometric-game-ui-icons`](./skills/aiboom-isometric-game-ui-icons/SKILL.md) | aiboom Isometric & Game UI Icon Pack Studio | Create cohesive isometric game buildings, map tiles, RPG inventory item icons, and flat-background game UI asset packs with locked camera angle and... |
| [`aiboom-suno-soundtrack-producer`](./skills/aiboom-suno-soundtrack-producer/SKILL.md) | aiboom Suno V6 Soundtrack & Game OST Producer | Produce structured original stereo soundtracks, seamless game loop beds, boss battle themes, cinema tension cues, and commercial music beds with Suno... |
| [`aiboom-interior-design-visualizer`](./skills/aiboom-interior-design-visualizer/SKILL.md) | aiboom Interior Design & Room Restyle Visualizer | Restyle real client room photos via imageUrls across Japandi, Brutalist, Warm Minimalist, and Industrial palettes while strictly preserving... |
| [`aiboom-architecture-exterior-render`](./skills/aiboom-architecture-exterior-render/SKILL.md) | aiboom Architectural Exterior Render & Drone Reveal Studio | Generate photorealistic daylight, blue-hour twilight, and rainy-night architectural exterior visualizations, 4K competition plates, and slow drone... |
| [`aiboom-web-hero-loop-generator`](./skills/aiboom-web-hero-loop-generator/SKILL.md) | aiboom Web Hero Loop & Landing Backdrop Generator | Produce subtle 5-second seamless ambient background video loops and uncluttered web hero still backdrops with WCAG-friendly safe text contrast zones... |
| [`aiboom-poster-typography-studio`](./skills/aiboom-poster-typography-studio/SKILL.md) | aiboom Poster & Editorial Typography Studio | Design film posters, concert flyers, album covers, and book covers with exact legible verbatim typography lock and 4K print-ready delivery via the... |
| [`aiboom-photo-upscale-restore-4k`](./skills/aiboom-photo-upscale-restore-4k/SKILL.md) | aiboom 4K Photo Upscale & Detail-Recovery Pipeline | Run a dedicated pre-print, pre-animation, e-commerce, and photo detail-recovery 4K upscaling pipeline via the aiboom.ai MCP server using image_upscale... |

### Creators, Education, Localization & Automation (11 Skills)

| Skill | Role | Summary |
|---|---|---|
| [`aiboom-faceless-explainer-studio`](./skills/aiboom-faceless-explainer-studio/SKILL.md) | aiboom Faceless Educational Explainer Studio (`60s`) | Produce cohesive 60-second faceless YouTube, Shorts, and TikTok educational explainers for history, science, finance, and tech via the aiboom.ai MCP... |
| [`aiboom-course-lesson-visuals`](./skills/aiboom-course-lesson-visuals/SKILL.md) | aiboom Course & Cohort Lesson Visuals | Create cohesive online course, bootcamp, and cohort visual packs via the aiboom.ai MCP server—including clean chapter title plates, visual metaphor... |
| [`aiboom-kids-storybook-illustrator`](./skills/aiboom-kids-storybook-illustrator/SKILL.md) | aiboom Kids Storybook Illustrator & Bedtime Loops | Illustrate consistent children's picture book character spreads in cohesive watercolor, gouache, or colored-pencil styles plus gentle 5-second animated... |
| [`aiboom-travel-destination-reel`](./skills/aiboom-travel-destination-reel/SKILL.md) | aiboom Travel & Destination Reel Director | Direct golden-hour street-level and aerial travel destination reels via the aiboom.ai MCP server with natural 35mm film texture, unified sunlight color... |
| [`aiboom-fitness-wellness-creator`](./skills/aiboom-fitness-wellness-creator/SKILL.md) | aiboom Fitness & Wellness Creator Pack | Produce authentic daylight gym, running, yoga, and mindfulness visual packs via the aiboom.ai MCP server with biomechanically natural athletic motion,... |
| [`aiboom-event-promo-aftermovie`](./skills/aiboom-event-promo-aftermovie/SKILL.md) | aiboom Event Promo, Speaker Cards & Aftermovie Kit | Build conference, summit, concert, and meetup promo kits via the aiboom.ai MCP server—combining stage-lit energy teaser reels, legible speaker... |
| [`aiboom-csv-batch-video-factory`](./skills/aiboom-csv-batch-video-factory/SKILL.md) | aiboom CSV & JSON Batch Video Factory | Run deterministic CSV and JSON catalog-to-video batch pipelines via the aiboom.ai MCP server with mandatory pre-run credit quote tables, hard credit... |
| [`aiboom-comfyui-higgsfield-bridge`](./skills/aiboom-comfyui-higgsfield-bridge/SKILL.md) | aiboom ComfyUI & Higgsfield Drop-In Bridge | Plan ComfyUI-aiboom node workflows or replace expensive Higgsfield and heavy local VRAM pipelines with direct aiboom.ai MCP keyframe-to-video chaining... |
| [`aiboom-multilingual-ad-localizer`](./skills/aiboom-multilingual-ad-localizer/SKILL.md) | aiboom Multilingual Ad Localizer (10 Markets + Arabic RTL) | Adapt winning video and image ad creatives across EN, RU, ES, PT, JA, KO, DE, FR, TR, and AR markets via the aiboom.ai MCP server—preserving locked... |
| [`aiboom-stock-broll-replacement`](./skills/aiboom-stock-broll-replacement/SKILL.md) | aiboom Bespoke Brand-Matched B-Roll Replacement | Generate bespoke, brand-matched B-roll clips on demand via the aiboom.ai MCP server to replace generic stock footage—matching your A-roll's exact... |
| [`aiboom-podcast-audio-jingle-kit`](./skills/aiboom-podcast-audio-jingle-kit/SKILL.md) | aiboom Podcast Launch, Cover Art & Jingle Kit | Produce a complete podcast launch and episode promo kit in one quoted run via the aiboom.ai MCP server—including crisp 1:1 Apple Podcasts and Spotify... |

---

## Links & Ecosystem

- **Studio & Free Starter Credits:** [https://aiboom.ai](https://aiboom.ai)
- **Live Machine-Readable Prices:** [https://aiboom.ai/prices.json](https://aiboom.ai/prices.json) · [https://aiboom.ai/llms.txt](https://aiboom.ai/llms.txt)
- **Glama MCP Listing:** [glama.ai/mcp/connectors/ai.aiboom/aiboom](https://glama.ai/mcp/connectors/ai.aiboom/aiboom)
- **ComfyUI Nodes:** [tenlyra-ai/ComfyUI-aiboom](https://github.com/tenlyra-ai/ComfyUI-aiboom)
- **Cinema Director Kit:** [tenlyra-ai/claude-ai-cinema-kit](https://github.com/tenlyra-ai/claude-ai-cinema-kit)
