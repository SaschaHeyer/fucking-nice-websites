# Tines

https://www.tines.com/ · recorded 2026-12-09

> An enterprise AI platform dressed as a hand-drawn garden: purple type on warm paper, and a closing "Start today" wordmark that little propeller robots follow your cursor across, beaming flowers into the letters.

![Desktop](screenshots/desktop-hero.jpg)

## The project
Tines 3B is a platform for building AI agents, apps and workflow automations inside a company. Any team (IT, Security, Finance, HR, RevOps, Legal) builds its own tools, and Security and IT keep control of credentials, permissions and monitoring. Tines was founded in 2018 by Eoin Hinchy and Thomas Kinsella and is based in Dublin and Boston; follow them at [@tines_hq](https://x.com/tines_hq). The site is made in-house; no individual designer is credited on the page. Try it free or book a demo at [tines.com](https://www.tines.com/).

## Why it's nice
Enterprise security software usually looks like a dark dashboard with a gradient. Tines goes the other way: one purple ink on cream paper, a serif for the explaining voice, and a garden of flat, bright line-drawn flowers growing along the edges of every section. The playfulness carries the message ("everyone can build") while the product itself is shown straight, in a full-width demo of the real interface right under the fold. And the page saves its best toy for last: the closing "Start today" is a canvas that little propeller robots paint full of flowers while they chase your cursor.

## Palette
![Palette](palette.png)

| hex | token | used for |
|---|---|---|
| `#fcf9f5` | `--pageBg`, `--lightest` | page background, warm off-white |
| `#714bd0` | `--pageForegroundColor` (display-p3 .42 .30 .79) | all text, headlines, filled buttons, outlines |
| `#8d75e6` | `--pageAccent`, `--purple500` | accent, chapter pills |
| `#ebe8fc` | measured, display-p3 | large lavender panels, demo frame (biggest background area on the page) |
| `#ffe0cb` / `#e1f0eb` | close to `--orange100` / `--teal100` | peach and mint customer-quote cards |
| `#e86922` | close to `--orange600` | "ASK 3B" chapter marker on the demo timeline |
| `#007f4a`, `#3565cc`, `#c64b0d`, `#007c7b` | measured, display-p3 | one ink per department card (IT, RevOps, HR, Finance) |
| `#1e1c22` | `--darkest` | dark mode base |

The CSS ships nine full 25–900 ramps (`--purple`, `--green`, `--orange`, `--pink`, `--yellow`, `--lime`, `--blue`, `--red`, `--teal`), and the page colours are written in `color(display-p3 …)`, so they come out more saturated on wide-gamut screens than the hex values suggest.

## Typography

| role | family | at 1440 wide | source |
|---|---|---|---|
| display (h1) | Roobert | 64px / 400 / 67.2px line / -1.92px (-0.03em) | self-hosted |
| section heads (h2), body lead | Reckless | h2 48px / 400 / -0.96px; lead 24px / 31.2px | self-hosted |
| card titles (h3) | Roobert | 38px / 400 / -0.76px | self-hosted |
| buttons, eyebrows, labels | Roobert Mono | uppercase, 500–700, wide tracked ("BOOK A DEMO", "LEARN MORE →") | self-hosted |
| nav, UI | Roobert | 14px / 600 | self-hosted |

A friendly grotesk for the big claims, a soft serif for the explaining sentences, and a mono for everything you can click. All three stay at weight 400 in headlines, so the purple colour, not the weight, does the emphasis.

## Layout and composition
Centred hero with a 40px side gutter, then everything sits on a 1360px column (cards run from x=40 to x=1400). Sections are separated by space and colour blocks, never by lines across the page: a lavender rounded panel, a pair of pastel quote cards, a row of six outlined department cards. There are no box shadows and no CSS gradients anywhere (`shadows: []`, `gradients: []`); depth comes only from the flat illustrations overlapping panel edges. Cards are 1px outlines with a 3px radius, buttons are full pills (50px). On mobile the headline wraps to four centred lines, the nav collapses to "Book a demo", search and a menu, and the product demo crops to its sidebar.

## Signature moves
- **Robots that paint the wordmark.** The page ends on a giant "Start today" whose letters are filled with a pale circuit-board pattern. Three propeller-hat robots (purple, teal, orange) hover over it and shine a pink beam down, and wherever the beam lands, flowers grow inside the letters until the word is a dense garden. Move the mouse over it and your cursor becomes three small spinning triangles that the robots chase; press and a repaint wave spreads from the pointer. See [drones.gif](motion/drones.gif) and [drones-sheet.jpg](motion/drones-sheet.jpg) below.
- **A demo with a video player's controls that is not a video.** The hero shows the real app UI with a transport bar (pause, 0:04 / 2:25), segmented chapters and floating chapter pills ("ASK 3B", "YOUR WORKSPACE"). A fake cursor clicks through it. The page has no `<video>` element: it is DOM, so it stays sharp and scrolls with the page.
- **Seeded flower beds.** Clusters of flat flowers, pinwheels and the mascot grow over panel edges. The scripts build them from seeds, with family weights, cluster scales and "drones", and every few seconds a bed repaints itself in a new palette.
- **A sleepy mascot.** A purple blob with a propeller hat sits next to the headline. It blinks (4 s loop, eyes scale to 5% at 95%), breathes (3.8 s, ±0.8px) and lets little "z"s float up (3 s).
- **A draggable logo marquee.** The customer-logo strip loops in 39.9 s, linear. Grab it and it follows your pointer; let go and the CSS animation resumes from exactly where you dropped it.
- **One colour per department.** The six solution cards each use their own ink (green IT, purple Security, teal Finance, orange HR, blue RevOps, ochre Legal) for icon, title, text and outline, on the same cream background.

## Motion and interaction
**The "Start today" robots**, recorded with the mouse sweeping across the word and pressing three times:

![Drones painting the wordmark](motion/drones.gif)

![Drones frames](motion/drones-sheet.jpg)

How it works, from the site's own scripts: every flower bed is a `FlowerField` drawn on a 2D canvas in the display-p3 colour space, laid out from a seed (the wordmark one is labelled "100× wordmark" in their debug panel). Drones are a config per field (colour, height, a 40 s flight loop, an intro flight path) and the hero drone and its beam are drawn in a Web Worker on an `OffscreenCanvas` ("so none of it runs on the main thread", says the comment), with a reduced-motion flag passed in. The field auto-recolours every 4 s (2.4 s travel, 1 s jitter); a pointer press pushes a recolour wave from the press point (170 px reach, crossing it in 0.45 s) that cycles through palettes and eventually returns to the original one. Pointer moves nudge nearby flowers: they get "excited", sway faster and lean away, then settle back (offsets decay over about 0.85 s, capped at 30% of the flower's size).

![Hero sweep](motion/hero-mouse.gif)
![Scroll](motion/scroll.gif)

[session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) · [hover-sheet.jpg](motion/hover-sheet.jpg) · [motion.json](motion/motion.json)

- **On its own:** 2.45% of the first screen changes per second at idle (the marquee, the demo playing, the mascot). `requestAnimationFrame` fires about 246 times a second (several loops at once). 17 2D canvases are created, most of them small (51–125px), plus two big ones behind the closing section; no WebGL. A 10 s `angularGradientBorderSlide` runs a soft pink-lavender glow along the demo's timeline bar.
- **Scroll:** the flower beds are CSS scroll-driven animations (`animation-duration: auto` on two `scroll(root)` timelines and one `--solutionPanelView` view timeline), so they drift and parallax with no JS scroll handler. Only the header is sticky.
- **Cursor:** in the hero the cursor itself does nothing; the cursor test's difference is the marquee moving. 118 elements carry `cursor: grab` (marquee logos). The wordmark region listens for `pointerenter`/`pointermove`/`pointerdown`, hides the native cursor and swaps in the spinning triangles (`interactiveCursorSpin`, 6 s) that the robots follow. The hero flower beds track the pointer on the whole window (`trackPointerOnWindow`) at a softer nudge (0.6).
- **Hover:** quiet. The "Watch the series" chip fills with a lavender wash, filled buttons go `brightness(1.1)`, outlined ones get a tint (263 `:hover` rules in all). Menus and dropdowns enter with `snappyIn`: visible instantly 12px low, then slide up with their shadow.
- **Timing worth copying:** `transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1)` (a small overshoot) on 6 elements, `transform 0.5s cubic-bezier(0.22, 1, 0.36, 1)` for the slow settle, and 0.1–0.2s ease for colour changes.
- **Reduced motion:** the stylesheet has `prefers-reduced-motion` rules.

## Voice
"AI made everyone a builder. Now give them somewhere to build." Two short sentences, first a claim, then the turn to the product. The copy stays plain and confident, and the whimsical drawings do the charming, so the text never has to be cute. Department cards speak in one line each, addressed to the team that will read it.

## What to learn from it
- End the page on a toy: make the closing call-to-action word something visitors can play with (here, robots that paint it), right above the sign-up buttons.
- Pick one ink colour for all text and buttons, put it on a warm off-white, and let colour carry emphasis instead of bold weights.
- Show the real product as a scripted, DOM-rendered demo with video-style controls and chapter pills: it reads like a video and stays crisp, accessible and light.
- Give serious software a hand-drawn illustration system, and let it grow over section edges so panels feel planted, not boxed.
- Use CSS scroll timelines for decorative parallax; no scroll listeners needed.
- Make small toys out of standard parts: a marquee you can grab and fling that picks its loop back up where you let go.

## Screens
Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured
Brand data: [brand.json](brand.json). Fonts loaded: Roobert (400–700), Reckless (400, 700), Roobert Mono (500–700); the CSS also declares Reckless Neue VF and two Pangea 4px pixel fonts that this page does not load. Radii: 3px (12), 50px (7), 50% (7), 9990px pills (6), 14px panels (5). No shadows, no CSS gradients. Theme colour `#fcf9f5`, colour scheme light. Tech: Next.js, CSS modules with hashed class names, Cookiebot consent.
