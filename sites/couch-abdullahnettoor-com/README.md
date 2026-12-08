# Couch

https://couch.abdullahnettoor.com/ · recorded 2026-12-08

> A dark, warm living room at night: a glowing couch-shaped TV icon lights the page like a lamp, and the real Home screen is built into the page so you can click around it before you download.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Couch is a Mac app (macOS 14+, Apple silicon) that turns the TV or monitor plugged into your Mac into one calm
home screen for YouTube, Netflix and a library of your own video folders. Your phone becomes the remote: scan a QR
code on the screen and the remote opens in the phone's browser, no app and no account. It is an early release,
free and open source under GPL-3.0.

Made by Abdullah Nettoor ([@AbdullahNettoor](https://x.com/AbdullahNettoor)), who signs the page's "Why I made
Couch" letter and the footer; the source is at [github.com/abdullahnettoor/couch](https://github.com/abdullahnettoor/couch),
whose owner lists the same X handle. Get it at [couch.abdullahnettoor.com](https://couch.abdullahnettoor.com/)
(pay what you want on Gumroad) or download it free from the
[GitHub releases](https://github.com/abdullahnettoor/couch/releases).

## Why it's nice

The page feels like the product: a dark room in the evening, lit by one warm screen. The icon, a couch whose seat
is a glowing TV, sits in an amber halo that flickers softly like light from a film, and everything else stays near
black so that glow carries the brand. Instead of screenshots of the app, the page embeds Couch's own Home screen
and lets you use it with the mouse or arrow keys, then walks you through pairing the phone step by step as you
scroll.

## Palette

![Palette](palette.png)

| hex | token | used for |
|---|---|---|
| `#060608` | `--bg` | page background, almost black with a hint of blue |
| `#ffffff` | `--t1` | headlines, the white pill buttons |
| `#ebebf5` at 74% / 60% | `--t2` / `--t3` | body copy, secondary text (Apple's label greys) |
| `#ffb04a` | `--amber` | accent words in headlines ("pocket.", "Home.", "No tracking."), eyebrows, the progress line |
| `#ff8a3d` / `#ffd89a` | `--amber-2` / `--amber-3` | the ends of the 100deg amber gradient on accent words and the logo |
| `#2c2c2e` | `--card` | app cards and tiles |
| `#2c2c30` at 46% | `--glass` | nav and pill glass |
| `#1c2540` | `--navy` | the cool blue haze left of the hero glow |
| `#30d158` | `--live` | the "connected" dot |

One warm color on near-black, with a little cool navy in the corners so the amber reads as lamplight.

## Typography

| role | family | size / weight / tracking at 1440 | source |
|---|---|---|---|
| hero headline ("Settle in.") | Geist | 130.5px / 600 / -5.22px | self-hosted variable woff2, preloaded |
| section headings | Geist | 64px / 600 / -2.24px | same |
| body | Geist | 21px / 400, line height 1.55 | same |
| eyebrows ("THE REMOTE", "PRIVACY") | Geist Mono | small caps-size, amber, wide tracking | self-hosted |
| buttons | Geist | 17px / 500 (hero CTA), 14px / 500 (nav) | same |

One family in two cuts: tight, heavy Geist for the headlines and Geist Mono only for tiny section labels. The logo
is a separate SVG wordmark with an amber gradient. The page preloads the same hashed Geist file the CSS asks for, so
the text never swaps late (the source says so in a comment).

## Layout and composition

- A floating glass nav pill (999px radius, inset 1px top highlight) with the amber wordmark left, five section
  links centred, Source and a white Download pill right.
- Hero centred in one column: a status pill ("Early release · Free and open source"), the glowing icon, the headline,
  a thin four-segment progress line under it, one sentence, one white CTA with an amber glow, a quiet "or download
  free from GitHub" link, four outline chips (macOS 14+, Apple silicon, Open source, No account).
- Below it, sections alternate a text column and a large device mock: the TV, a phone beside the TV, a Library
  shelf. Each section has a mono eyebrow, a two-tone headline that ends in an amber word, and a short checklist.
- Later sections switch to cards: a privacy panel, three numbered setup cards, a signed letter, a roadmap in three
  columns ("Available now", "Coming next", "Being considered"), a FAQ accordion.
- Mobile keeps the same order; the nav collapses to the wordmark, Download and a menu button, and the chips wrap to
  two rows.

## Signature moves

- **The icon is the light source.** A radial amber glow behind the couch icon lights the top of the page, and a 12s
  `room-film` / `film` animation dims and brightens it like a TV playing in a dark room.
- **The wordmark builds the logo.** On the first visit of a session the COUCH letters rise in one by one (0.6s each,
  40ms stagger), three of them fade out, a frame draws around the O at 1.9s, and the intro hands over to the page
  at 3s. Skipped with a URL hash, on repeat visits (sessionStorage) and under reduced motion.
- **A rotating headline with a progress line.** "Settle in." then "Sit back.", "Press play.", "Lights down." about
  every 3s, each new phrase coming in blurred and sharpening (1.04s, `cubic-bezier(0.16, 1, 0.3, 1)`), while one
  of the four amber segments under it fills.
- **The real UI as the demo.** The TV on the page runs Couch's actual Home: tiles you can hover, arrow keys and
  Enter work, YouTube opens a player; until you touch it, scrolling moves the highlight for you.
- **A pairing story driven by scroll.** Four numbered steps (QR on the screen, scan, press right on the D-pad, the
  highlight moves) advance with the scroll while the stage stays pinned; phones and reduced motion play it once
  with a Replay button.
- **A signed note from the maker** near the end, in plain first person, with a coffee link under it.

## Motion and interaction

What moves on its own: CSS keyframes, no canvas loop (`requestAnimationFramePerSecond` 0, three small 2d canvases).
`lights-up` (2s) fades and scales the room glow in, then `room-film` and `film` (12s, infinite) make it flicker;
the TV's Home slowly drifts (`cu-h-drift`, 90s alternate) and its background pans (`cu-h-kenburns`). Idle pixel
change is 8.3%, all inside the hero box. The sweep frames show the intro and the headline change, not a cursor
effect: the hero has `pointermove` listeners but the cursor test found no pixel reaction (`reactsToCursor` false).

![Mouse sweep over the hero](motion/hero-mouse.gif)

Scroll: two sticky elements and a scroll timeline (`--fl-track`). The TV pins under the nav while its track
scrolls past, then the Remote stage pins and steps through its four steps. In the full-page and scroll shots the
pinned stretches show as black frames; that is the scroll-driven part, not empty space.

![Scroll](motion/scroll.gif)

Hover (31 `:hover` rules, 7 measured changes): links and pills brighten to white on a 8% white fill, the primary
button lifts 2px and a sheen crosses it (`translate(110%)` over 0.9s), arrows in pills nudge 3px, and the Home
tiles on the TV scale to 1.09 with a deeper shadow while the YouTube tile reveals a preview picture. The house
easing is `cubic-bezier(0.16, 1, 0.3, 1)`: transform 0.8s on 23 elements, transform and shadow 0.38s on 16,
opacity 0.7s on 14. See [hover-sheet.jpg](motion/hover-sheet.jpg).

Reduced motion: supported; the intro is skipped and the scroll stages play once in view instead of pinning.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
measurements: [motion.json](motion/motion.json)

## Voice

"Settle in." Short, soft imperatives about evenings on the sofa, then plain, almost Apple-like product copy:
capitalised nouns for the parts (the Screen, the Remote, the Library, Home), honest limits stated up front (Couch
does not include subscriptions, the pairing QR in the illustration will not connect), a privacy section that lists
every connection the app makes, and a roadmap "small and honest, no dates". The warmth in the words matches the
warmth of the one light on the page.

## What to learn from it

- Light a dark page from one object: put the product icon in a warm radial glow and let a slow keyframe flicker
  make it feel alive, instead of decorating the background.
- Embed the real product UI as the hero demo, make it usable with mouse and keys, and let scroll drive it until
  the visitor takes over.
- Rotate a few short headline phrases with a segmented progress line, so visitors know the motion is deliberate
  and how many there are.
- Tell a setup flow as numbered steps pinned to the scroll, with a play-once fallback and Replay for phones and
  reduced motion.
- End two-tone headlines with one accent-colored word, and use a mono eyebrow above each section for rhythm.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Loaded fonts: Geist, Geist Mono (variable, 100 to 900) and a metric-matched
Geist Fallback. Tokens: `--bg`, `--t1..t3`, `--amber`, `--amber-2`, `--amber-3`, `--glass`, `--glass-strong`,
`--edge` (inset 1px top highlight), `--line`, `--card`, `--navy`, `--live`. Radii 999px (pills, 26 uses), 20px
(cards), 14px, 8px. Shadows: the inset white top edge on 18 elements, a 120px amber halo on device mocks, and a
`rgba(255,176,74,.24) 0 10px 36px` amber glow under the white buttons. Built with Vite (hashed assets), 10
IntersectionObservers for reveals. Assets: [logo](assets/logo.svg), [favicon](assets/favicon.ico),
[OG image](assets/og-image.png).
