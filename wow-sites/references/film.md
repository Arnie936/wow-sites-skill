# The film: Happy Wan on Nano Banana 3 stills

Model id `happy_wan` on the Higgsfield connector (2-45 s; 480p, 720p, 1080p; ratios 21:9, 16:9, 4:3, 1:1, 3:4, 9:16; roles `start_image`, `end_image`, `image_references`, `video_references`; modes generate, video_edit, video_extend). Read the live schema with `models_explore` before the first call.

Settings every time:
- `resolution: "1080p"`. The default is 720p; set it explicitly.
- Two versions of every film: 16:9 for desktop and 9:16 for phones. A cropped 16:9 film leaves a colour band on a phone.
- A start image cannot be combined with reference media. Decide per clip: frames (start and end) or references.
- `generate_audio: false` for a film that is only scrubbed. Turn it on only when the same film is also delivered as a video.
- Get the price with `estimate_video_cost` and state the total for the film in one line. Do not run blind retakes.
- Two takes of a clip, then pick. Do not chain a third without changing the prompt.

## Which film

| Shape | When | How |
|---|---|---|
| **One-take journey** | a story about one subject: bee to jar, olive to bottle | one 45 s take from text, cut into pieces at the real scene changes |
| **Chained legs** | exact products or places that must match the site's stills | Nano Banana 3 key stills; each leg has `start_image` and `end_image`; neighbours share a frame |
| **Product built by scroll** | a thing assembled or cooked in stages | stage stills that are aligned edits of each other; short legs between neighbours |
| **Turntable** | one product seen from all sides | one 8 s clip, the same still as first and last frame |
| **Single hero move** | a calm client site | 5-15 s push-in or orbit from the hero still |

## Rules for the film

- The site opens on moving picture. No frozen first frame: the first 3 seconds of the film are almost still and loop forward and backward until the visitor scrolls.
- One subject carries the whole film. Every transition happens through the movement of that subject (it flies into the hive, the camera falls along the stream of honey). No cuts, no wipes, no dissolves.
- The film is part of the site: its last seconds show the product alone on a plain field in the brand colour, and the next block starts on exactly that colour. The last frame is the first interactive section.
- The first frame is the hook. Something is already happening in it.
- No text, letters, numbers or logos inside the picture. All words are HTML.
- No people in the hero unless the site is about people; hands and crowds are where generation breaks (three hands, wrong scale).
- Physics must hold: check scale, counts of hands and wheels, surfaces that shimmer, liquids that flow upward.

## The one-take prompt

Facts only, timecodes, a short list of actions per segment. Shape:

```
One continuous unbroken 45-second shot, no cuts. <What kind of picture: photoreal macro nature film in golden morning light>. The camera follows ONE <subject> the whole way. Wide 16:9 frame: the subject stays in the center of the frame.
0-3s: <the subject, close, almost still; the camera drifts very slowly>.
3-9s: <it starts moving; where the camera is; what passes the lens>.
9-15s: ...
15-21s: ...
21-27s: ...
27-33s: ...
33-39s: ...
39-45s: The camera settles to a centered product shot of <the product>, standing alone on a seamless plain <brand colour> surface with a matching plain background, soft light. It holds still.
Style: photoreal, one continuous unbroken take with no cuts and no dissolves; a smooth flying camera; every transition happens through the movement of the subject itself. Exposure and white balance locked, no flicker. No people. No text, no letters, no numbers, no logos, no labels, no watermarks anywhere in the picture.
```

For 9:16 change one sentence: "Vertical 9:16 frame: the subject stays in the center of the tall frame and is close enough to fill most of its width."

One or two actions per segment. More, and the model invents its own or leaves them unfinished. Do not use quality words.

Accept a take only if: it is one continuous shot; the first 3 s are almost still; the last 6 s are the product alone on the plain brand colour.

## Chained legs

- Generate the key stills with Nano Banana 3 from the world anchor. Keep neighbouring stills close: same subject, a camera that moved a step, not a jump. Far-apart key frames make the model dissolve between them instead of moving the camera.
- Leg N ends on the still that leg N+1 starts on. For exactness, extract the actual last frame of the finished leg and use it as the next `start_image`.
- The final second of each leg settles into the slow drift the next one begins with.
- Prompt each leg with the camera path only: where the camera is, what it passes, where it ends.

## Footage that scrubs well

The page plays the film forward and backward at scroll speed and holds any frame as a still.

- One continuous move at a steady speed, gentle ease at both ends.
- The subject centred, clean space around it where the words sit.
- Start differs from end.
- Locked exposure, little motion blur.
- Good: an object orbiting, an assembly, a macro travelling along a surface, a transformation, a flight through. Bad: fast pans, handheld shake, busy bright backgrounds behind text.

## Cutting and encoding

ffmpeg. Raw clips come as HEVC: always re-encode.

1. Make a contact sheet, find the real scene changes, cut the film into 4-6 pieces exactly on those frames.
2. MP4 pieces for scrubbing:
   - desktop: `-an -c:v libx264 -preset slow -crf 22 -pix_fmt yuv420p -g 8 -keyint_min 8 -sc_threshold 0 -movflags +faststart`
   - phone: `-an -vf "scale=720:-2" -c:v libx264 -preset slow -crf 25 -pix_fmt yuv420p -g 4 -keyint_min 4 -sc_threshold 0 -movflags +faststart`
   - The short keyframe interval is what makes seeking smooth in both directions. Each file under 25 MB; all desktop pieces under 32 MB together, phone under 16 MB.
3. Or frames for a canvas (short films, keyed films, turntables): `-vf "fps=12,scale=1280:-2" -c:v libwebp -quality 72`. 36 frames per transition, 60 per act, 120 for a turntable. A second, centre-cropped set for phones.
4. Posters: the first frame of each encoded piece, cut from the encoded file.
5. Opening loop: the first 3 s forward then reversed, as one looping muted `<video>` that is in the served HTML.

## Binding to the page

- The host ignores Range requests: fetch each clip whole as a Blob and seek inside it. Keep visited clips for reverse scroll.
- The engine cuts hard between pieces, so neighbours must share a frame. Give the last piece a frozen tail or `padding-bottom: 100dvh`, or the page jumps.
- Frame canvases: paint frame 1 at once, preload every Nth frame, stream the rest, draw the nearest loaded frame. The hero must survive a 3-second fast scroll with no blank frames.
- Words over the film: white, large, bottom left, no card or panel behind them, only a soft wide shadow. One line per scene, each a fact, plus one call-to-action button on the first scene.
- Chapters stay in the document as ordinary headings, in reading order.
- Reduced motion: no video fetched; posters and the copy as a normal page.
- A film that will not scrub on the visitor's device falls back to a muted autoplay loop with a poster.
