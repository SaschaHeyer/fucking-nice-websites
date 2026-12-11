# Cofounder

https://cofounder.co/ · recorded 2026-12-11

> Solarpunk New York rooftop gardens meet crisp software demos, stitched together with scroll-driven pixel dissolves and one continuous fictional company story.

![Desktop](screenshots/desktop-hero.jpg)

## The project
Cofounder is an AI company operating system for solo founders and small teams, coordinating specialized agents across engineering, sales, marketing, design, finance, and operations with their own managed email, CRM, ads, billing, code repos, and databases. It runs on web and iOS and also exposes its company infrastructure via MCP, CLI, and API so other coding or chat agents can plug into it. Cofounder is built by [The General Intelligence Company](https://www.generalintelligencecompany.com/) of New York (founded in January 2025 by Andrew Pignanelli and Abhishyant Khare); follow them at [@intelligenceco](https://x.com/intelligenceco) or on [GitHub](https://github.com/General-Intelligence-Company). No individual web designer is credited on the site. Plans start at $20/month (up to $200/month) at [cofounder.co](https://cofounder.co/) and [app.cofounder.co](https://app.cofounder.co).

## Why it's nice
Most autonomous-agent sites reach for dark mode, neon purple, and abstract sci-fi nodes. Cofounder goes bright daytime solarpunk instead: a sunlit New York rooftop garden where robotic arms pick tomatoes and water beds beside a reflecting pool, paired with warm `#f5f5f2` paper surfaces and clean, tactile product UI. Rather than scattering unrelated mockups down the page, almost every section follows one fictional business—a founder named Lyria selling Hoverboards—before handing off to seven real companies Cofounder is running live. Canvas pixel dissolves stitch the painted worlds to the UI paper, and the footer brings the motif home by assembling the wordmark out of translucent glass-beveled pixel tiles over a coastal meadow.

## Palette
![Palette](palette.png)

| hex | token | used for |
|---|---|---|
| `#f5f5f2` | `--color-surface`, `--background` | main page background, primary hero CTA fill, pixel-dissolve fill |
| `#fbfbf8` | `--color-surface-raised` | raised cards, nav bar on light sections, interactive app chrome |
| `#e8e7e6` | `--color-border-light` | card borders, subtle section hairlines |
| `#171717` / `#202020` | `--foreground`, `--color-ink-ui-solid` | headlines, dark CTA fills ("Sign up", footer "Run a company") |
| `#262323cc` / `#262323b3` / `#26232380` | `--color-ink`, `--color-ink-muted`, `--color-ink-faint` | body ink, two-tone split headlines (dark first line, muted second line), captions |
| `#34a853` | `--color-feature-success` | live-status dots, revenue badges, active indicators |
| `#539ad3` / `#2d6b7a` / `#183438` | measured from artwork & dark cards | rooftop sky blue, reflecting pool teal, deep slate backdrops |

The UI stays almost strictly neutral warm stone (`#f5f5f2`–`#fbfbf8`) and charcoal ink (`#171717`–`#262323`), letting the saturated daytime sky blues, tomato reds, and meadow greens inside the illustrations and live-site cards carry all the color.

## Typography

| role | family | at 1440 wide | source |
|---|---|---|---|
| wordmark | PP Mondwest (`Cofounder Mondwest` / `InfrastructureWordmark`) | pixel-serif wordmark in header, card, and footer | self-hosted (`ppmondwest-wordmark.woff2`) |
| display (h1) | TT Neoris Variable (`neoris`) | 46px / 400 / 49.68px line / normal tracking | self-hosted (`tt_neoris_variable`) |
| section heads (h2) | TT Neoris Variable (`neoris`) | 40px / 400 / 46px line / normal tracking | self-hosted |
| panel titles (h3) & chat UI | Geist (`chatFont`) | 37.44px / 400 / 42.68px line / -0.94px tracking | self-hosted (`geist_latin`) |
| body, nav, buttons | TT Neoris Variable (`neoris`) | body 16px / 400–460 / 22.4–24px line; nav 15px / 410 | self-hosted |
| metrics, timestamps, UI labels | IBM Plex Mono & Inter | 400–500 weights for tabular figures, badges, and live logs | self-hosted (`/fonts/site-webfonts/`) |

A quiet, geometric-humanist sans (TT Neoris Variable) keeps headlines light at weight 400, while PP Mondwest injects a crisp pixel-serif personality in the logo that echoes the canvas pixel transitions.

## Layout and composition
Full-bleed 100vh illustrated hero with left-aligned headline and CTAs over open blue sky, a stack of glass notifications over a phone in the bottom-right foreground, and a centered live-status pill ("See 7 companies Cofounder is running ↓") anchored at the bottom edge. Below the pixel dissolve, the page settles onto a single centered column on `#f5f5f2` paper: an interactive macOS-style workspace window with a 3-column feature caption strip beneath it, a full-width 3-panel expanding horizontal accordion ("1 Start", "2 Build", "3 Sell"), an asymmetric 2-column bento grid of 6 capability cards (alternating wide/narrow splits), a 4-card sparkline KPI row above a 7-company pill switcher and card carousel, and a centered closing CTA above the scenic meadow footer. Cards sit flush with soft inset top highlights (`--shadow-raised`) and crisp 1px borders (`#e8e7e6`), with radii of 8px on buttons, 12px on inner panes, and 18px on bento shells. On mobile (390px wide), the nav collapses to the wordmark, "Sign up >", and a frosted hamburger button; the hero crops onto the watering robot arm with two stacked notifications above the phone; and the bento grid stacks cleanly into a single column.

## Signature moves
- **Scroll-reactive pixel dissolves (`PixelTransitions`).** Two full-bleed `1440×354` 2D canvases sit at the bottom of the hero and the top of the footer (`z-index: 150`, `pointer-events: none`). As you scroll past them, they redraw a 22px checkerboard grid (12px on mobile) of `#f5f5f2` and `#ebebe5` squares whose band height grows or shrinks with viewport progress, dissolving the painted sky straight into the page background.
- **One continuous fictional company across the whole page.** Almost every demo shows Lyria's fictional "Hoverboard" startup (`hoverboard.co`, goal: 40 preorders by Dec 7): the hero notifications report skate-shop outreach and preorders, the clickable workspace demo runs Hoverboard's Mail/Messages/Tasks/Analytics, the `2 Build` accordion panel shows a robot stacking `HOVERBOARD` shipping boxes, and all six bento cards render Hoverboard's LLC setup, corporate card, floating hoverboard storefront, Brooklyn Bridge TikTok post, `$11,970` revenue chart, and CRM contacts.
- **Painted scenery inside every UI bento card.** Instead of placing product screenshots on flat gray slabs, each of the six capability cards nests its translucent white UI window over a sunlit sky, ocean, or dandelion meadow background—tying the software frames back to the hero and footer worlds.
- **Consistent foreground prop across the 3-stage journey.** In the expanding `1 Start` / `2 Build` / `3 Sell` accordion, the same wooden tray holding a white smartphone sits in the lower-right foreground of all three scenes (park picnic with a watering quadcopter, warehouse crane, and sunset Brooklyn Bridge with a blimp), anchoring the eye while the environment transforms behind it.
- **Real autonomous companies at the bottom.** After demonstrating the workflow on Hoverboard, the page pivots to proof: seven real live businesses (`Vacancy`, `Patina`, `Bristle`, `Corsage`, `Contrast`, `Forth`, `From the Group Chat`) with shared aggregate charts (9,412 visitors, 33,301 social views, 19 active users, $96 revenue), looping `.mp4` site previews, and timestamped agent action feeds.
- **Glass-beveled pixel wordmark in the footer (`FooterWordmark`).** As the footer scrolls into view (`IntersectionObserver` at 25% threshold), a pair of `1238×231` 2D canvases assemble "Cofounder" pixel by pixel over 1.1 s (28 discrete steps), drawing a drop shadow plus white top/left bevel highlights and a dark bottom edge on every tile so the letters read like frosted glass blocks floating over the meadow.

## Motion and interaction
![Hero sweep](motion/hero-mouse.gif)
![Scroll](motion/scroll.gif)

[session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) · [hover-sheet.jpg](motion/hover-sheet.jpg) · [motion.json](motion/motion.json)

- **On its own:** 1.71% of the first screen changes per second at idle (`requestAnimationFrame` averages 98 calls/s across active loops). The rooftop garden hero runs a looping muted `<video>` (`cofounder-rooftop-garden-loop.webm`) animating the pouring water, pool ripples, watering-can spray, and robot arms. Above the phone, `HeroNotifications` spawns three cards on load (at 500ms, 1600ms, and 2700ms) and then cycles through five Hoverboard updates every 2.68s (`notification-enter` 550ms, `notification-exit` 320ms), pausing automatically via `IntersectionObserver` and `visibilitychange` when off-screen or hidden. Down the page, the `1 Start` accordion runs an 18.5s linear `stageTimer` bar, the `Hoverboard` identity card types out LLC fields at 34ms per character (`identityLetter` 140ms + `identityCaret` 900ms), the hoverboard storefront gently levitates (`boardFloat` / `boardShadow`, 4.8s infinite), and the live-business showcase plays five muted looping `.mp4` site captures.
- **Scroll:** Zero sticky CSS elements (`stickyElements: 0`) and zero CSS scroll timelines (`scrollTimelines: []`). Instead, a passive window scroll listener updates the two `PixelTransitions` canvases (`1440×354`) via `requestAnimationFrame`, and 26 `IntersectionObserver` instances gate off-screen demos and trigger the 28-step `FooterWordmark` reveal. The interactive workspace section also captures `wheel` events so scrolling inside an app pane works without trapping the main page once that pane hits its edge.
- **Cursor:** No decorative hero cursor effect—the `cursorTests` spike at `(1036, 558)` (9.77% near vs 1.71% far in [cursor-zoom.jpg](motion/cursor-zoom.jpg)) is the hero notification stack cycling during the sample window, and the window `mousemove` listener belongs to analytics rather than a visual effect. Eighteen chart overlays set `cursor: crosshair` for interactive scrub tooltips across the KPI and revenue graphs.
- **Hover:** Restrained and tactile (139 `:hover` rules). Primary hero buttons subtly darken on hover ("Run a company" shifts `#f5f5f2` → `#ededea`; "Download for iOS" deepens its frosted glass fill by 2.95% pixel diff), workspace rail tiles pop into alignment, and hovering the hero's bottom live-status pill (`See 7 companies Cofounder is running ↓`) lifts it 1px, nudges the arrow down 2px, and reveals a mini chart popover via a `clip-path` wipe.
- **Timing worth copying:** Almost all UI spring settles share `cubic-bezier(0.22, 1, 0.36, 1)`—`transform 0.6s` on 64 elements, `height 0.65s` on 80 elements, and `transform/box-shadow 0.4s` on 21 elements—paired with snappy `0.14s–0.18s ease` micro-hovers and `clip-path 2s cubic-bezier(0.45, 0, 0.2, 1)` for chart reveals.
- **Reduced motion:** Thoroughly supported (`reducedMotionSupport: true`), with `@media (prefers-reduced-motion: reduce)` rules across its CSS modules and JS `matchMedia` listeners that jump `FooterWordmark` straight to its final frame and skip animated transitions.

## Voice
"Cofounder runs your entire company with AI" — plain, concrete, and almost stubbornly un-hyped. Headlines follow a two-tone split (bold claim in dark charcoal, quiet follow-through in muted gray) and stay focused on tangible business chores—incorporation, preorders, skate shops, ad spend, support replies—while the dreamy solarpunk artwork supplies all the optimism and wonder.

## What to learn from it
- Tell one continuous fictional story through every product mockup on your landing page—same founder, same product, same goal—then switch to real live customer examples at the end for proof.
- Replace hard horizontal section breaks between full-bleed art and light UI paper with a scroll-driven canvas pixel dissolve that uses the page's exact background color.
- Frame software UI cards over bright, atmospheric scenery instead of gray boxes when you want technical tools to feel calm and human.
- Keep one physical foreground anchor (here, a wooden tray and phone) in the same corner across multi-scene feature panels so switching steps feels like changing the world around the same user.
- Gate every looping video, timer, and canvas reveal with `IntersectionObserver`, `visibilitychange`, and `prefers-reduced-motion` so an animation-rich landing page stays polite off-screen and accessible.

## Screens
Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured
Brand data: [brand.json](brand.json). Page dimensions at 1440 wide: `1440×8676` px across 34 sections; theme color `#F5F5F2`. Fonts loaded: TT Neoris Variable (`neoris`), Geist (`chatFont`, 100–900), PP Mondwest (`Cofounder Mondwest`, `InfrastructureWordmark`), IBM Plex Mono (400, 500), Inter (400, 500); `departureMono` is declared in CSS but unloaded on this page. Notable CSS tokens: `--color-surface: #f5f5f2`, `--color-surface-raised: #fbfbf8`, `--color-border-light: #e8e7e6`, `--color-feature-success: #34a853`, `--shadow-raised`. Common radii: `2.5px` (69), `50%` (60), `8px` (53), `12px` (51), `999px` (27), `18px` (27). Shadows rely heavily on 1px inset top highlights paired with soft slate drop shadows (`rgba(21, 43, 48, 0.125–0.15)`). Tech hints: Next.js (Turbopack chunks), Tailwind CSS v4 utilities alongside hashed CSS Modules, 6 canvases (2D), 7 looping muted videos (`.webm` / `.mp4`).
