# StillView

https://stillviewapp.com/ · recorded 2026-12-08

> An image viewer that sells itself with a photograph: a full-bleed sunset canyon under a three-stop scrim, then calm Apple-grey sections where the app's own screenshots do the talking.

![Desktop](screenshots/desktop-hero.jpg)

## The project

StillView is a native image viewer for Macs with Apple silicon (macOS 27 or later). You open a folder and it shows
every image in every subfolder in one grid, with Single, Strip and Grid views, a metadata inspector (camera, lens,
exposure, GPS), on-device Apple Intelligence descriptions and text recognition through Apple's Vision framework.
Nothing is imported or uploaded; your files stay where they are. It is free, open source (MIT) and has no tracking.

Made by **Vinny Carpenter** ([@vcarpenterdev](https://x.com/vcarpenterdev)): the site's footer credits him with a
link to [vinny.dev](https://vinny.dev/), which links his X profile, and the source is on GitHub at
[vscarpenter/SimpleImageViewer](https://github.com/vscarpenter/SimpleImageViewer) (homepage set to stillviewapp.com).
The app also has its own X account, [@StillViewApp](https://x.com/StillViewApp). Get it free on the
[Mac App Store](https://apps.apple.com/us/app/stillview-image-viewer/id6749210445?mt=12).

## Why it's nice

An image viewer's job is to get out of the way of the picture, and the page does the same. The first screen is
one big landscape photo with nothing on it but a left-aligned headline, two buttons and two quiet footnotes. After
that the page drops to white and pale grey and lets real app screenshots carry each feature. A second photo closes
the page, so the story is "photo, app, photo": the product sits between two pictures it exists to show.

## Palette

![Palette](palette.png)

The CSS names its tokens, so the palette is small and readable. The hero's warm oranges and browns come from the
photo, not the CSS.

| hex | token | used for |
|---|---|---|
| `#FFFFFF` | `--bg-page` | page background, primary buttons on the photo |
| `#F6F6F8` | `--bg-section` | alternating section bands, FAQ |
| `#0A0A0C` | `--bg-photo` | behind the photos while they load |
| `#1D1D1F` | `--color-ink` / `--color-btn-ink` | headings, button text |
| `#3A3A3C` | `--color-intro-body` | intro line under the hero |
| `#6E6E73` / `#86868B` | `--color-secondary` / `--color-tertiary` | body copy, captions |
| `#EDEDF0` | `--color-hairline` | dividers between FAQ rows |
| `#0071E3` | `--color-primary` | the one text link ("Explore the source on GitHub") |
| `rgba(255,255,255,.88 / .85 / .8 / .6)` | `--on-photo-88` ... `--on-photo-60` | the type ladder for text on photos |
| `#6C3615`, `#3E3225`, `#745942` | | the canyon photo (sunlit rock, shadow, earth) |

These are Apple's own system greys and link blue (`#1D1D1F`, `#6E6E73`, `#86868B`, `#0071E3`), which makes the
page feel like a first-party Mac app without saying so. A `prefers-color-scheme: dark` block remaps the light
sections to `#161617` / `#202022` and the link to `#73B5FF`, while the hero and closing band stay photo-anchored.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display (h1) | Hanken Grotesk | 68px / 800, line-height 70px, -1.7px tracking | Google Fonts |
| section headings (h2) | Hanken Grotesk | 54px / 800, -1.35px | Google Fonts |
| feature headings (h3) | Hanken Grotesk | 36px / 800, -0.72px | Google Fonts |
| eyebrow ("A NATIVE IMAGE VIEWER FOR YOUR MAC") | Hanken Grotesk | 13.5px / 700, uppercase, +2px tracking, 80% white | Google Fonts |
| body, nav, buttons | Hanken Grotesk | 16px / 400 body, 15px / 600 nav, 16px / 700 primary button | Google Fonts |

One family in five weights (400 to 800). Tight negative tracking on the heavy headings and wide positive tracking on
the small caps eyebrows and the "FREE · OPEN SOURCE · NO TRACKING" line give the contrast a second family usually
would. The stack falls back to `-apple-system`.

## Layout and composition

- **Hero**: a full-viewport photo (`canyon-sunset`, served at 800 / 1600 / 2000 px via `srcset`) with the copy
  pinned bottom-left in the photo's darker foreground: eyebrow, two-line headline, a two-line lead, a white
  primary button and a ghost button, then "For Apple silicon · macOS 27 or later" on the left and the
  "FREE · OPEN SOURCE · NO TRACKING" line on the right, both at the same baseline.
- **Intro line**: one centred sentence on white, the pause between photo and product.
- **Features**: three sections, each with a short two-line h2 ("Every subfolder. Together.") and a paragraph,
  then h3 sub-features ("A little more context.", "From image to usable text.", "The story behind the frame.")
  beside large app screenshots (12px radius, soft two-layer shadow). Sections alternate between white and
  `#F6F6F8` and the screenshots switch sides, so the page zigzags.
- **FAQ**: a heading on the left, native `<details>` rows on the right.
- **Closing band**: a second photo (a lakeside dock) with a dark overlay band (`--overlay-band`, 52% black) and a
  centred "Still here. Still yours." plus the App Store button again.
- Content is capped at 1320px wide. On mobile the nav drops to Features plus Download, the hero copy stacks and
  the two buttons sit on separate rows; the photo is cropped to the sunlit rock.

## Signature moves

- **A three-stop scrim instead of a flat overlay**: `linear-gradient(180deg, 58% black at 0%, 12% at 32%, 88%
  at 100%)`. The top is dark enough for the white nav, the middle shows the photo almost untouched, and the bottom
  is dark enough for the headline and buttons.
- **A named type ladder for text on photos**: `--on-photo-100/88/85/80/60` plus `--on-photo-border` (45%) and its
  hover (80%), so every white element on an image has a defined strength.
- **Every screenshot opens in a native `<dialog>`** with a sticky toolbar, a Zoom toggle that sets the image to
  1600px minimum width, and a caption. Links still work without JS (the CSS comment says the plain image links stay
  usable without dialog support). The cursor over a screenshot is `zoom-in`.
- **Captions that say what is real**: "Actual on-device output", "Demo metadata", so the AI screenshots are not
  oversold.
- **Bookend photography**: the page opens and closes on a full-bleed landscape, and the closing headline echoes
  the product name ("Still here. Still yours.").

## Motion and interaction

The page is deliberately still. Idle pixel change 0.0%, no `requestAnimationFrame` loop, no canvas, no video, no
`@keyframes`, no animation library. The only motion is hover feedback, all on one shared token
(`--transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1)`):

- primary button: background to 88% white and `translateY(-1px)`;
- ghost button: border from 45% to 80% white;
- nav and footer links: colour change (10 elements with `color 0.15s`).

![Mouse sweep over the hero](motion/hero-mouse.gif)

The cursor does nothing to the photo (`reactsToCursor` false; the pointer listeners on `window` belong to the
screenshot dialog and page scripts). Scrolling is plain document scroll, no pinning or scroll timelines:

![Scroll](motion/scroll.gif)

**Reduced motion.** A `prefers-reduced-motion: reduce` block cuts every animation and transition to 0.01ms and
removes the hero photo's transition, with the comment "Still imagery; no automatic transitions."

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
[hover-sheet.jpg](motion/hover-sheet.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Every photo deserves a second look." Calm, short and possessive about your files: the lines lean on "your" and
"stays where it is", and the closing band repeats the idea in four words. The copy never hypes the AI; it names
the framework (Apple Intelligence, Vision), says when it is optional and that descriptions can make mistakes.
The quiet copy and the still page are the same message: nothing here is trying to grab you.

## What to learn from it

- If the product is about images, let one great photograph be the whole hero and keep everything else off it;
  put the copy where the photo is already dark.
- Use a multi-stop scrim (dark, almost clear, darker) rather than one flat overlay, so the photo stays vivid in the
  middle and the text stays readable at top and bottom.
- Define a small ladder of white opacities as tokens for text and borders on images, and use only those.
- Open screenshots in a native `<dialog>` with a zoom toggle, and keep the plain link as the no-JS fallback.
- Bookend the page with the same kind of image and echo the product name in the last headline.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). One web font, Hanken Grotesk 400 to 800 from Google Fonts. 25 CSS tokens:
colours, the `--on-photo-*` ladder, `--scrim-hero`, `--overlay-band`. Radii: 11px buttons (`--radius-btn`), 12px
screenshots (`--radius-shot`), 9px pills, 7px / 5px app icon in nav / footer. Shadows: `--shadow-shot` (0 24px 48px
-16px at 18% plus a 1px 6% ring) and `--shadow-dialog`. Plain static HTML and one stylesheet, no framework.
Assets: [favicon](assets/favicon.svg), [OG image](assets/og-image.png) (the 512px app icon). The capture's
`assets/logo.webp` is the hero photo, not a logo: the logo detector picked the first large image.
