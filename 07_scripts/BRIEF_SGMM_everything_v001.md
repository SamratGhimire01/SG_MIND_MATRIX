# SG MIND MATRIX — the whole channel in one brief (v001, 28 Nov 2026)

Paste this into any chat so it understands the channel before suggesting changes. The source files are in GitHub (`SamratGhimire01/SG_MIND_MATRIX`, branch `claude/trusting-keller-uztrn7`); this file summarises them.

---

## 1. What the channel is
- **Name:** SG Mind Matrix (SGMM). Faceless, cinematic AI documentary + education channel. **YouTube first, X second.**
- **Central message:** "THE WORLD IS BEING REWRITTEN BY INTELLIGENCE."
- **Philosophy:** **THEN → NOW → NEXT.** Every topic shows how it was before AI, how it works now, and what may come next.
- **Identity line:** "See how the world is changing. Then learn to build with it."
- **Promise:** every video, you understand the world a little better and can do one new thing.
- **Mood:** late night, green glow, calm and trustworthy. Premium, not hype. Not a generic AI news account.
- **Main teaching niche (from Nov 2026):** **"Under the Hood"** — how AI actually works inside (what happens after you press Enter, how a self-driving car sees, how the feed picks your next video…). Unlimited topics: every AI product is an episode.
- **Owner:** Samrat (stays anonymous — no face, no real name on screen).

## 2. The look (brand rules)
- **Logo:** the SG mark SVG `01_brand/logo/svg/SGMM_mark_green.svg`, used exactly. Only green, white or black. Never redraw, glow, gradient, outline, rotate or stretch.
- **Palette only:** Matrix Green `#00E676` · Void Black `#050807` · Signal White `#F2F5F3` · Deep Forest `#0B3D2E` · Archive Amber `#FFB547` · Fog `#7C8A84` (secondary text). **No red, no yellow, no blue/pink/lilac.**
- **Colour code:** THEN = Amber · NOW = White · NEXT = Green.
- **One green element per frame** (the key thing: the answer, the hero number).
- **Fonts:** Space Grotesk Bold (titles) · JetBrains Mono (labels, captions, data). STIX only for math.
- **Banned looks:** Matrix code rain, neon, CRT/terminal, tech-glow, synthwave/vaporwave, crude doodles.
- **Thumbnails:** International Typographic (Swiss) style — void black, faint grid, one accent disc, huge flush-left headline (max 3 lines, one word highlighted), mono kicker top-left, SG mark bottom-left. 3 options per video + a vertical cover; must read at phone size.
- **SIGNAL** (the robot guide character): designed, but not rigged — never call it animation-ready; every video works without it.

## 3. Truth rules (never broken)
- Every claim sourced; every number checked at its **original** source; sources listed in the video's `research/` folder.
- A single study is captioned "one study". Forecasts say "may". No hype words ("SHOCKING", "INSANE").
- No fake stats, screenshots or footage. AI images never shown as real history.
- Product names in text are fine (ChatGPT, Claude, Gemini); **no logos or look-alike logos** without permission.
- Disclose AI/synthetic content where YouTube asks.

## 4. What we make (formats)
| Format | When | What | Length |
|---|---|---|---|
| **SHIFT** | morning | One thing AI changed: Then → Now → Next (e.g. X001 "The End of the Click", X004 "Trust Gap") | ~25–45 s |
| **UNDER THE HOOD** (took the TIP slot) | afternoon | How one AI thing works inside, 3–5 steps (e.g. X005 "After you press Enter") | **45–60 s**, ends on the catchphrase **"Now you see the code."** |
| **LOG** | evening | Build-in-public: what was built/learned today, real screen capture + cards | ~20–40 s |
| **Long-form** | Saturday 7:45 pm Nepal | "Under the Hood" deep dive, 8–15 min | Phase 2 (not started) |

- All vertical **1080×1920, 60 fps** for Shorts/X. Captions burned in (most watch muted) + a clean no-caption version + stems.
- **Cadence:** 3 videos a day (SHIFT + UNDER THE HOOD + LOG) made as one daily batch. **Phase 1 = only this, until 7 days in a row ship on time.** Then Phase 2 (Saturday long-form, more styles), then Phase 3 (SGMM Studio app).

## 5. How a video looks and sounds
- **Build style for every format now: "Pop Explainer".** Caption builds word by word in sync with the voice; every spoken key noun pops in as a component on that word, each with its own sound; a new pop every 0.5–1 s; a new idea every 3–5 s; dark ↔ light background flips; whip/zoom transitions; TWIST sticker; concept title card ("This is called…").
- **No dead frames:** something moves with its own sound at least every 1.5–2 s (QC fails any 2.5 s stretch with no motion and no sound hit). No generic "heartbeat" filler — fill holds with real components (tags, cards, counters, ✓, ≠, ?).
- **Style library (8 looks, recoloured to SGMM):** Editorial Collage (THEN), Constructivist poster (THEN), Manim math (NOW), Papercraft, Origami, Claymation (tips), Voxel island (build logs), Y2K Chrome (NEXT, rarely). One act = one style; styles change only at the cut between acts.
- **EP000 studio look (the first episode):** 2D person seen from behind in a chair, three screens (left THEN amber, top NOW white, right NEXT green), short chunky hands coming from below, index finger on a green Enter key, logo rising from the dark, blackout "NEW EPISODE · EVERY SATURDAY".
- **Music:** original tracks only (no samples, no Content ID risk). The spooky "Sufi tension" score was EP000's; for daily videos Samrat wants **energetic, motivating** music — originals written in the style of his references: `sgmm_signal` ("Signal Mix", 112 BPM electronic + ney hook), `sgmm_snap`, `sgmm_startline`, `sgmm_arena`.
- **Mix:** voice always on top (music ducks +15 dB; voice ≥ +13 dB over music + effects); effects audible but ≥ 6 dB under the voice; −14 LUFS, ≤ −1.5 dBTP.
- **Voice:** originally Samrat's own phone recordings (crisp "big" voice chain). Day 001 (X004–X006) used **ElevenLabs** takes — decide which is the channel default.

## 6. How a video is made (the pipeline)
Runs in the **Mac session** (Claude Code on the Mac mini, opened from the phone via Remote Control). Start it with:
`cd ~/Document/SG_MIND_MATRIX && env -u ANTHROPIC_BASE_URL -u ANTHROPIC_MODEL ~/.local/bin/claude remote-control`

1. **Idea** — new topic every time (never repeat EP000's library → search → ask). Research and verify sources.
2. **Script** — written with the scriptwriting skill: hook in the first 3 s (topic + tension in line 1 *and* frame 1), every beat joined by "but"/"so", one hero number, one idea per line. **Always 2 options.** Samrat approves.
3. **Storyboard** — **3 options per scene** on a preview page; Samrat picks; **no render before his OK.**
4. **Voice** — line list; record (or generate) the voice; files go to the Mac's `SGMM_Inbox` (LocalSend/USB-C).
5. **Build** — a small `scenes.json` plan drives the reusable engine (`08_templates/engine/`): `sgmm build` splits and times the voice, renders the scenes, adds music and sound, applies the voice chain and mix.
6. **QC** — `sgmm qc`: frames/codecs, loudness, voice level per line, caption sync ±0.1 s, no dead stretches, contact sheet (one green per frame). Only sent to Samrat when every gate is green.
7. **Package** — `sgmm package`: SRT captions, 3 thumbnails + vertical cover, posting kit (title, description, tags, hashtags, X post) into `09_exports/`.
8. **Post** — YouTube 7:45 pm Nepal; X a little later with the native video and the YouTube link in the first reply.
9. **Learn** — log 24 h numbers in `06_research/analytics.md`; update the skills with what worked.
Rules: apply notes exactly and only what was asked; commit and push after each step; record every new preference in the skills.

## 7. Posting rules
- **YouTube Shorts:** title keyword first, ≤ 60 chars, no hashtags in the title; description: keyword sentence + Then/Now/Next lines + channel line + "Script and voice… AI tools assist" disclosure; 3–5 hashtags at the end incl. `#Shorts`; 10–15 tags; SRT uploaded; Science & Technology; not made for kids.
- **X:** upload the video natively; 0–2 hashtags; YouTube link only in the first reply; reply to every comment.
- Pinned comment = one open question.

## 8. Samrat's setup
Mac mini M4 · phone realme 11 Pro 5G with Open Camera · phone mic (no mic purchase) · CapCut only for editing · LocalSend/USB-C for transfer · faceless (possibly a plain matte mask, rarely).

## 9. Where things stand (28 Nov 2026)
- Done: EP000 (posted), X001–X003 (SHIFT, packaged), Day 001 batch X004 SHIFT "Trust Gap", X005 Under the Hood "After you press Enter", X006 LOG "sound study" (QC pass).
- Built: pipeline steps 1–3, Pop kit, format templates (SHIFT/TIP/LOG), music tracks, 8 reference styles saved.
- Not started: Saturday long-form, SGMM Studio app, analytics logging (table is still empty).

## 10. Open points worth deciding (inconsistencies in the files)
- **Voice:** Samrat's own voice vs ElevenLabs — the brand bible says "script and narration are human".
- **Screens mapping:** the master plan says Philips right = NOW, Himstar above = NEXT; the production skill says top = NOW, right = NEXT.
- **Claymation:** banned in the brand bible's style list but included in the new style library.
- **Endings:** SHIFT/LOG loop seamlessly; Under the Hood ends on "Now you see the code." — keep both?
- **Music:** EP000's Sufi score vs the new energetic tracks — which is the channel's "sound"?
- **Analytics:** no numbers logged yet, so nothing is learned from posts so far.

## Key files
`CLAUDE.md` (rules) · `01_brand/SGMM_Brand_Bible.md` · `01_brand/SGMM_Master_Plan_v2_summary.md` · `.claude/skills/sgmm-quality-gates/` · `sgmm-scriptwriting/` · `sgmm-video-production/` (+ `POP_EXPLAINER.md`) · `sgmm-publishing/` · `07_scripts/ROADMAP_SGMM_v001.md` · `07_scripts/CADENCE_SGMM_weekly_v001.md` · `07_scripts/IDEA_niche_under_the_hood_v001.md` · `08_templates/styles/STYLE_LIBRARY_v001.md` · `08_templates/engine/README.md`.
