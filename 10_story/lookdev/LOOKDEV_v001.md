# Look-dev plan v001 — scenes + character faces BEFORE any video
Order (Samrat, 28 Nov 2026): 1) see how the scenes look, 2) lock character faces, 3) build everything, 4) only then make the video.
Nothing here is generated yet. Approval needed before any credits are spent (Kling had 0.0 credits on 28 Nov).

Every prompt = [drift-fix line if needed] + subject + STRICT STYLE (image) + MUST NOT (see ../bible/style_block.md).
STYLE = "STRICT STYLE: flat 2D hand-drawn anime illustration, traditional cel-animation look, clean thin ink outlines, flat colour fills with simple cel shading and painted gradients, visible brush texture on backgrounds. Must look like a frame from a hand-drawn 2D animated film."
NEG = "MUST NOT: no 3D, no CGI, no 3D render, no Pixar or Disney 3D style, no Unreal Engine look, no video-game look, no plastic or glossy surfaces, no photorealism, no camera lens effects, no lens flare, no text, no readable signs, no logos, no watermark."

## Stage 1 — Scene looks (1 image each, vertical 9:16)
S1 Rain alley: narrow rainy night alley, shop windows full of glowing amber and teal memory jars, tall narrow glass towers with cables and walkways above, wet ground reflections. (strongest asset from the Flow test)
S2 Trade shop interior: small dim shop, shelves of jars, one counter, warm amber lamp, cold teal light from the street.
S3 Rooftop: rain, city of narrow glass towers below, empty, lonely. (hook + ending)
S4 Kessler's office: tall glass office, empty, a long grey coat on the floor, towers outside going dark.
S5 Midnight towers: wide view of towers, thin amber threads running down to one tiny dark window that lights up.
Save to 10_story/lookdev/scenes/S#_v001.png. Samrat picks / corrects each.

## Stage 2 — Character faces (reference sheets)
Per character: front, side, three-quarter, plus 3 expressions. Plain flat background, full body. Save to 10_story/characters/<name>/.
ARUN: "Thin teenage boy, messy dark hair, tired determined eyes, worn mustard-yellow jacket with high collar and zip, dark trousers, brown boots. Character reference sheet: front view, side view, three-quarter view, plain light grey background." + STYLE + NEG
KESSLER: "Tall man in his fifties, slicked grey hair, sharp cheekbones, long immaculate grey coat, thin cold smile. Character reference sheet: front, side, three-quarter, plain light grey background." + STYLE + NEG
SIGNAL (4-6 options, Samrat picks): small round warm wise little-teacher character, soft round shapes, big expressive eye, one glowing teal eye/visor as signature, tiny glasses or cap; original design, NOT like Marvel's Watcher. Variants: (a) round body + tiny glasses, (b) floating orb + cap, (c) lantern-shaped, (d) small owl-like drone, (e) paper-lantern jar-shaped (fits memory jars), (f) tiny hooded teal-eyed robot.
Checks: jacket colour identical in all views; face does not drift; two-character shot (Arun + Kessler) tested separately.

## Stage 3 — Build everything (after faces locked)
shots.json, voice, music, sound, assembly with 08_templates/engine, QC (consistency contact sheet).

## Stage 4 — Make the video (last)

## Tool decision needed (Samrat)
Images: Kling MCP lists Nano Banana 2 (gemini-3.1-flash-image) text/image-to-image and kling-image-v4_0 (needs credits). Reference-based generation = image_to_image with the sheet. Alternative: Google Flow/Whisk where he already tested (he generates, uploads files into the repo). One image model + one video model per series.
