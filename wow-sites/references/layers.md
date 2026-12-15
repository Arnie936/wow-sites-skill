# Image mode: depth instead of film

Use this mode when the request says so: "ohne Video", "nur Bilder", "no video", "images only", or a very small budget. It replaces `film.md`. Everything else in the skill stays: the rules, the kit from `nb3.md`, one named effect per screen, the deploy. No ffmpeg is needed.

Rule 1 becomes **Depth first**: the first screen is one photoreal scene split into layers, and the visitor's scroll and pointer move them at different speeds. Something already moves on first paint: a slow drift of the layers, not a still.

## 1. The hero scene (Nano Banana 3)

One anchor at 4k, 16:9, made for splitting. Two candidates, pick one.

- One clear subject in the middle distance, whole and uncropped, with air around it.
- A deep background: landscape, room, sky, lake. Depth is what the layers sell.
- One or two foreground elements at the edges, partly out of frame: branches, leaves, beans, ice, petals. They give the strongest parallax.
- Nothing overlaps the subject, so the split stays clean.
- Leave calm space for the headline.

Prompt shape: `<subject> in the middle distance of <deep background>, <foreground elements> close to the lens at the left and right edges, slightly out of focus. <light>. Photoreal, 16:9, the subject whole and uncropped, nothing in front of it. No text, no logos.`

For phones, make a 9:16 version with the anchor as reference (`aspect_ratio: 9:16`, prompt: "the same scene, same light and objects, recomposed vertically") and split it as well.

## 2. Split it into layers (Image Decompose)

Higgsfield's `image_decompose` workflow splits one image into a clean background plate and cut-out layers. It costs 2 credits.

```bash
higgsfield generate workflow image_decompose --image-references ./hero.png --mode granular --wait --json
```

- `--mode granular` gives more, finer layers (subject, each foreground element). `standard` gives fewer.
- On the connector route, look for `image_decompose` with `models_explore`. If it is not there, use the CLI for this one step, after asking.
- The result has `background_url`, a full-size plate with the objects removed and the gap filled. It also has `layers`: one PNG with alpha each, with `label`, `x`, `y`, `w`, `h` in pixels of the source image. Download everything into `assets/hero/` and keep the JSON as `assets/hero/layers.json`.
- Look at the plate and every layer. If the plate shows a ghost of the subject, or a cut-out has a halo, decompose again once. If it fails again, recompose the anchor with more space around the subject.
- Sort the layers back to front: plate, subject, foreground. Use the labels and the vertical position (lower and larger means nearer).
- Convert to WebP: the plate at quality 85, the layers with alpha at quality 90, all at most 2400 px wide.

## 3. The stage

Place every layer in percent of the source size, so the stack scales as one picture:

```html
<section class="depth" style="--h: 300vh">
  <div class="stage">
    <div class="frame">
      <img class="layer" data-depth="0"    src="assets/hero/plate.webp" alt="" style="left:0;top:0;width:100%">
      <img class="layer" data-depth="0.45" src="assets/hero/subject.webp" alt="<subject>" style="left:8.85%;top:0%;width:81.5%">
      <img class="layer" data-depth="1"    src="assets/hero/front-left.webp" alt="" style="left:-4%;top:52%;width:38%">
    </div>
    <div class="hero-copy">…headline, one line, the call to action…</div>
  </div>
</section>
```

`left` = x / source width, `top` = y / source height, `width` = w / source width. Hold the stage at the source aspect ratio and cover the viewport with it:

```css
.depth { height: var(--h); }
.stage { position: sticky; top: 0; height: 100vh; overflow: hidden; }
.stage .layer { position: absolute; will-change: transform; }
.stage .frame { position: absolute; left: 50%; top: 50%; aspect-ratio: 16 / 9;
  width: max(100vw, 177.78vh); transform: translate(-50%, -50%); }
```

The images sit inside the `.frame` div, so their percentages refer to the picture and not to the viewport. On phones, swap to the 9:16 set with `<picture>` or a class switch, using `aspect-ratio: 9 / 16` and `width: max(100vw, 56.25vh)`.

## 4. Motion

```js
const stage = document.querySelector('.depth');
const layers = [...stage.querySelectorAll('.layer')];
let p = 0, mx = 0, my = 0, t = 0;
addEventListener('pointermove', e => { mx = e.clientX / innerWidth - .5; my = e.clientY / innerHeight - .5; });
function frame(now) {
  const r = stage.getBoundingClientRect();
  p = Math.min(1, Math.max(0, -r.top / (r.height - innerHeight)));
  t = now / 1000;
  for (const el of layers) {
    const d = +el.dataset.depth;
    const drift = Math.sin(t * .4 + d * 2) * 4 * d;
    const y = -p * 60 * d * d + drift;
    const s = 1 + p * (.06 + .5 * d * d);
    el.style.transform = `translate3d(${mx * -24 * d}px, calc(${y}vh + ${my * -14 * d}px), 0) scale(${s})`;
  }
  stage.style.setProperty('--p', p);
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

- Depth 0 (the plate) moves least, the subject moves in the middle, and the foreground moves most. The foreground grows past the lens and leaves the frame, which is the "flying into the scene" moment.
- Foreground layers get `filter: blur(2px)` for depth of field, rising to `blur(6px)` as they come close: `filter: blur(calc(2px + var(--p) * 4px))`.
- The headline fades and lifts in the first third (`opacity: calc(1 - var(--p) * 3)`). The call to action stays reachable in the header.
- The hand-over: in the last fifth, the stage fades into the colour of the next section, taken from the plate.
- `prefers-reduced-motion`: no drift, no scroll motion, the composed picture as a still.
- Touch devices: no pointer, so the drift carries the life.

## 5. The rest of the page

Without a film, the sections carry more of the wow. Use the image effects in `effects.md` (depth maps, cutouts, glass, pixel reveals) for every screen, as usual. Decompose a second scene if a later screen should also open up in depth, for example the order section. Two depth scenes on one page at most.

## Cost and time

Anchor and 9:16 version at 4k, two decompose runs, the section images: usually 30–60 credits. There is no film to wait for, so the kit is done in a few minutes.
