# Everything Since

https://everythingsince.com/ · recorded 2026-12-08

> A sunlit desk photo with the real app on the laptop: click the screen and one continuous camera move flies into it and tours the app, stop by stop.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Everything Since is a desktop app for Mac and Windows that keeps a project's notes, files, tasks and journal
together in one "Space", and lets you ask what changed, with every answer linked to the note or file it came
from. It targets client work, studies, research and life projects like a move or a wedding. Free to start
(local, no account), Pro from €8 a month for Sync and AI; 1.0 shipped on 2026-12-07 according to its blog.

It is made by **Refura sp. z o.o.**, a company in Kraków, Poland, named in the site's footer and terms, and
posted on X by the product's own account [@EverythingSince](https://x.com/EverythingSince). No person is named
on the site, in its JSON-LD (author and publisher are the organisation) or on the blog, so the individual
maker is not credited here. Try it at [everythingsince.com](https://everythingsince.com/).

## Why it's nice

The hero is a product photo, not a mockup: a warm plaster wall with window shadows, a wooden desk, tiles,
rolled plans, a pencil, a ceramic cup, and a MacBook whose screen shows the actual app. The play button sits
on that screen, and clicking it does not open a video player: the page itself becomes the camera and flies
into the laptop, through the bezel, until the app fills the window, then tours six stops of the real UI with
a pointer, spotlight, typing and a ticked task. The calm "studio desk" mood and the product demo are the
same image.

## Palette

![Palette](palette.png)

The homepage tokens live in `theme.css`.

| hex | token | used for |
|---|---|---|
| `#bfb8ae` | `--tone` (hero) | the plaster wall behind the headline, also the mobile hero background |
| `#eef3f3` | `--paper` | page background below the hero |
| `#fafdfd` | `--card` | cards and tiles |
| `#102322` | `--ink` | headline, primary buttons ("Download free", "Download") |
| `#0c1b1a` | `--night` | dark "Answers that show their work" section, the tour caption card |
| `#627472` / `#2c3d3b` | `--muted` / body text | secondary and body copy |
| `#087b6c` | `--teal` (`--signal` in the film) | links, the arrow in the early-access pill, the tick in the tour |
| `#3cc7ab` / `#37c6b0` | `--teal-bright` / `--signal-bright` | spotlight ring and click ripple in the tour |
| `#392c20`, `#867260`, `#d5d2cc` | | the desk photo: dark wood, warm wood, wall light |

Near-monochrome dark green-black on warm grey, with one teal accent that only appears where something can
be clicked or is being pointed at.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display (h1) | `ui-serif, "Literata", Georgia` | 72px / 500, line height 1.02, -2.016px tracking | Literata self-hosted (variable 200 to 900) and loaded; Safari on a Mac would take `ui-serif` (New York) first |
| section headlines ("Coming back is the hard part.") | same serif | large, two lines | same |
| tour captions (h2), card titles (h3) | `-apple-system, "SF Pro Text", Inter, "Segoe UI"` | 24px / 600 and 19px / 650 | system |
| body | same system stack | 18px / 400, line height 1.5 | system |
| buttons, nav | same | 16px / 600 (Download free), 14px | system |

A bookish serif only for the big statements, the operating system's own sans for everything else, so the
page reads like the app.

## Layout and composition

- **Hero**: full-bleed desk photo, 1440x900. A floating glass nav pill at the top, the serif headline left,
  the early-access pill, two paragraphs and the CTAs right, the laptop low and centred on the desk. The
  photo is 1672x941 and positioned with `translate3d(...) scale(...)` so the laptop's bottom edge sits just
  above the fold.
- Below: light `--paper` sections on a 1160px column (`--width`), a horizontal timeline of four cards
  (call note, PDF, journal, a dark answer card), one dark full-width "night" section, a bento grid of feature
  tiles, a photo of a laptop on a plane tray table, pricing with a dark recommended card, an FAQ, and a closing
  wall-with-plant-shadow section that echoes the hero.
- **Mobile is a stack, not the film**: the headline, copy and buttons come first on the wall colour, the
  laptop photo follows under them, and "Watch the tour" becomes an outlined button. Under 1001px wide (or
  620px tall) the script never starts the film; each stop is a still close-up crop with its text.

## Signature moves

- **The play button is the laptop screen.** The start button is sized every frame to the screen's opening in
  the photo (`HOLE`: x 676, y 491, 319 by 195 photo pixels), so clicking anywhere on the screen starts the tour.
- **One continuous shot instead of a video.** The desk photo and the app's screenshots are separate images.
  The app layer (1440x900 CSS pixels) is laid exactly into the screen opening (photo x 674, y 489, 324 wide)
  and moved with the same transform, so the camera can push from the desk straight into crisp UI.
- **The headline leaves with the camera.** `--intro` drives the hero text's opacity and a 50px upward
  slide; it reaches 0 at 42% of the first flight (measured 1.0 to 0 between 1.5s and 2.95s after the click),
  and the nav fades out while the tour runs (`film-touring`, opacity over 0.5s, back on hover).
- **A caption card that picks a corner.** For each stop the script scores all four corners and places the
  dark card (392px, 90% `--night`) where it covers nothing the camera is framing, and only moves it while
  faded out.
- **Real typing and a drawn tick.** The Notes stop types a line from a sprite of real app frames with a
  blinking caret (0.53s), the Tasks stop fills a teal circle with a back-out overshoot and draws the check.
- **Hand controls on a film**: play/pause, stop, previous/next, zoom (0.7x to 3x), drag to look around,
  trackpad pinch, arrow keys and a chapter bar whose segments fill as each stop plays.

## Motion and interaction

At rest the page is still: idle pixel change 0.0%, 0 `requestAnimationFrame` calls per second, and no
video element at all. The hero's only motion before a click is CSS: the fine print enters with `h-enter`
(1.1s, 22px up, 6px blur, delay 0.38s), and hovering the screen darkens its overlay from 10% to 18%.

**The click zoom.** Clicking the play button on the laptop (or anywhere on its screen):

![Click zoom into the laptop](motion/click-zoom.gif)

![Click zoom frames](motion/click-zoom-sheet.jpg)

How it works, from the site's own `home/film.js` (its comments call it "one continuous shot") and a
frame-by-frame log of the desk's transform recorded with Playwright at 1440x900:

- **Not a video.** `.c-film-desk` (the 1672x941 photo) gets
  `transform: translate3d(tx, ty, 0) scale(S)` every frame. Each app screenshot gets its own
  `translate3d(X, Y, 0) scale(k)` with `k = S * 324 / 1440`, so it stays glued inside the screen. A 1440x900
  canvas on top draws the pointer, spotlight, typing and tick. Every frame is a pure function of one playhead
  in seconds.
- **Timeline after the click**: a 1.4s rest on the desk while it "breathes" (scale grows 2%), then the flight
  into the first stop (Home). The flight length is computed from the move:
  `1.6s + 0.8 x |ln(zoom ratio)| + 1.5 x distance`, which here measured about 3.5s (1.5s to 5.0s after the click).
- **The zoom**: scale went from 0.976 (photo covering the 1440x900 view) to 6.73 at the end of the flight,
  about 6.9x, then a slow 5% push-in to 7.06 over the 2.8s hold. Scale is interpolated in log space with a
  cosine ease, `(1 - cos(pi t)) / 2`, so each doubling of zoom takes the same time; during a zoom the centre
  is moved so the target point stays fixed on screen and never swings across the view.
- **Then the tour**: six stops (Home, Spaces, Notes, Tasks, Journal, Ask), each framed so its spotlight is
  visible beside the caption card. Spotlight: the rest of the view dims to 20% `rgba(8,20,19)`, a 2px
  `--signal-bright` ring and a 5px soft halo, eased in over 0.5s. The pointer arrives slightly off target and
  settles over 1.1s; a click squeezes it and sends out a teal ring over 0.34s. Screens cross-fade in 0.45s.
  Long moves inside the app pull back up to 22% mid-flight.
- **"Watch the tour"** in the hero skips the desk rest: it seeks straight to the first stop in
  `min(1.7s, 0.5s + 90ms per second skipped)`, about 1s, with the same cosine ease, then plays on.
- It pauses when less than 40% of the stage is in view, and returns to the desk at the end with the headline
  easing back in over 0.9s.
- **Reduced motion and small screens**: with `prefers-reduced-motion` the script does nothing and every CSS
  transition is switched off; the stops become still crops (CSS `scale()` plus `translate()` on the
  screenshot, 1.4s `cubic-bezier(.2, .7, .2, 1)` when they change).

Recorded click: [click-zoom.mp4](motion/click-zoom.mp4) (16s from the click), frames
`motion/click-zoom-01.jpg` to `-14.jpg`, before and after shots in `click-zoom-00-before.jpg` and
`click-zoom-after.jpg`.

**Scroll and hover.** Sections and cards reveal once with opacity plus transform 0.8s
`cubic-bezier(.2, .7, .2, 1)` (`--ease`, on 14 elements) via an IntersectionObserver. Tiles lift 3px with
a deeper shadow over 0.45s. Primary buttons go from `#102322` to `#193532`.

![Mouse sweep over the hero](motion/hero-mouse.gif)

![Scroll](motion/scroll.gif)

Full scripted visit: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
[hover-sheet.jpg](motion/hover-sheet.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Everything since you last looked." The headline is the product name turned into a sentence. The copy is
plain and concrete (a renovation, tiles from a workshop, a call with Marta), and the demo content in the app
screenshots tells the same small stories, so the photo, the copy and the tour feel like one quiet, organised
person's desk.

## What to learn from it

- Shoot (or render) the product in a real-looking scene and put the live UI into the screen as its own
  layer, so you can zoom from the scene into crisp UI instead of cutting to a video.
- Make the play button the screen itself: size the hit area to the device's display, not a small icon.
- Drive a demo from one playhead and pure functions (camera, pointer, overlays all computed from time);
  scrubbing, chapters, pause and resize then work for free.
- Zoom in log space with a fixed point, so a 7x push reads as one even move and the target never slides.
- Let the hero text step aside with the camera (fade plus a short slide), and bring it back when the tour ends.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Loaded web font: Literata only (Inter is declared but not loaded).
Radii 9px (nav buttons), 12px (CTA), 16px and 22px (cards), 999px pills. Shadows: a 1px `rgba(16,35,34,.11)`
ring on cards, a two-layer soft card shadow, and `0 10px 30px` on the play button. The `cssVariables` in
brand.json (`--ember`, `--paper: #f7f4ee`) belong to the shared `styles.css` of the app's account pages, not
this homepage. No framework hints; hand-written ES modules (`home.js`, `film.js`). Assets:
[logo](assets/logo.png), [favicon](assets/favicon.png), [OG image](assets/og-image.png).
