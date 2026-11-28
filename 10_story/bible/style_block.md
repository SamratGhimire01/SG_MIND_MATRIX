# Style block (v001) — reuse word for word in every prompt

## Image
STRICT STYLE: flat 2D hand-drawn anime illustration, traditional cel-animation look, clean thin ink outlines, flat colour fills with simple cel shading and painted gradients, visible brush texture on backgrounds. Must look like a frame from a hand-drawn 2D animated film.

## Video
STRICT STYLE: 2D hand-drawn anime animation, traditional cel-animation look, clean thin ink outlines, flat colour fills, painted 2D background, limited gentle motion like classic hand-drawn animation. Vertical shot.

## Negative (append to every prompt)
MUST NOT: no 3D, no CGI, no 3D render, no Pixar or Disney 3D style, no Unreal Engine look, no video-game look, no plastic or glossy surfaces, no photorealism, no camera lens effects, no lens flare, no text, no readable signs, no logos, no watermark.

## Drift fix
If a model drifts to 3D, add a first line: `A frame from a hand-drawn 2D animated film, not a 3D render.`

## Format
9:16, 1080x1920, 24 fps (never mix frame rates inside an episode). Night default palette: deep blue-black, amber + electric teal light. Jars always glow amber or teal. Old SGMM palette / "one green element" rule does NOT apply here.

## Rules
- One image model + one video model per series. 3 takes per shot, keep the best.
- Never generate a character from text alone: every character shot uses its reference image (10_story/characters/<name>/).
- Known Google Flow test (28 Nov 2026): genuinely 2D, Arun recognisable over 8 s, follow-then-orbit camera works; problems = face drift, hair volume, body twist/stretched legs mid-turn, grittier-than-anime look. Untested: two characters in one frame, close-ups, Kessler, SIGNAL, other times of day, cost per usable clip.
