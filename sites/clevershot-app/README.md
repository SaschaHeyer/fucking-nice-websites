# Clevershot

https://clevershot.app/ · recorded 2026-12-08

> A cobalt sky of folded-paper clouds and paper planes on dashed flight paths, a heavy sans headline that turns into an italic serif, and a paper-plane game in the footer.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Clevershot is a screenshot manager for the Mac menu bar: it renames each new screenshot by what's in it
(`Screenshot 2026-11-26 at 4.37.53 PM.png` becomes `github-vercel-next-js`), reads the text inside so you can
search for a word you remember, and adds markup, one-click redaction, safe copy, scrolling capture and
Desktop auto-tidy. Text recognition and names run on the Mac (Apple Vision and Apple Intelligence), no
account, no uploads. Free for 7 days, then $7 once for 1 Mac or $11 for up to 3; macOS 15 or later.

The site says it is made by an independent developer and launched in November 2026. The launch post on X is
by [@lochan_twt](https://x.com/lochan_twt) (display name "spidey", profile links to clevershot.app): an
"Introducing Clevershot" post from 2026-11-26, and the site's "People said nice things" wall is made of
replies to that post, labelled "Replies to our launch post on X". No real name is given anywhere, so the entry
credits the handle only. Try it at [clevershot.app](https://clevershot.app/).

## Why it's nice

The product turns messy screenshots into named, tidy files, and the whole site is a sky: a cobalt gradient
with flat paper-craft clouds, paper planes gliding along dashed flight paths, and every headline split
between a heavy sans statement and a soft italic serif aside. The plane is also the app icon, so the
illustration, the logo and even the footer game tell the same "light, effortless, sent away" story. It is
cheerful without being cute, and the product shots (the rename list, the library window) sit on top of the
sky as clean white cards.

## Palette

![Palette](palette.png)

| hex | token | used for |
|---|---|---|
| `#1c45e0` to `#3466ff` to `#a6bcff` | (gradients) | the sky: hero, pricing and footer sections, a vertical gradient that lightens toward the bottom |
| `#2f4df0` | `--cobalt` | brand blue: links, the small section labels ("Names", "Find"), glows |
| `#0f1d6e` | | navy headlines on light sections, the feature strip, dark buttons ("See all 17 features") |
| `#121426` | `--ink` | body ink |
| `#f6f6f3` | `--paper` | light section background |
| `#ffffff`, `#e2e8ff`, `#c9d3fb` | | the paper clouds: alternating white and pale-blue folds, a light base edge |
| `#dfe5ff` / `#eef0ff` / `#9fb0ff` | `--cobalt-soft` / `--cobalt-tint` / `--cobalt-light` | tints and tags |
| `#ffe27a` | `--highlight` | marker highlight |
| `#e5484d` | `--private` | redaction / private-info marks |

One blue family from navy to near-white, plus white. Nothing else competes with the sky.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display (h1, first line) | Geist | 92px / 800, -5.06px tracking, line height 0.98 | self-hosted via next/font (Geist Variable) |
| display accent ("organise themselves.") | Instrument Serif Italic | 92px / 400, -1.84px tracking | self-hosted via next/font |
| section headlines | Geist 800 + Instrument Serif Italic | 56px, -2.52px (sans) / -1.12px (serif) | same |
| body, nav, buttons | Geist | 15 to 18px, buttons 15.5px / 650 | same |
| file names in the demos | JetBrains Mono (`--font-code`) | small | self-hosted |
| sticker notes | Caveat Bold (`--font-sticker`) | | declared, not loaded on the homepage |

Every headline is a sans claim plus a serif whisper ("A real name. *Before you look away.*",
"Every word, searchable. *Even inside pictures.*"). The italic does the persuading, the sans does the stating.

## Layout and composition

- Centred single column for all copy, max about 1000px, generous gaps (`--section-gap: clamp(100px, 14vw, 170px)`).
- The hero ends in a big dark-bezel "Mac screen" demo window surrounded by a dashed rounded-rectangle flight
  loop; a navy marquee strip of features ("Search inside screenshots", "Tidy Desktop", ...) separates hero
  and content.
- Sections alternate between light `--paper` and full-bleed sky blocks (Find, Privacy, testimonials,
  pricing, footer), each sky block with clouds at its edges, so the page breathes blue, white, blue.
- Feature cards: four per row, each with a sky-gradient top showing the real app UI and a paper cloud
  peeking over the corner.
- **Mobile**: the same stack, headline at 2 lines per style, buttons full width. The primary CTA becomes
  "Send link to my Mac" (a phone can't install a Mac app) and the header button shortens to "Buy".

## Signature moves

- **Paper-craft clouds** drawn as an SVG fan: 9 triangles from one point at the bottom centre, alternating
  `#fff` and `#e2e8ff`, a `#c9d3fb` base line and a soft blue drop shadow. Cheap to draw, reads as folded paper.
- **Paper planes on CSS motion paths**: `offset-path: path(...)` with `offset-rotate: auto`, so the plane
  banks along the curve. A dashed stroke (`stroke-dasharray: 3 10`) shows the route.
- **Sans plus italic serif in every headline**, the same trick in the app's own dialog ("You have 24 unnamed
  screenshots. *Rename them?*").
- **The before/after rename as the hero proof**: original `Screenshot ... PM.png` in grey mono, an arrow,
  the new name in a white-on-blue mono tag.
- **A testimonial wall of real X replies** as image cards, two rows sliding in opposite directions, paused
  on hover.
- **A footer game**: "Click the sky to fly · catch screenshots, dodge clouds", a paper plane on canvas,
  score shown as "Named N · Best N", and every caught screenshot added to a list with a `.png` name.

## Motion and interaction

The page is always gently moving: idle pixel change 3.29% per second, from CSS animations and the hero film,
with no `requestAnimationFrame` loop at rest (0 per second).

![Mouse sweep over the hero](motion/hero-mouse.gif)

- **Clouds** drift sideways `translate: 5vw` over 70s, `alternate`, linear, forever.
- **Gliding planes**: three planes on long bezier paths across the hero (`fl-glide`, 30s, 38s with -14s
  delay, 44s), linear, infinite. Visible in [sweep-sheet.jpg](motion/sweep-sheet.jpg).
- **Loop plane**: a 60px plane circles the hero demo window along a rounded-rectangle path in 18s
  (`fl-loop`), over a dashed white route.
- **Hero film**: a muted 51.7s MP4 (`clevershot-v10-1080.mp4`) plays inside the Mac-screen frame, with round
  pause and sound buttons that appear on hover (see [hover-sheet.jpg](motion/hover-sheet.jpg)).
- **Marquees**: the navy feature strip slides in 42s, the testimonial rows in 60s (one reversed), paused on
  hover or focus.
- **Scroll reveals**: sections fade and rise with opacity 0.8s ease-out plus transform 0.8s
  `cubic-bezier(.2, .8, .2, 1)` (8 elements); a paper plane flies in along a trail next to each chapter
  heading (`fl-trail`, 2.2s `cubic-bezier(.3, 0, .3, 1)`, after 0.2s).
- **Hover**: feature cards lift with transform plus box-shadow 0.25s `cubic-bezier(.2, .8, .2, 1)`.
- **The footer game** (canvas, 1440x640): click or space gives the plane an upward kick (velocity -5.6),
  gravity adds 0.32 per frame up to 7.5, a cloud spawns every 80 frames and a screenshot every 60, speed rises
  with the score (3 + 0.12 per point, capped at +4). Hitting a cloud or the ground ends the run; the best score
  is kept in `localStorage`. The loop only runs while the canvas is in view (IntersectionObserver).
- **Cursor**: no pointer effect in the hero (`reactsToCursor` false; the changes in the cursor test come
  from the film and the clouds).
- **Reduced motion**: clouds and gliding planes stop, reveals show immediately, and all animation and
  transition durations drop to 0.01ms.

![Scroll](motion/scroll.gif)

Full recording: [session.mp4](motion/session.mp4) · [scroll-sheet.jpg](motion/scroll-sheet.jpg) ·
[cursor-zoom.jpg](motion/cursor-zoom.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Screenshots that organise themselves." Short, confident, British spelling, every claim made concrete with
an actual file name (`stripe-pricing-page.png`, `xe-usd-eur.png`). Pricing is said plainly ("Then pay once.
No subscription"), and the FAQ answers the competitor question (⇧⌘4, CleanShot X, Shottr) head on. The
playful sky keeps the precise copy from feeling dry.

## What to learn from it

- Pick one metaphor that matches the product's feeling (here: paper planes, things sent off and sorted) and
  use it for the logo, the illustrations, the section dividers and even an easter-egg game.
- Draw illustration elements as tiny parametric SVGs (a fan of triangles) so you can scatter dozens of them
  at any size for free.
- Use CSS `offset-path` with `offset-rotate: auto` and a dashed route to give ambient motion a direction.
- Split headlines into a heavy sans statement and an italic serif aside; repeat the pattern everywhere,
  including inside the product UI.
- Show the transformation the product does (ugly default name, arrow, good name) as the main proof, with
  real examples.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Loaded fonts: Geist, Instrument Serif (italic), JetBrains Mono, all
self-hosted through next/font with metric-matched Arial fallbacks. Tokens worth stealing: `--shadow-window`
(`0 40px 70px -36px #141e5a8c, 0 0 0 1px #00000014`), `--glow` (`0 18px 34px -16px #2f4df0cc` plus an inset
highlight). Radii 15 to 16px on cards, 26px on big panels, 999px on buttons. Most-used shadow:
`rgba(8, 24, 110, .55) 0 18px 44px -18px`, a navy-tinted drop under white cards on blue. Next.js. Assets:
[logo](assets/logo.png), [favicon](assets/favicon.png), [OG image](assets/og-image.png).
