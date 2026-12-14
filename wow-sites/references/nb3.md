# Nano Banana 3: generating the site's images

Model id `nano_banana_3` on the Higgsfield connector. Load the tools first with ToolSearch (`generate_image_batch`, `jobs_wait`, `media_upload`, `media_confirm`, `models_explore`). Before the first batch of a session, read the live schema once with `models_explore` action `get`, model_id `nano_banana_3`: parameters change.

## Settings that work

- `aspect_ratio`: 1:1, 3:2, 2:3, 4:3, 3:4, 4:5, 5:4, 9:16, 16:9, 21:9, 4:1, 1:4, 8:1, 1:8.
- `resolution`: 2k by default. 4k for a hero, a panorama, or a sheet that will be sliced. 8k only when the site is about 8k.
- `thinking_level`: medium by default, high for maps, layouts with text, and anything that must match a reference exactly.
- `output_format`: png (webp or jpg for photos you will not edit again; svg for logos and icons).
- `background: "transparent"` needs png or webp, and the prompt ends with "isolated on a completely transparent background".
- `batch_size` 1-4 for candidates of one prompt.
- References: `medias: [{role: "image_references", value: <job_id or media_id>}]`, up to 14. `mask`: white edits, black keeps; the first image reference is the one edited. A value is a job id or an uploaded media id, never a URL.
- Batches of up to 12 requests. Poll with `jobs_wait`. A 2k image takes about 40-90 s. Build the page while they render.
- Local file as a reference: `media_upload` → `curl -f -X PUT --upload-file <file> '<upload_url>'` → `media_confirm`.

## How to prompt

Two to four dense sentences in this order: format and camera, the subject and what it does, surroundings, light and materials, constraints last.

- Describe the scene as facts: who or what, where, what is on the table, where the light comes from. "28mm lens at counter height", "soft even light from a window on the left", "matte black ceramic".
- No quality words: cinematic, beautiful, masterpiece, 8K, film grain, studio lighting. They make the picture plastic or do nothing.
- Negations get drawn. Write "empty street", not "no people".
- Text to render goes in quotes. Keep it short; read every rendered word before using the image. Prefer live HTML text over text baked into a picture.
- Name the palette in every prompt (the site's hex values or colour words), so the whole kit shares one grade.
- End asset prompts with what must not appear when it matters: "plain flat <colour> background, nothing else in frame".

## The kit for one site

Plan the whole list before generating, then submit it in one or two batches.

1. **World anchor**: one hero image at 4k that fixes the product, the place, the light and the palette. Generate 2-4 candidates, pick one. Everything else takes it as a reference with "same product, same light, same colour grade as the reference".
2. **Stage stills** for the film or the scroll build: each is an edit of the previous one ("Change ONLY ..."), so they stay registered.
3. **Section images**: one per section that needs a picture, in the anchor's world. A section with text leading into more text gets a picture instead.
4. **Cutouts**: product and props on transparent, trimmed. Or on a flat backdrop in the section colour or magenta, then keyed locally.
5. **People**, when the site needs trust: photoreal, in the anchor's light. Invented people only.
6. **Icons and marks**: one sheet of 6-12 glyphs in one stroke weight on a flat ground, sliced; or `output_format: "svg"` (named groups and live text; strip the `ns0:` prefix when inlining).
7. **Social card**: a 1200×630 picture generated wide, with the title set in HTML or drawn by code, not by the model. Favicon from a source of 512 px or more.

## What is reliable and what is not

Reliable:
- Aligned edits of one base image (relight, season, day and night, blueprint, cutaway, repaint by hex, add or remove one part). Measured shift 0-1 px.
- Matching a reference's world: 5-15 images from one hero reference came back right on first takes.
- Short text in an image: a brand word, a few numbers.
- Flat backdrops for keying.
- Transparent cutouts with clean alpha.

Not reliable (design around these):
- A new camera angle of the same object: it may come back at the reference angle. Ask for the angle first, then generate the other views from it, or use a Happy Wan turntable.
- The same object or place across separate generations without a reference: wheels, tails, rooms drift. Always pass the anchor.
- Sprite sheets: uneven pitch, frames differ. Use film frames instead.
- Tileable textures: fix locally (crop to the best repeat, cross-fade 7% of the edge; apply the same to its maps).
- Transparent glass: comes back opaque or milky.
- Long small text: illegible. Left and right sometimes swap. QR codes do not scan.
- More than four edits in a chain degrade the image: go back to the base and edit from it.
- A percent layout ("the object takes 30% of the frame") is ignored: crop locally.
- A filtered job: reword once; if it fails again, change the idea.

## Recipes

- **Aligned variant**: "Change ONLY <thing>. Keep the camera, the framing, every object position and silhouette identical." Flip between the two to check; regenerate one that drifted.
- **Consistent set** (dishes, cards, products): generate the first, pass it to the rest: "same camera, same light, same scale as the reference".
- **Parallax layers**: the full 16:9 scene first, opaque. Then each foreground layer with a transparent background and the scene as reference: "Matching the exact lighting, colour temperature and camera height of the reference image: close-up foreground <element> anchored along the <bottom / left / right> edge and bleeding off that edge of the frame, the remaining 70% of the frame completely empty and transparent. Crisp natural silhouette, isolated on a completely transparent background."
- **Exploded view**: "Separate this exact object into its parts, each part floating apart along one axis with clear gaps, same camera and light, isolated on a completely transparent background." Cut into sprites locally.
- **Storyboard for a film**: one 16:9 image, a grid of 6 keyframes of one continuous move, "the same subject and place in every panel, not six different scenes, no text".
- **360 panorama**: 21:9, 4k, jpg: "Seamless 360 degree equirectangular panorama of <place>. Full spherical projection, horizon exactly at mid height, the left and right edges join perfectly." Blend the wrap seam locally.
- **Layout mock of a section** (a board to build from): "Website design mockup, desktop landing page section, <section role>, <ground colour and accent in words and hex>, <type character> typography with the headline '<real headline>', <composition>, clear hierarchy and spacing. No browser chrome, no watermark." One landscape board per section, never one tall page.

## Maps (image in, aligned map out)

Always `thinking_level: high`, png, same aspect ratio as the source, the source as `image_references`.

- **Depth** (white = near): `[TASK: MONOCULAR_DEPTH] Produce a pixel-aligned depth map registered 1:1 to this image in pure smooth grayscale: pure white for the surfaces nearest to the camera, pure black for the farthest surfaces, continuous linear gray gradient in between. Sharp object silhouettes, smooth gradients along receding planes, zero textures, zero original colours, zero shadows, zero text.`
- **Normals**: `[TASK: SURFACE_NORMAL_ESTIMATION] Generate a camera-space 3D surface normal map aligned 1:1 with every pixel of this image (+x right, +y up, +z toward viewer; R = (1 - nx)/2 * 255, G = (1 + ny)/2 * 255, B = (1 + nz)/2 * 255): camera-facing is light blue (128, 128, 255), left-facing pinkish red (255, 128, 128), right-facing teal (0, 128, 128), upward-facing light green (128, 255, 128), downward-facing purple (128, 0, 128). Preserve flat planes, smooth curved surfaces, thin structures and sharp orientation boundaries while stripping away all lighting, shadows and textures.`
- **Roughness**: `Produce a pixel-aligned surface roughness map registered 1:1 to this image, in pure grayscale: black for mirror-smooth glossy surfaces, mid-gray for semi-gloss, white for fully matte rough surfaces. Flat values per material, no lighting, no shadows, no textures, no original colours.`
- **Segmentation** (for hover and click picking): `[TASK: INSTANCE_SEGMENTATION] Produce a pixel-aligned instance segmentation map registered 1:1 to this image: paint every distinct object with its own flat, unique, saturated colour, and each background surface with its own flat colour too. No textures, no shading, no outlines, no original colours.` You may fix colours per object; match by nearest colour, the model drifts a little.
- **Line drawing**: `Produce a pixel-aligned clean line drawing registered 1:1 to this image: thin black contour lines of every object on a pure white background, no shading, no fills, no hatching.`

Depth maps are not metric; whole-scene normals go flat against dark walls; small bright details can be missing from depth.

## Preparing files

- Photos: WebP quality 82-88, at most 2400 px wide. Cutouts: WebP with alpha, trimmed to the alpha bounds. Maps: PNG or WebP quality 95, 1280-1600 px.
- Icons about 256 px, cutouts about 800 px unless they fill the screen.
- Whole site: aim for 14-22 MB of assets, film included.
- Self-host fonts (`@font-face`, `font-display: swap`); hide the headline until its font has arrived.

## Rules

- Invented brands and invented people. No real company, product, logo, celebrity, artwork or game, unless it is the user's own brand and assets.
- The user's own photos and logo always win over generated ones. If they clash with the look, re-grade their photos with an edit; do not replace them with strangers.
- Nothing about the user goes into a prompt.
