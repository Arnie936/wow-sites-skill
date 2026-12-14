# Effect catalogue

Pick effects by name. A model builds these only when they are named; "make it interactive" returns fades and tilt cards.

Every entry says what the visitor does, which assets Nano Banana 3 or Happy Wan must produce, and how it is built. Each recipe is complete on its own: nothing outside this skill is needed.

Rules for all of them:
- The first frame is complete before any script runs. Nothing waits at `opacity: 0` for a scroll trigger.
- The effect answers input (scroll, pointer, drag, hold). Autoplay loops, fade-ins, marquees and tilt cards are seasoning, never the main effect.
- It plays by scroll alone. Pointer and click add to it; a visitor who only scrolls still sees all of it.
- Touch has an equivalent (drag, tap, or scroll drives it).
- `prefers-reduced-motion` gets the composed final state as a still. No WebGL gets the photo.
- Animate `transform`, `opacity`, `clip-path` and canvas only. Never layout properties.

## 0. Start here

Every screen of the site gets its own effect from this catalogue; no screen is plain text with a picture, and no effect repeats.

The signature set, used on every site:
- **Venom button** (part 5) on the main call to action, in the hero and in the order block.
- **A film effect** (part 1) on the first screen.
- **One glass effect** (4.5): dome lens, droplet or frost.
- **One pixel-pair reveal** (part 2): hold-to-flood, tear, wipe or colourways.
- **One cutout effect** (part 4): exploded view, text ring, parallax, wall or sphere of cards.
- **One particle or physics effect** (3.4, or swinging and springy objects from part 5).

- Proven: story film scrubbed by scroll, product built by scroll, exploded view, hold-to-flood, colourways, material letters, particles, text ring, paper tear, frost veil, glass dome, venom button, curved wall and sphere of cards.
- They run on four kinds of asset: consistent product stills, stage stills that are aligned edits of one another, transparent cutouts, and Happy Wan film.
- Leave out unless asked: custom cursors, magnetic buttons, film grain, preloaders, inertial scroll hijack, giant footer wordmarks, marquees, "how it's made" panels.

## Ranking: take from the top

Effects ordered from the most impressive to the least. Fill the site's screens from the top of this list: the first screen takes rank 1, each next screen takes the highest-ranked effect that fits its content and has not been used. Go below rank 11 only when everything above is used or truly does not fit. Ranks 16 and lower never carry a screen on their own; they are added on top of a ranked effect.

| Rank | Effect | Where it is described |
|---|---|---|
| 1 | Story film scrubbed by scroll, landing on the first section | 1.1 |
| 2 | Object breaks into thousands of particles that reassemble into facts, numbers or the next object | 3.4 |
| 3 | Exploded view with facts on every part | 4.1 |
| 4 | Liquid hold-to-flood between two aligned images | 2.1 |
| 5 | Keyed film with live type behind the moving object | 1.4 |
| 6 | Sphere of cards, curved wall of cards | 4.7, 4.6 |
| 7 | Material letters under a moving light | 3.2 |
| 8 | Glass: droplet refraction, dome lens, frost wiped by the pointer | 4.5 |
| 9 | Text ring orbiting the product | 4.4 |
| 10 | Turntable by scroll or drag; product built by scroll through aligned stage stills | 1.3, 1.2 |
| 11 | Paper tear, depth-ordered time wipe, click to see inside | 2.3, 2.4, 2.2 |
| 12 | Cursor lamp, focus pull, depth parallax with text inside the scene | 3.1, 3.6, 3.5 |
| 13 | Point-cloud flight, tiny town, 3D figure from a still | 3.7, 4.3, 4.8 |
| 14 | Colourways with a price or fact that changes with them | 2.6 |
| 15 | Swinging objects, multi-layer parallax | part 5, 4.2 |
| 16 | Venom button (always present on the main call to action) | part 5 |
| 17 | Before/after slider, cursor x-ray, sticky cards, kinetic type, word-by-word statement, count-up | 2.5, 2.7, part 5 |

## 1. Film effects (Happy Wan on Nano Banana 3 stills)

The strongest sites open on a film that tells the product's story and is scrubbed by scroll. Footage rules, prompts and encoding are in `film.md`.

**1.1 Story film that lands on the first section.** Scroll plays one subject through 4-6 chapters; the last frame is the first interactive section.
- Assets: one continuous 45 s take, or chained clips that share an exact frame (`start_image` / `end_image` from Nano Banana 3 key stills).
- Build: a section about 600-800vh tall with a `position: sticky; height: 100vh` stage inside. Cut the film into ~6 MP4 pieces, fetch each whole as a Blob, give each its own `<video muted playsinline preload="auto">` stacked in the stage. On every animation frame read scroll progress `p` (0-1) through the section, map it to film time `t = p * duration`, show the piece that contains `t` and set its `currentTime`; ease the applied time toward the target (`cur += (target - cur) * 0.18`) so scrubbing is smooth both ways. Posters of each piece's first frame sit under the videos, so a fast scroll never shows a blank.
- Text: one headline of at most 6 words per chapter, white, no panel, each stating a fact that sells; cross-fade by `t`. A thin chapter rail shows progress.
- Opening: before the first scroll, the first 3 s play forward then backward as a loop.

**1.2 Product built by scroll.** Each scroll step adds a part or a stage (dough, bake, glaze, box).
- Assets: stage stills, each an edit of the previous one ("Change ONLY ..."), optionally short Happy Wan transitions between neighbours.
- Build: a pinned stage with the stills stacked; step `i` is revealed by `clip-path: inset(0 0 calc((1 - k) * 100%) 0)` or opacity as its slice of scroll progress `k` runs 0→1. With colour bands: each stage has its own background colour band; the upper image is clipped by the moving band edge, so the product seems to pass through the bands.

**1.3 Turntable.** Scroll or drag rotates the product.
- Assets: one 8 s clip with the same still as first and last frame, extracted to ~120 frames at 1280 px (WebP or JPEG).
- Build: preload every 4th frame first, then the rest; draw `frames[round(p * 119)]` on a canvas, nearest loaded frame if the exact one is missing. Drag adds an offset to the index. Separate frames, not a sprite sheet.

**1.4 Keyed film with the headline behind the object.** Live type sits behind a moving object.
- Assets: a film shot on a flat backdrop in the section colour, which the object does not contain.
- Build: draw the video into a WebGL quad; fragment shader computes the distance of each pixel from the backdrop colour and sets alpha with `smoothstep(0.08, 0.22, dist)`; the HTML headline is placed under the canvas.

**1.5 Single-shot camera journey.** One continuous 15 s take through a place, scrubbed as in 1.1 behind normal HTML chapters.

**1.6 Alpha figure.** A keyed person or object crosses the page.
- Assets: a clip on a flat green backdrop, keyed with ffmpeg (`chromakey`) into a VP9 WebM with alpha; for Safari, the same frames packed as a sprite sheet drawn on a canvas.

## 2. Pixel-aligned pairs (the most reliable thing Nano Banana 3 does)

One base image, then edits with the base as reference: "Change ONLY X. Keep the camera, framing, every object position and silhouette identical." The shift is 0-1 px, so two images can be blended by any mask. In every recipe below both images are stacked in one box at identical size.

**2.1 Hold-to-flood reveal.** A soft blob follows the pointer and shows the second layer (blueprint, night, x-ray, shaded); holding floods the whole frame.
- Build without WebGL: the top image has `mask-image: radial-gradient(circle at var(--x) var(--y), transparent 0, transparent var(--r), #000 calc(var(--r) + 80px))`. Pointer move sets `--x`, `--y`; while the pointer is held, `--r` grows each frame toward the box diagonal, and shrinks back on release. Scroll through the section also drives `--r`, so scroll alone shows the full change.
- A liquid edge: in WebGL, add 2D noise to the distance before the `smoothstep`.

**2.2 Click to see inside.** A wave runs from the click point and settles as a cutaway of the same object.
- Build: as 2.1, with the radius animated once from 0 to full from the click position; in a shader, quantise the edge into dots (`step(0.5, fract(uv * 60))` modulated by distance) for a dotted wave front.

**2.3 Paper tear.** Drag rips the day picture open over the night one; the headline is clipped by the same path.
- Build: 2D canvas. Keep a polyline that follows the drag with random jitter on each point; draw the bottom image, then the top image clipped to the area on one side of the polyline, then a 6 px white stroke with a soft shadow along the line as the paper edge.

**2.4 Season or time wipe ordered by depth.** Drag a dial; near things change first.
- Assets: the pair plus a depth map of the base (see `nb3.md`).
- Build: shader mixes the two images with `smoothstep(d - 0.1, d + 0.1, dial)` where `d` is the depth sample.

**2.5 Before/after wipe.** `clip-path: inset(0 calc(100% - var(--x)) 0 0)` on the top image, a draggable handle setting `--x`; a duplicate of the headline in the second colour is clipped by the same value.

**2.6 Colourways.** Repaint the product by exact hex with aligned edits. Build: stacked images, the chosen one fades in over 300 ms; the price, the name and the page accent change with it. Use it for grades, flavours, finishes.

**2.7 Cursor x-ray.** 2.1 without the hold: a soft circle of fixed radius follows the pointer.

## 3. Map effects (normal, depth, roughness)

Ask for maps with the prompts in `nb3.md`. Always `thinking_level: high`, PNG, same aspect ratio as the source. All are one full-screen WebGL quad with the photo and its maps as textures.

**3.1 Cursor lamp.** The pointer is a lamp over a photo. Shader: `n = normalize(normalMap * 2 - 1)`, `l = normalize(vec3(mouse - uv, 0.25))`, colour = photo × (ambient 0.25 + max(dot(n, l), 0) × falloff by distance). On faces use a wrapped term `(dot + 0.5) / 1.5`.

**3.2 Material letters.** Light rakes across huge letters; click swaps the material (enamel, frost, steel, brass, leather). Assets: the word rendered by Nano Banana 3 in each material as aligned edits, with one normal map. Build: 3.1 on the letters plus 2.6 for the swap.

**3.3 Engraving to metal.** Engraved lines swell into lit metal under the pointer. Assets: a line engraving and an aligned metal relief with its normal map. Build: 2.7 mask between the two, 3.1 lighting on the metal layer.

**3.4 Particles that spell the facts.** A cutout of the product becomes 20-50k points coloured from the image; as the visitor scrolls, the points burst apart and reassemble into a fact set in huge type, then the next fact, then the product again. The pointer pushes points away.
- Assets: one or two transparent cutouts. The facts are live text rendered to an offscreen canvas in the site's display face.
- Build: for every shape (image or text canvas) pick N random opaque pixels and store their positions and colours in a buffer. One WebGL `gl.POINTS` draw with two position and two colour attributes (shape A and shape B of the current scroll segment) and a random seed per point. Vertex shader: `e = smoothstep` of segment progress delayed by the seed, position = `mix(a, b, e)` plus a scatter term `sin(e * PI)` along a per-point direction, plus a push away from the pointer. Each shape holds still for the first and last quarter of its scroll segment so the fact can be read. A pinned section of about 100vh per shape.
- Fallback without WebGL or with reduced motion: the facts as plain large text.

**3.5 Depth parallax and text inside the scene.** Offset the photo's UV by `(depth - 0.5) * pointer * 0.03` for parallax; draw live text into a texture and show it only where its assigned depth is nearer than the scene depth.

**3.6 Focus pull.** Scroll or pointer moves the focal plane: blur radius per pixel = `abs(depth - focus) * maxBlur`, sampled from a pre-blurred copy of the photo mixed with the sharp one.

**3.7 Point-cloud flight.** Several photos with depth maps become point clouds placed along a spline; scroll moves the camera along it.

**3.8 God rays, aurora, heat map.** A procedural shader layer masked by a cutout's alpha or a segmentation map, so the light appears to pass behind objects.

**3.9 Eyes that follow.** Frontal portraits only. Assets: the portrait, an aligned closed-eyes edit. Build: the difference of the two gives the eye region; shift the UV inside that region toward the pointer by a few pixels; blink by cross-fading to the closed-eyes image.

## 4. Cutout and layer effects (transparent PNG)

**4.1 Exploded view.** The object comes apart into parts, each with a label that carries a fact.
- Assets: each part as its own transparent cutout, same light and angle (use the anchor as reference).
- Build: a pinned section ~300vh. Parts are absolutely positioned at their assembled place; each has a travel vector `(dx, dy)` in viewport units and moves by `translate(dx * k, dy * k)` with eased progress `k`. Labels with a thin leader line fade in after `k > 0.6`. On phones the parts stack vertically and labels sit beside them.

**4.2 Multi-layer parallax.** Far scene, mid, near, with a giant title between the scene and the near layer. Each strip is wider than the stage by more than twice its travel; layers move by `translate3d(pointerOrScroll * depthFactor, 0, 0)`.

**4.3 Tiny town.** A ground plate, building cutouts in one style, aligned night edits; small sprites move along road paths and gather at the hovered building, whose card opens.

**4.4 Text ring around an object.** Text orbits the product. Build: each character is an absolutely positioned span with `transform: rotateY(angle) translateZ(radius)` inside a `transform-style: preserve-3d` wrapper that rotates on scroll; the product cutout sits at the centre with `z-index` between the front and back halves (duplicate the ring: one behind, one in front, each clipped to its half).

**4.5 Glass lenses.** Dome: a circular element showing a scaled copy of the image under it (`background-size` larger, `background-position` following the pointer) with a highlight gradient. Droplet: a cutout plus its normal map refracts the background in a shader (`uv + normal.xy * 0.05`). Frost: a blurred, whitened copy over the photo, wiped away where the pointer has passed (accumulate into a canvas mask) and cleared by scroll.

**4.6 Curved wall of cards.** Cards placed around a cylinder: `rotateY(i * step) translateZ(-radius)`, three rows, the wrapper rotating with drag and scroll. A single row shows too little at once.

**4.7 Sphere of cards.** Cards on a Fibonacci sphere (`y = 1 - 2i/n`, `r = sqrt(1 - y²)`, `θ = i × 2.39996`), far cards blurred and dimmed by z; clicking a card animates it from its place to the open state (first-last-invert-play).

**4.8 3D figure from one still.** A Nano Banana 3 still goes through an image-to-3D model to a GLB; its vertices are drawn as points that morph between shapes. Needs three.js.

## 5. Pure code effects

- **Venom button**: the button and 3-5 spring-driven blobs share an SVG goo filter (`feGaussianBlur stdDeviation="10"` then `feColorMatrix` with alpha row `0 0 0 20 -10`); blobs stretch toward the pointer. In the accent colour, never black.
- **Swinging objects**: tags, labels or cards hang from a line as damped pendulums (`angle += vel; vel += (-angle * 0.03 - vel * 0.06)`), pushed by the pointer passing and by scroll speed.
- **Scroll-driven mask reveal**: the page opens inside giant type or a shape; scroll expands it to full bleed with `clip-path`.
- **Image opens from a rounded window to full bleed** (`clip-path: inset(... round ...)` on scroll).
- **Pinned horizontal rail** through a wide panorama or a row of plates; cards ride the rail.
- **Sticky stacking cards**, 3-6, the previous one scaling to 0.92 as the next arrives.
- **Kinetic type**: per-character stagger, a variable-font axis on scroll.
- **Statement lit word by word** on scroll.
- **List rows with a picture that follows the cursor.**
- **Count-up numbers**, only for true facts.
- **Bespoke buttons**, one per call to action instead of a site-wide pill: an arrow travelling a drawn path, a label that slides apart, a ticket whose perforation tears on hover, a stamp that presses on `:active`, corner brackets that close around the label.
- **Page-wide colour grading**: one SVG `feColorMatrix` filter on the page root, its values swapped per look.
- **One dissolve line that re-skins the whole page**: two themes stacked, the top clipped by a line that follows scroll.

## 5b. Real-time 3D and video (three.js)

Use when the product must be handled live, not just watched.

- **Frame sequence with neighbour-frame blending**: draw frame `floor(f)` and frame `ceil(f)` with alpha `fract(f)` for smooth slow scrubbing.
- **Scrub of a real video by scroll or drag**: encode with every frame a keyframe; never set `currentTime` while a seek is pending (wait for `seeked`, then apply the latest target).
- **Sticky deck with a one-gesture pager**: full-screen panels, one wheel or swipe gesture moves exactly one panel.
- **3D models anchored to DOM boxes**: one fixed canvas; each frame read the box's `getBoundingClientRect()` and set the renderer viewport and scissor to it, so models scroll with the layout. The same trick serves a shop grid of live models from one canvas.
- **3D phone with a real DOM screen**: the screen is live HTML in a CSS 3D layer matched to the model's camera, between the model's back and front.
- **Film inside the wordmark**: video as a texture masked by the logo shape, distorted by a pointer flow map.
- **Variable-font reveal**: weight or width axis animated per character as it enters.

Lessons:
- 3D must look real. A plain render restyled by an image model, then video from that still, reads as real; a raw render reads as a toy.
- After a `<video>` has played, Chromium can drop animation to 30 Hz: ship ambient loops as animated WebP or frames when the page also runs WebGL.
- Hotspots only on parts that really open. A transition ends exactly on the resting pose.
- A loop that does not close: encode it forward then reversed.
- Titles and end cards are HTML, never drawn by the video model.

## 6. Which effect for which site

| The site sells | First beat | Second beat |
|---|---|---|
| A physical product | 1.2 built by scroll, or 1.3 turntable | 4.1 exploded view with facts |
| Food, a cafe, a bakery | 1.1 story film (field to table) | 2.6 colourways, 4.5 frost or dome |
| A place (hotel, rink, venue, real estate) | 1.5 camera journey | 2.4 time-of-day wipe, 4.2 parallax |
| A service with a process (solar, repairs, movers) | 1.1 story film of the job | 2.1 or 2.2 "see how it works" with real numbers |
| Software, a platform | 1.4 keyed film, 3.4 particles | 5 kinetic type, sticky cards |
| Fashion, objects, a gallery | 4.6 curved wall or 4.7 sphere | 3.2 material letters |
| A site that must convert first | one calm film or still hero, then section patterns from part 5 | one informative interactive (calculator, before/after) |

The table gives the two strongest beats; the remaining screens take other effects from the signature set. Tie each effect to a fact, a choice or an action.

## 7. Implementation contracts

- Static sites: hand-written scroll binding with `requestAnimationFrame` reading a cached progress value; one easing family for the whole page.
- With libraries: Lenis bridged to GSAP (`autoRaf: false` + `gsap.ticker`), `scrub: 0.5-1`; pinned sections start at `"top top"`; `pinSpacing: false` when the next section should slide over. Never a second scrub timeline on the same media.
- Frame films: preload every Nth frame, paint frame 1 at once, stream the rest, draw the nearest loaded frame. Phone gets its own centre-cropped set.
- WebGL: initialise when the section nears the viewport, pause off screen, cap device pixel ratio at 2, cut point counts on phones.
- Debug hooks through URL options (`?freeze=0.2`) so states can be screenshotted.
