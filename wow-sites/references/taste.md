# Taste

The standard every site is held to. Seven principles, then the numbers behind them.

## 1. Fewer words

The page is read in seconds, so every word has to earn its place.

- About 160 words for a whole site. A headline of 2-6 words; one fact per line.
- No secondary line under a headline, no small label above it, no closing full stop on a title.
- Body text 16 px; nothing below 12-14 px; no low-contrast grey text.
- No rows of statistics, badges or captions placed to fill space.
- If a block needs a paragraph, replace it with a picture or an interaction.
- Clarity survives the cuts: after the first screen a visitor can say what the business is and what it sells. An FAQ stays, because it answers what the short copy cannot.

## 2. More motion

Motion is the first thing a visitor notices and the reason they stay.

- The first screen is moving picture, with something already happening to the product. No preloader, no intro slide, no still frame.
- One subject carries the story. Transitions come out of its own movement; no cuts, wipes or dissolves.
- Motion answers the visitor: scroll, pointer, drag, hold. Autoplay loops and fade-ins are seasoning, not the main event.
- Scrolling is smooth in both directions and never rests between two states.
- Every screen has its own wow effect, a different one each time, that the visitor drives. A screen with only text and a picture is unfinished. The same fade-up on every block reads as a template.

## 3. A clear flow

The page follows the visitor's journey, not the company's org chart.

- What the visitor needs first comes first; the main action is reachable from the first screen.
- 5-9 screens, each with one idea and one thing to do. A screen with nothing to do is removed.
- The film is part of the page: it ends on the product on the brand colour and the next block begins on that colour.
- Scroll alone passes the whole site. Nothing requires a click to continue.
- It works as a real site: a header with anchors, an offer or prices, proof, an FAQ, a way to order or book, a footer.

## 4. Minimalism

Minimal in words and clutter, rich in effects. Remove text, labels and boxes until removing more would hurt; never remove the effects.

- Few words and few elements per screen leave room for one strong effect on each screen.
- Every interaction carries information: a real part name, a real price, a real difference. Decoration is cut. A slider, a toggle or a counter alone is not a feature.
- No sections the business did not ask for. First drafts tend to invent pricing tiers, feature grids and stat rows.
- Depth comes from one surface change, not from cards inside panels. No panels or pills behind text.
- No film grain, marquee, decorative gradient or glow. Glass, liquid and light effects are welcome when the visitor drives them.

## 5. Colour that belongs together

- The palette is taken from the hero image: a ground, an ink, exactly one accent.
- Light grounds by default: white, ice, cream, a pale tint of the brand colour. Dark themes only when the subject calls for it.
- One theme for the whole page. Sections shift tint inside the same family.
- The accent is used for meaning (the action, the active state) and stays under a few percent of any screen.
- Avoid the stock combinations: near-black with orange or neon, purple gradients, cream with brass.
- Text contrast of at least 4.5:1. Text over film is white with a soft, wide shadow and no backing shape.

## 6. Type with character

- An elegant, readable display face chosen for this brand, paired with a quiet text face. Not the pair used on the previous site, and not a system default.
- Large and confident: display 64-200 px on desktop, 44-72 px on phones, clamped by height as well as width. Leading about 0.9; tracking no tighter than -0.055em.
- Sentence case reads friendlier than all caps. Emphasis inside a headline is the italic or bold of the same family.
- Lines are broken by hand; no single word alone on a line.
- Type never touches or sits under an object; every headline has a clear lane.
- Fonts are self-hosted and loaded before the headline is shown.
- Pairings that work: Gloock + Hanken Grotesk; Archivo (wide, sentence case) + Hanken Grotesk; Geist 800 + Instrument Serif; Bodoni Moda + Hanken Grotesk; Bricolage Grotesque + DM Sans; Hedvig Letters Serif + Onest.

## 7. Real, and its own

- Everything looks like a real thing: photoreal stills and film, true scale, correct physics. No toy, clay or miniature look.
- One consistent image style across the site, all generated from one anchor image.
- A human touch where trust matters: a real-looking person at work, a short quote with a name and role, a small brand detail.
- Each site differs from the last in the first second: palette, type, direction of movement, where the words sit, the order of blocks.
- With a reference site, take its structure and level of finish; the colour and type remain the new site's own.
- A seasonal theme uses the season's real materials (snow, light, colour), not party decoration.

## Motion numbers

- Durations: press 100-160 ms, menus 150-250 ms, hero entrance 500-800 ms; exits faster than entrances.
- Easing: `cubic-bezier(0.16, 1, 0.3, 1)` for arrivals, `cubic-bezier(0.77, 0, 0.175, 1)` for moves on screen. No ease-in.
- Enter from `scale(0.95)`, never from zero. Stagger 100-150 ms in a hero, and not uniformly.
- Animate `transform`, `opacity` and `clip-path` only.
- Smooth on a mid-range phone; reduced motion gets a complete still page.

## Layout numbers

- 12-column grid, 16 px gutter, 8 px spacing system, 1400 px maximum width.
- A different layout in each section; no row of three equal cards; no 01/02/03 numbering.
- One corner-radius scale. A distinct button per intent rather than one pill everywhere; one label per intent.
- Phone layout decided per section; `dvh` units; tap targets of 44 px; the film in its own 9:16 version.

## Copy

- Plain, specific, factual. No "Elevate", "Seamless", "Unleash".
- No dashes as separators. No invented statistics, ratings or press.
- Prices and specifications for a fictional brand are fine and stay consistent across the page.
