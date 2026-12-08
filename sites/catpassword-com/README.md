# Cat Password

https://www.catpassword.com/ · recorded 2026-12-08

> A password generator turned into a cosy rendered room: press Generate and a cat walks over the keyboard and types your password on the monitor.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Cat Password is a free password generator that runs entirely in your browser: passwords of 8 to 48 characters
from the letters, digits and symbols you pick, made with the browser's own crypto API and never sent anywhere.
Every new password comes with a short cat animation.

The maker is not credited on the site, in its code or its metadata. It went viral on X in December 2026
through many identical "who built this" posts, none of them by the maker. If you know who made it, open an
issue and they get the credit here. Try it at [catpassword.com](https://www.catpassword.com/).

## Why it's nice

A password generator is the most generic tool on the internet, and this one is the only one you'd show a
friend. The whole page is a single rendered scene, a sunlit low-poly room with a sleeping cat, and the
tool itself lives *inside* the scene: the controls are the UI of the green CRT-style monitor on the desk.
The joke ("pspsps", the noise you make to call a cat) is the placeholder password, and every Generate is
a tiny animated story that ends with the password on screen.

## Palette

![Palette](palette.png)

The screen UI has its own named tokens; the room colors come from the render.

| hex | token | used for |
|---|---|---|
| `#050905` | | the monitor's screen, near-black green |
| `#b8ff9d` | `--screen-ink` | phosphor green: labels, slider, buttons, the "Very Strong" dot |
| `#e3ffd8` | `--screen-hot` | the password itself, brightest green-white |
| `rgba(184,255,157,.68 / .2 / .42)` | `--screen-muted` / `--screen-dim` / `--screen-line` | secondary labels, inactive ticks, outlines |
| `rgba(7,28,10,.48)` / `(9,42,14,.78)` | `--screen-fill` / `--screen-fill-strong` | button and pill fills |
| `#f0dab5`, `#8d6b4c`, `#b59c8e` | | the room: warm sunlight, wood, dusty pink wall (from the render) |

Two worlds: warm, soft, analog room colors around one cold phosphor-green rectangle. The green is the only
saturated color on the page, so your eye always lands on the password.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| the password | `SFMono-Regular, Consolas, "Liberation Mono", monospace` | 81.6px / 400, soft green glow | system; without SF Mono it falls to the default monospace (Courier), which is what the capture shows and suits the CRT look |
| screen labels (`Char Set`, `> A-Z`, `cat-pass://shuffle`) | same mono stack | ~15 to 17px, bold | system |
| buttons, pills | Inter | 16px / 700, uppercase on GENERATE / COPY / HIDE | `ui-sans-serif` stack |
| About panel headline | Inter | 64px / 900, uppercase, -2.88px tracking ("MEET CAT PASSWORD") | system stack |

No web fonts are loaded (`loadedFontFamilies` is empty). Typewriter mono for everything "on screen",
heavy Inter only for the chrome around it.

## Layout and composition

- One screen, no scrolling. The render fills the viewport edge to edge; the monitor's screen is a
  positioned HTML layer on top of the image, so the tool is real text and real controls.
- On the screen: character sets as a terminal list on the left (`> A-Z`, `> a-z`, `> 0-9`, `> #!?`), the
  password centred, a vertical length slider with a 8 to 48 scale on the right, a sound toggle and a
  scene picker (`cat-pass://shuffle`) top left, strength (`Very Strong ●`) top right, copy / hide /
  GENERATE under the password.
- Only one element sits outside the scene: a dark pill "About" button top right.
- **Mobile is a different shot, not a crop.** The room is re-rendered in portrait: the camera pulls back
  to show a pendant lamp, two frames, the desk and the office chair. The screen only shows the password;
  the controls move into green glass pills at the top (lock, sound, video, strength, settings) and three
  big buttons at the bottom (HIDE, COPY, GENERATE).

## Signature moves

- **The tool lives inside the illustration.** The monitor in the render is the app's UI, styled as a
  phosphor terminal, so the product and the art are one thing.
- **Every click is a short film.** Generate plays one of five pre-rendered scenes in the room (keyboard
  walk, portal, telekinesis, mug nudge, stampede); the site's code names each with a delay before the
  password appears (about 1.6 to 1.7s) and a 1s reveal. In the keyboard walk the cat leaves its bed,
  crosses the keyboard, and the new password is on screen as if it typed it.
- **A scene picker as a URL**: `cat-pass://shuffle` with a dropdown to pick the cat's trick.
- **A placeholder that is a joke**: the empty state reads "Pspsps", with a blinking terminal caret.
- **A screen shake** (`stampede-screen-shake`, translate plus up to 1.9° rotation) for the stampede scene.
- **Sound** for the scenes, toggled from a speaker icon on the screen (its label reads "Turn audio off", so it starts on).

## Motion and interaction

At rest the page is still: idle pixel change 0.0%, no `requestAnimationFrame` loop, no canvas. The only
running animation is the caret (`terminal-caret`, 620ms, opacity 0 at 50%, infinite). The room is a still
render; the motion is all in the five WebM/MP4 scenes
(`walk`, `portal`, `telekinesis`, `mug-nudge`, `stampede`, with separate mobile versions), loaded as
muted, non-looping `<video>` elements and played on Generate.

![Mouse sweep over the hero](motion/hero-mouse.gif)

The cursor does nothing to the scene (no pointer effect), and scrolling does nothing (one screen):

![Scroll](motion/scroll.gif)

**Hover.** Every on-screen control lights up the phosphor: the text goes from `--screen-muted` to
`--screen-hot` and the GENERATE button gets a brighter fill and green glow
(`color, background, border-color, box-shadow 0.16s ease` on 6 elements). Panels open with
`transform 0.82s cubic-bezier(0.22, 1, 0.36, 1)`; tooltips fade and scale in from 0.96.
See [hover-sheet.jpg](motion/hover-sheet.jpg).

**Reduced motion.** The site declares `prefers-reduced-motion` rules.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
measurements: [motion.json](motion/motion.json)

## Voice

The screen says "Pspsps" until you press Generate. Everything is a cat pun or a terminal command
(`cat-pass://shuffle`, `> A-Z`); the About panel is a shouty "MEET CAT PASSWORD". Playful on the
surface, serious underneath: the FAQ explains local generation with `crypto.getRandomValues()` and that
nothing is stored.

## What to learn from it

- Put the product's UI inside a rendered scene (a screen, a notebook, a sign) instead of on a white page;
  keep the UI as real HTML layered over the image so it stays accessible and crisp.
- Turn the one action of a tool into a short pre-rendered video moment, and reveal the result when the
  video lands (a delay plus a 1s reveal), so every use feels like a reward.
- Re-render the scene for portrait rather than cropping the desktop shot; move controls into big
  thumb-sized buttons on mobile.
- Use one saturated color (here phosphor green) for everything interactive and keep the rest warm and
  muted.
- Make the empty state a joke that names the brand.

## Screens

Scroll story (one screen, nothing scrolls): ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). No loaded web fonts. Eight `--screen-*` tokens for the monitor UI.
Radii 8px (controls), 999px (pills), 2px. Shadows: a soft two-layer drop shadow on pills, and an inset
1px green ring plus 14px green glow on screen buttons. Next.js; strict Content-Security-Policy
(`style-src 'self'`). Assets: [logo](assets/logo.png), [favicon](assets/favicon.ico),
[OG image](assets/og-image.jpg).
