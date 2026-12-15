---
name: wow-sites
description: Build websites that open on a film and feel like real, converting sites - images from Nano Banana 3, video from Happy Wan, both on Higgsfield. Covers the taste standard, the asset kit, the scroll-scrubbed film and a catalogue of named interactive effects. Use for any request to make, redo or improve a website, landing page, shop page, promo or showcase site, a site for a client or a local business, a "wow" site, a site from a reference site or video, or a site prompt.
---

# Wow sites: Nano Banana 3 + Happy Wan

A site made with this skill is wow and clear at once. It opens on moving picture, tells one story about one object, lets the visitor do things that carry real information, uses very few words, and still reads as a working site that would sell. If it is only impressive, or only clear, it has failed.

Images: `nano_banana_3`. Video: `happy_wan` at 1080p. Both on Higgsfield (CLI or connector). A model the user names in the request wins.

## Reference files

Read the one the step needs; do not load all of them up front.

| File | Read it when |
|---|---|
| `references/setup.md` | at every start, before anything else |
| `references/taste.md` | before deciding anything about the site, and again before the final look |
| `references/effects.md` | choosing the effect for every screen |
| `references/nb3.md` | before the first image prompt |
| `references/film.md` | before the first video prompt, and when cutting and encoding |
| `references/layers.md` | image mode ("ohne Video", "nur Bilder", "images only"): replaces `film.md` |
| `references/deploy.md` | when the site is built and ready to ship to Supercomputer |

## The seven rules

1. **Film first.** The first screen is moving picture with something already happening to the product. No preloader, no intro slide, no frozen frame. In image mode (see `references/layers.md`) this becomes **depth first**: one scene split into layers that scroll and pointer move apart.
2. **One object, one story.** One subject carries the film and the page; transitions come out of its movement. The film's last frame is the first section.
3. **Few words, full clarity.** About 160 words in all. No sublines, no labels above headlines, nothing under 12 px. After five seconds the visitor can say what the business is.
4. **Every screen has a wow effect.** Each screen carries its own named effect from the catalogue, driven by the visitor, and no two screens use the same one. A screen with only text and a picture is unfinished. Each effect also carries a fact, a choice or an action.
5. **A real site.** Header with anchors, prices or offer, proof, FAQ in the site's own style, a way to order or book, footer. 5-9 screens.
6. **Its own face.** Palette from the hero image, light by default, one accent, an elegant readable typeface the last site did not use, its own text placement and block order.
7. **Fast.** One batch of assets, one check pass, ship to Supercomputer, then improve on the live site.

## Workflow

### Before anything: connect Higgsfield

Follow `references/setup.md` at every start, without being asked. If Higgsfield is already connected (CLI or connector), this is one free check. If not, it walks the user through account, plan (sign-up link: https://higgsfield.ai/ab/bsiify) and the CLI setup. On the CLI route, use the command table in `setup.md` wherever the references name a connector tool.

### 0. Ask for the language

Unless the request already names it, ask one short question once the setup is done: which language the site should be in. Offer German first, then English, then another language. The request's own language is not the answer: a German request can want an English site.

For a German site:
- `<html lang="de">` and `hyphens: auto` on headlines, so long compound words break on a phone instead of running off the screen.
- Address: "du" for shops, cafés, food and lifestyle brands; "Sie" for law, medicine, finance, trades and B2B. One form across the whole page.
- German conventions: „…“ quotation marks, prices as „12,90 €“, dates as 14.12.2026, times as 9–18 Uhr.
- Fonts must carry ä, ö, ü and ß; read them once in the hero headline at full size.
- The word budget stays at about 160. German runs longer, so cut harder.
- German filler is banned too: „revolutionär“, „nahtlos“, „auf das nächste Level“, „ganzheitlich“, „innovativ“.

### 0b. Ask what is missing

Before planning, check the request for these six points. Ask only about the ones it does not answer; if all six are there, ask nothing and start.

0. **Film or images only:** a scroll film made with Happy Wan, or only Nano Banana 3 images with the layered depth hero from `references/layers.md`? Give the rough cost with it, in Higgsfield credits: with film about 350–450 credits per site (two 1080p films make up most of it), images only about 30–50 credits. Images only is also much faster and needs no ffmpeg. "ohne Video", "nur Bilder" or "images only" in the request answer it. Default: film.
1. **What is sold:** the product or service, as concretely as possible.
2. **The one action:** order, book, call or enquire, plus the detail that makes it work (for example "pre-order until 6 pm for the next morning").
3. **Real facts:** prices, opening hours, address. Without them you invent fitting ones.
4. **Images:** should everything be generated, or are there own photos and a logo? If there are, the user puts them in the project folder.
5. **Look:** light with one accent colour is the default. Dark only if wanted.

Rules:
- Put all open points in one message, in the user's language, short and numbered. Give the default for each in brackets, so "passt so" or "go" is a full answer. If the language question from step 0 is also open, ask it first in the same message.
- In Claude Code, the question tool (AskUserQuestion) works well for points 0, 2, 4 and 5, which have fixed options. Put point 0 first, because it decides the most. Points 1 and 3 need free text.
- One round only. Whatever the user leaves open after the answer, decide yourself with the defaults: film, invented facts that fit the business, generated images, a light look.
- In the final report, name every fact you invented (prices, hours, address, names), so the user can replace them before the site goes to real customers.
- If the user brought photos or a logo, read them before the kit. They win over generated images (see `nb3.md`).

### 1. Decide the site

Before generating, settle in your head (no document): what the business sells, the one action the visitor should take, the one object the film follows, the effect for every screen by name and the fact each carries, the palette and the typeface, the 5-9 screens with their exact copy.

- A reference site or video: take its structure and level of finish; colour and type stay the new site's own unless told to repeat them.
- A redo: keep exactly what was named to keep; change nothing that was not complained about.
- Several sites at once: give each its own palette, type, flow, text placement and features, then one agent per site.

### 2. The kit (Nano Banana 3)

Follow `references/nb3.md`.

1. The world anchor: one 4k hero image, 2 candidates, pick one.
2. Everything else with the anchor as reference, in one batch: film stills or stage stills (aligned edits), section images, cutouts, people where trust needs them.
3. Look at every result before using it. Two rounds per asset at most, then change the design.

### 3. The film (Happy Wan)

In image mode, skip this step and build the layered hero from `references/layers.md` instead.

Follow `references/film.md`. Always 1080p, a 16:9 and a 9:16 version, submitted together. Accept a take only if it is continuous, starts almost still and ends on the product alone on the brand colour. Cut on real scene changes, re-encode to H.264 with short keyframe intervals, make posters and the opening loop.

Start the film as soon as the anchor exists and build the page while it renders.

### 4. Build

Static HTML, CSS and vanilla JS by default. Top to bottom:

1. The film block: opening loop in the served HTML, pieces bound to scroll both ways, one white line per scene with no panel behind it, the call to action on the first scene.
2. The hand-over: the next block starts on the film's last colour.
3. The sections, each with its own named effect from `references/effects.md`, each different in layout. Choose them from the top of the ranking in that file: the most impressive effect that fits goes first, and the weaker ones are used only when the stronger ones are taken. Every site uses the signature set listed at the top of that file: the venom button on the main call to action, one glass effect, one pixel-pair reveal, one cutout effect, one particle or physics effect.
4. The order or booking block and the footer.

Hard rules:
- The first frame of every effect is complete without script.
- Scroll alone passes the whole site.
- Type never sits under or touches an object.
- Reduced motion gets a plain complete page.
- Never leave a stand-in asset on a page that can be opened.

### 5. Subtract

Read the built page as a stranger and remove every line that does not sell or orient, every section nobody asked for, every label and number placed to fill space, every screen with nothing to do. Effects stay: if one carries no fact, give it one. Then check the order against the visitor's journey.

### 6. Check once and ship to Supercomputer

Open at 1440×900 and 390×844: no console errors, fonts loaded, every control clicked once, a fast scroll down and back up with no blank frames. Read every word on the page and inside generated images. Fix what is broken.

Ship by deploying to Supercomputer, Higgsfield's website hosting, following `references/deploy.md`: one website per site (`type: "website"`, a subdomain from the brand), the static build in `app/public/` served at `/`, metadata filled, pushed, `deploy_website`. Check the live `https://<subdomain>.higgsfield.app` once more at both sizes. Give the live link first, then one line on what was not verified. Do not list the site on the community feed unless asked.

## Common failures and the fix

| Symptom | Fix |
|---|---|
| Boring, too plain, reads as a template | Give every screen its own effect from the top of the ranking; add the signature set |
| Too many words | One fact per screen; delete every subline |
| Unclear what the business is | The first line says plainly what it does; keep the FAQ |
| Frozen first frame | Opening loop from the film's first 3 s, in the served HTML |
| Filler before the main thing | Delete preloader and intro; the film is screen one |
| Film looks pasted on | Last seconds on the brand colour; next block starts on that colour |
| Visible cuts in the film | One take, or legs that share an exact frame |
| Film dissolves instead of moving | Key frames too far apart: add a still between them |
| A colour band on the phone | A separate full-bleed 9:16 film |
| Sites look alike | Change type, palette, flow, text placement and features per site |
| Reads as a presentation | Real header, prices, hours, order flow; features inside them |
| Too dark or heavy | Light ground, one accent, larger type, no grey text |
| Looks like a 3D toy | Photoreal stills and film |
| Headline covered by the product | Give the type a clear lane |
| Video will not seek on the live site | Fetch clips whole as Blobs |
