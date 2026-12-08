# Findow

https://findowmac.com/ · recorded 2026-12-08

> The headline is three giant keycaps, control, option and space, that press down when you hold the real keys: the app's shortcut is the hero.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Findow is a Mac app that does five jobs in one: find any window by typing, switch between saved workflows
(apps, window positions and browser tabs), tile windows into layouts or your own grid, line them up in a
scrolling strip, and hide everything except the window you are working in. It costs $9.99 once (a holiday
price, normally $19.99) with a 1-day free trial and a 14-day refund, and needs macOS 14 or later.

The site names its founder as **Sheik Ahamed** (in its JSON-LD); it was shared on X by the product account
[@findowmac](https://x.com/findowmac). Download the trial or buy it at [findowmac.com](https://findowmac.com/).

## Why it's nice

The app is driven by one shortcut, ⌃⌥Space, so the page makes the shortcut the headline. The H1 "Scrolling
window manager for Mac" is set inside two giant keycaps labelled control and option, and the third key,
space, is the amber Buy button. Hold Control and Option on your own keyboard and the keys on screen go down;
add Space and the amber key presses and the window finder opens in the demo below. You learn the product's
one gesture before you read a sentence about it, and every button on the page is a smaller version of the
same keycap.

## Palette

![Palette](palette.png)

The CSS names every colour; the keycap tokens describe the physical key (top, side, legend).

| hex | token | used for |
|---|---|---|
| `#e9e7e1` | `--bg` | the page, warm putty like an old keyboard case |
| `#dcd9d1` | `--bg-2` | alternate section bands |
| `#fbfaf7` → `#dedbd4` | `--card` → `--cap-lo` | keycap top gradient (light to shadowed) |
| `#b4b0a8` | `--side` | the keycap's side, drawn as a solid offset shadow |
| `#ffc56c` → `#f09d22` | `--lit-hi` → `--lit-lo` | the amber key: Buy, space, Download Findow |
| `#b06e0f` | `--lit-side` | the amber key's side |
| `#2a1a02` | `--on-lit` | text on amber |
| `#1b1b1d` | `--text` | headings, body, the dark "pressed" pills |
| `#5d5a53` | `--soft` | secondary copy |
| `#7d4e00` | `--accent` | amber-brown text accents, the "Yes" column in the comparison table |
| `#2b3f5e` | | navy of the app icon and the dark demo tiles |

Warm greys plus one lit amber key, the way a single coloured Escape or Enter key stands out on a keyboard.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| hero keycaps, H1 | Geist | 76.32px / 600, -3.05px tracking (-0.04em), 0.98 line height | Google Fonts (variable, 100 to 900) |
| key legends ("⌃ control", "⌥ option", "space") | Geist | up to 2.4rem / 500, `--legend` grey, set with CSS `::after` | Google Fonts |
| section headings | Geist | 56px / 600, -2.24px | Google Fonts |
| card titles (Find, Switch, Tile) | Geist | 36px / 600, -1.26px | Google Fonts |
| lead paragraph | Geist | 21px / 400, 30.45px line height | Google Fonts |
| body, nav keys | Geist | 17px / 400 and 600 | Google Fonts |

One family throughout; the tight, heavy display weight on the caps against the lighter legend is what sells
"printed keycap".

## Layout and composition

- Hero: three keycaps side by side, roughly a third of the width each, then the lead paragraph left and a
  Download keycap with "One payment. No subscription." right, then a hint: "Press ⌃⌥Space to try it on
  this page."
- Below the hero a strip of flags with "Loved in 62+ countries" (from a live download-stats API, hidden if
  the server sends nothing) and "Ask AI about Findow" keys that open ChatGPT, Claude, Perplexity, Google and
  Grok with a prefilled question.
- Then a long, calm page of sections, each a big Geist heading plus a working demo on a light card: a mock
  desktop you control with shortcut keys, "Five jobs. One ≈€9 app." as five keycap cards, the fourteen
  switcher styles, a monitor you can unplug, layout tiles, a grid editor, a comparison table with Findow's
  column tinted amber, and a FAQ.
- Navigation is a row of keycap pills; the Buy pill is amber.
- **Mobile** stacks the three keys vertically (each shorter, legend under the word), turns the nav into a
  horizontally scrolling row of keys that hides while you scroll down, and on touch-only devices adds an
  "On your phone?" bar that offers to send the page to your Mac, since the app cannot install on a phone.

## Signature moves

- **The shortcut is the headline.** H1 words live on keycaps whose legends are the keys of the app's
  shortcut; the real keyboard presses them.
- **Every control is a key.** One shared style gives pills, nav links, demo buttons and the hero a 3D keycap
  built from stacked `box-shadow`: an inset highlight, a solid offset "side" in `--side` (4px on buttons,
  14px on the hero), a 1px rim and a soft drop. On `:active` or `.down` the side shrinks, so the key sinks.
- **Shortcuts work on the page.** ⌃⌥1/2/3 switch the demo between Coding, Admin and Reading workflows, ⌃⌥T
  tidies, ⌃⌥→ steps the strip, ⌃⌥Space opens a typable window finder.
- **A typed intro.** On load each hero key plays a single `typed` keyframe (sink 8px, side shrinks), staggered
  at 0.25s, 0.37s and 0.49s, as if someone pressed control, option, space.
- **Prices in your currency.** A script converts every dollar amount to the visitor's currency, marked "≈"
  with the dollar price as tooltip; the capture, from Europe, shows "Buy for ≈€9".
- **The unplug demo.** A button unplugs a drawn monitor ("macOS piles everything onto the laptop") and plugs
  it back in ("Findow puts every window back where it was").

## Motion and interaction

At rest the hero is still: idle pixel change 0.0%, no `requestAnimationFrame` loop, no canvas, no animation
library. Motion is CSS and small scripts, and mostly waits for you.

![Mouse sweep over the hero](motion/hero-mouse.gif)

**Cursor.** No pointer effect (`reactsToCursor` false, nothing in [sweep-sheet.jpg](motion/sweep-sheet.jpg)).
The interaction is the keyboard: `keydown` and `keyup` on `document` press and lift the hero keys, and a blur
lifts them all.

**Scroll.** Headings, intros, keycap rows, ticks and FAQ items enter with an `IntersectionObserver` reveal,
staggered 60ms in groups of four. In the demos, CSS loops play on their own: the scrolling strip glides
(`glide3`, 8s, alternate), a Blackout panel closes (`shut`, 4.6s), a mouse clicks (`click`, 2.4s) and a caret
blinks (1.1s). The page has 10 sticky elements.

![Scroll](motion/scroll.gif)

**Hover and press.** Hover is restrained: `filter: brightness(1.05)` on every key, the same on the big
amber key ([hover-sheet.jpg](motion/hover-sheet.jpg)). The weight is in the press: 92 elements carry
`transform, box-shadow 0.5s cubic-bezier(0.16, 1, 0.3, 1)` plus `filter 0.2s ease`, and a 0.09s version for the
instant press. The demo windows move with `left, top, width, height 0.45s cubic-bezier(0.2, 0.8, 0.2, 1)`, so
tiling animates like the app.

**Reduced motion.** `prefers-reduced-motion: reduce` stops the strip, Blackout and mouse loops and the
quantity chip transition.

Full recording: [session.mp4](motion/session.mp4) · [cursor-zoom.jpg](motion/cursor-zoom.jpg) ·
measurements: [motion.json](motion/motion.json)

## Voice

The headline is the product category on three keys: "Scrolling window manager for Mac". The copy is short,
plain and second person ("Hold, tab, type. You're there.", "One key to clear the mess."), honest about limits
(the FAQ says a dedicated tool may go further on one job), and the comparison table cites its sources and
date. Copy and visuals say the same thing: this is a keyboard app, so the page is a keyboard.

## What to learn from it

- If the product has one gesture, make the hero perform it: set the headline on the controls the user will
  press, and wire them to the real input.
- Build one physical component (here a keycap from stacked `box-shadow`) and use it for every button, so the
  whole page feels like one object.
- Put the press, not the hover, at the centre of the interaction: a fast sink on `:active` and a slow
  springy return feel tactile.
- Turn feature sections into small working demos driven by the app's own shortcuts, so a visitor learns the
  keys before installing.
- On a desktop-only product, catch phone visitors with a "send it to my computer" bar instead of a
  download link that cannot work.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). One web font, Geist (variable, Google Fonts). 21 CSS tokens including
the keycap set (`--card`, `--cap-lo`, `--side`, `--lit*`, `--legend`) and `--ease: cubic-bezier(.16, 1, .3, 1)`.
Radii mostly 6 to 16px on keys and cards, up to 44px on the hero caps, 50% on flags and dots. Shadows: the
keycap stack in three depths (2px, 3px, 5px sides) and a soft purple-tinted drop on demo windows. Static HTML
with plain scripts; an X pixel runs only after consent for visitors in European time zones (the capture hid the
banner). Assets: [logo](assets/logo.png), [favicon](assets/favicon.png), [OG image](assets/og-image.jpg).
