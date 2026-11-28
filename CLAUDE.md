# SG MIND MATRIX — working repo

Faceless, cinematic AI documentary + education channel (YouTube first, X second).
Philosophy **THEN → NOW → NEXT**. Central message: **THE WORLD IS BEING REWRITTEN BY INTELLIGENCE.**

Read first: `01_brand/SGMM_Brand_Bible.md` (look + truth; it wins on appearance) and `01_brand/SGMM_Master_Plan_v2_summary.md` (channel strategy).

## Non-negotiables
- Logo: use `01_brand/logo/svg/SGMM_mark_green.svg` exactly. Recolour only via `fill` (#00E676 / #F2F5F3 / #050807). Never redraw, glow, gradient, outline, rotate or stretch. Always render to PNG and look before shipping.
- Palette only: Matrix Green #00E676 · Void Black #050807 · Signal White #F2F5F3 · Deep Forest #0B3D2E · Archive Amber #FFB547 (+ Fog #7C8A84 for secondary text). Tokens: `01_brand/tokens/`.
- Story code: THEN = amber (Editorial Collage) · NOW = white (Manim-style) · NEXT = green (Flow Field). One act, one style. Titles = International Typographic Style.
- Fonts: Space Grotesk Bold (titles), JetBrains Mono (labels/captions/data).
- One green element per frame. No Matrix code rain, no neon, no CRT, no tech-glow.
- Faceless: no face, no real name, no college lanyard, no personal browser profile, no other creators' watermarks.
- Editorial: every claim sourced; no fabricated stats, screenshots or footage; AI imagery never shown as real history.
- SIGNAL is pre-rig: never call it animation-ready; every video must work without it.
- Motion work: storyboard (3–5 options per scene) before building; first build is a draft; verify the decoded MP4 (H.264, yuv420p, AAC). Keep HTML/JS source beside the MP4.

## Layout
`01_brand 02_channel 03_signal 04_video_projects/EP###_slug/{script,research,footage,edit,export,storyboard} 05_audio 06_research 07_scripts 08_templates 09_exports 10_assets/{3d,images}`
Naming: `SGMM_EP###_{asset}_v###.ext`.

## Video production
Before starting and before sending anything, check `.claude/skills/sgmm-quality-gates/SKILL.md` (all of Samrat's rules, mapped to the pipeline). Write every script with `.claude/skills/sgmm-scriptwriting/SKILL.md` (hook, but/therefore, loop ending, 2 options). Follow `.claude/skills/sgmm-video-production/SKILL.md` for every SGMM video and `.claude/skills/sgmm-publishing/SKILL.md` when posting: Samrat's approved look, hands/keyboard, screens mapping, the Sufi tension score and the render pipeline. Record new preferences there.

## Style library
Extra explainer styles (recoloured to SGMM): `08_templates/styles/STYLE_LIBRARY_v001.md`.

## Cadence
3 X videos every day (SHIFT / TIP / LOG) + 1 long-form every Saturday: `07_scripts/CADENCE_SGMM_weekly_v001.md`.

## Roadmap
Where the channel is going (phases): `07_scripts/ROADMAP_SGMM_v001.md`. Phase 1 = 3 videos/day before anything new.

## Niche
Main teaching niche: "Under the Hood" — how AI actually works inside: `07_scripts/IDEA_niche_under_the_hood_v001.md`.

## Parked ideas
- **Video pipeline** (Shorts + long-form, scene-plan JSON + reusable engine): design in `07_scripts/PIPELINE_SGMM_video_v001.md`; problems, fixes, approval gates, phone (realme 11 Pro 5G + Open Camera)/Mac setup, CapCut-only editing in `07_scripts/PIPELINE_SGMM_video_v002_analysis.md`.
- **SGMM Studio app** (research + analytics + scheduling + comments + Video Lab pipeline): full spec, research and build order in `07_scripts/IDEA_SGMM_Studio_app.md`. Read it first when Samrat says "let's build the Studio/app/pipeline".

## NEW DIRECTION (28 Nov 2026) — story channel
Samrat pivoted to a 2D anime-noir sci-fi anthology ("anything can be traded for a piece of yourself"). For story episodes this OVERRIDES the old Brand Bible look, palette, "one green element" and Pop Explainer rules. Do not delete old SGMM files.
Bible: `10_story/bible/{world,characters,style_block,story_shapes}.md`. Episodes: `10_story/episodes/E###/`. Script gate first (`anthropic-skills:sgmm-script-doctor`); no pixels before Samrat approves script; no credits spent without approval. One image model + one video model per series; 3 takes per shot; always use character reference images. Kling MCP is connected but had 0 credits (28 Nov).
