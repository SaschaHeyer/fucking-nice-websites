# Reveata

https://reveata.com/ · recorded 2026-12-08

> An analytics landing page that opens on a misty jungle waterfall with a gold glyph bloom you can stir with the cursor, then scrolls one visitor's journey from first click to payment.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Reveata is web analytics built around revenue: one script tag tracks visitors, and connected payment providers
(Stripe, Polar, Dodo Payments, Razorpay, Creem and others) tie each payment back to the visitor, page and channel
that brought it in. It adds goals and funnels, a realtime map, AI crawler tracking, an API, a CLI and an MCP server
so AI agents can read the numbers. Plans start at $9 a month (Starter), with Growth at $19 and Pro at $49, and a
7-day free trial.

The maker is not credited: the site, its JSON-LD (an Organization "Reveata" in Bengaluru, India), its legal pages,
blog and llms.txt name no person. It was shared on X by @jaisoniceo, but nothing on the site or elsewhere we could
read links that account to Reveata, so no maker is named here. If you made it, open an issue and the credit goes
here. Try it at [reveata.com](https://reveata.com/) or the live demo linked from the page.

## Why it's nice

Analytics sites usually open on a dashboard screenshot. Reveata opens on a painterly, sunlit jungle waterfall with
pink blossoms, a huge stretched serif headline and a gold bloom made of tiny glyphs that animates and parts when
your cursor moves through it. Then the page turns warm off-white and tells the product as one story: an anonymous
visitor ("Plucky Stoat" from Mumbai) followed card by card down an orange line, from a Google search to a $12
payment. The dreamy hero sells a feeling; the journey below proves the feature.

## Palette

![Palette](palette.png)

The landing page has its own tokens (`.lp`), the app shares `--dt-*` tokens with it.

| hex | token | used for |
|---|---|---|
| `#F7F5F0` | `--bg` / `--dt-page` | warm off-white page background |
| `#EFEBE3` | `--band` | alternating section bands (pricing, FAQ) |
| `#FFFFFF` | `--card` | journey cards, dashboard, pricing cards |
| `#1B1916` | `--ink` / `--dt-ink` | headings, dark FAQ item, dark buttons |
| `#45403A` / `#57514A` / `#6B645B` | `--body` / `--lp-text2` / `--muted` | body text, secondary text |
| `#E7E2D9` | `--line` | hairlines and card borders |
| `#4C6EF5` | `--mk-cta` (hover `#5A7AF7`, border `#3F5FE0`) | "Add my website" and "Start 7-day free trial" |
| `#3B5BDB` | `--blue` / `--dt-visitors` | visitors in charts, links, "Google Analytics" in the compare heading |
| `#E8590C` | `--orange` / `--dt-revenue` | revenue: the journey line, its nodes, the left "PATH" rail, revenue bars |
| `#1D2418` | | the darkened jungle photo behind the hero |

Two data colours do double duty as brand colours: blue means visitors and is also the CTA, orange means revenue and
is also the line that carries the story down the page.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| hero headline | Fraunces Variable | 99px / 460, drawn on the canvas stretched 1.2x wide, soft white glow | self-hosted |
| section headings | Geist Sans | measured h2 22px / 700, -0.44px tracking; section titles set larger | self-hosted (Next.js `geist`) |
| body, nav, buttons | Geist Sans | 15px body, 14px nav, 18px / 600 hero button | self-hosted |
| journey cards, timestamps, labels | Geist Mono, IBM Plex Mono | small caps-style labels ("05:01 UTC", "VISIT-ONLY ANALYTICS") | self-hosted |
| handwritten notes | Caveat Variable | "Follow one real customer...", "Interactive demo", "Try this" | self-hosted |
| explainer player | Google Sans Flex Variable | 38 to 72px clamp / 500 ("Every day, people find your site.") | self-hosted |

Seven families sounds like a lot, but each has one job: an old-style serif for the one emotional line, Geist for
everything functional, mono for data, Caveat for the human margin notes.

## Layout and composition

- **Hero**: a full-viewport stage with the waterfall photo, a transparent header (logo, Pricing / FAQ / MCP centred,
  Log in and a blue pill CTA right), the centred two-line serif headline, a one-sentence lead, a dark domain input
  with a globe icon, a full-width blue "Add my website" button and "7-day free trial". The glyph bloom rises from
  the bottom centre.
- **After the hero** the header turns into an 82% off-white bar with dark text (`data-past-hero`, set by an
  IntersectionObserver), and a thin vertical rail labelled "PATH" with orange nodes runs down the left edge.
- **The journey**: a narrow centre column of white cards joined by an orange line, side notes in small mono
  ("4,710 arrived from Google", "253 bounced and never came back"), and visitor chips (Plucky Stoat, Witty Wren,
  Fern Heron) to switch whose path you follow. Embedded in it: a full interactive dashboard demo in a browser frame,
  a visitors and revenue chart, a changelog note.
- **Then the usual sections, done carefully**: a 16:9 explainer player with four chapter tabs, three marquee rows of
  integration tiles (Code, No-code, Payments), a pricing card with an events slider, a comparison table against
  Google Analytics with a switcher for six other tools, a "Who gets the credit for $12?" attribution toggle, and an
  FAQ whose open item turns dark.
- **Mobile**: the hero keeps the photo, headline and form; the nav collapses to the CTA plus a round menu button,
  and the glyph bloom fills the lower half of the screen.

## Signature moves

- **A glyph bloom you can touch.** The gold figure is a 96 by 128 grid of tiny mono marks (dots, dashes, bars, a
  plus), played back at 25 frames per second from gzip-packed 4-bit data. Every cell is a spring: the cursor pushes
  cells away within a radius with a slight swirl, clicks send a ring outwards, and the cells settle back.
- **The headline is part of the picture.** The canvas redraws "Simple, deep revenue analytics." in Fraunces, 1.2x
  wide with a white glow, swaps the i of "Simple" for a dotless ı under a small pink star, and blends it with the
  glyphs in `difference` mode where they overlap.
- **Film grain on top**: a noise texture overlaid at 20% and shifted randomly every frame, so the photo looks like
  film.
- **One customer as the narrative**: anonymous animal nicknames, UTC timestamps, real channel names, and a story
  that ends in "$12 → Direct" versus what visit-only analytics would have credited.
- **Handwritten margin notes** in Caveat with drawn arrows ("Interactive demo", "Try this") pointing at the
  interactive bits.

## Motion and interaction

The hero is a 2d canvas (1440x900, behind the content) on a `requestAnimationFrame` loop: 125 frames per second
measured, idle pixel change 3.9%, all in the lower-left two thirds of the hero (x 0 to 908, y 334 to 900), from the bloom's own animation and a light flare
that blooms in from the left edge between 2.6s and 10.4s of each loop. Pointer listeners sit on `.lp-hero__stage`.
The site's code gives each cell a spring (stiffness 58, damping 8.5), a push radius of 108 units, ripples that
grow at 380px per second and fade over about 1.3s, and a warm 170px glow in `screen` blend mode that follows the
cursor with smoothing. The loop stops when the hero scrolls out of view (IntersectionObserver). The cursor test
saw 20% pixel change near the pointer against 1.5% far away.

![Mouse sweep over the hero](motion/hero-mouse.gif)

Scroll drives the journey: with `animation-timeline: view()` support, each connector segment draws in as it enters
(`pp-draw`, range entry to cover 50%), branches fade in and nodes pop (74 elements on the `--pp-v` view timeline).
On load, the first card plays a short scripted scene: an animated cursor moves to the "google.com" link and clicks
it (`pp-cur` 1.3s, `pp-click` 0.5s), then the line draws and the next card rises (`pp-rise` 0.45s). The hero
headline and lead fade in from an 8px blur (`mk-fade-in-blur` 0.3s, lead 80ms later).

![Scroll](motion/scroll.gif)

Elsewhere: the integration rows scroll as a marquee (`lp-ig-scroll`, 84s, alternate rows reversed, paused on hover
or focus); the explainer player runs its own timeline (`hf-sweep` 13.2s, `hf-fill` 42.8s, `hf-bob` 4.6s); cards
lift with `transform 0.22s cubic-bezier(0.22, 1, 0.36, 1)` on 121 elements; colour hovers use 0.15s with the same
ease. Journey chips darken their text on hover ([hover-sheet.jpg](motion/hover-sheet.jpg)).

**Reduced motion.** With `prefers-reduced-motion: reduce` the canvas renders one frame (6.5s into the loop) and does
not loop; the journey animations are switched off and the left rail is hidden; the hero fade-in only runs under
`no-preference`.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
[scroll-sheet.jpg](motion/scroll-sheet.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Simple, deep revenue analytics." Plain and confident, then concrete fast: the lead promises every sale tied to
the visitor, page and channel. The journey copy reads like a log file with personality (nicknames, timestamps,
"never came back"), and the comparison section ends on a one-line argument about who gets credit for $12. The soft,
romantic hero and the matter-of-fact data story are a deliberate contrast.

## What to learn from it

- Open a data product with a mood image instead of a dashboard, then prove the product immediately below with a
  real-looking example.
- Tell the feature as one user's story: follow a single visitor down a line, one card per event, with the outcome
  at the end.
- Make the hero respond to the cursor in a way that settles back (springs, short ripples), and stop the loop when
  the hero is off screen or reduced motion is on.
- Let your data colours be your brand colours (blue for visitors, orange for revenue) so the charts and the
  marketing speak the same language.
- Put handwritten margin notes next to the interactive parts so visitors know they can touch them.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Loaded fonts: Fraunces Variable, Geist Sans, Geist Mono, IBM Plex Mono,
Caveat Variable, Google Sans Flex Variable. Large token set: landing `--bg`, `--ink`, `--blue`, `--orange` and app
`--dt-*` (accent, visitors, revenue, positive, negative, warning). Radii: 16px and 11px most common, 999px pills,
14px. Shadows: inset 1px white highlight plus a 1px drop on tiles; the CTA has a blue glow
(`0 10px 28px -12px` at 70%). Next.js (Turbopack chunks). A Microsoft Clarity consent banner ("No thanks" / "Allow")
covers the bottom of the hero on first visit; these captures declined it. Assets: [logo](assets/logo.svg),
[favicon](assets/favicon.ico), [OG image](assets/og-image.png).
