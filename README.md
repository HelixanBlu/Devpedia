# Devpedia

An interactive encyclopedia of the languages that build software. Phase 1 is the landing page:
a black, bone and orange editorial page built around a 3D orbit of six languages.

## Run

```bash
npm install
npm run dev
```

```bash
npm run build
npm run preview
```

## Stack

- React 19 + Vite
- React Router for `/languages/:id` entry routes
- GSAP 3 with ScrollTrigger (`@gsap/react`) for the pinned orbit scene, scrubbed manifesto and
  bento reveals
- CSS 3D transforms for the orbit itself — real DOM cards with logos and descriptions, no WebGL
- Anton from Google Fonts for display headings, Satoshi from Fontshare for body copy, monospace system stack for annotations
- No CSS framework: the design system lives in `src/index.css` custom properties

## Structure

```
src/
  App.jsx                   router shell and shared ambient layers
  index.css                 tokens, reset, shared primitives
  App.css                   landing section styles
  data/languages.js         language content, official links, timeline
  lib/gsap.js               single GSAP entry point
  pages/
    Landing.jsx                      the atlas landing page
    LanguageDetail.jsx  .css         reusable entry page
    NotFound.jsx                     unknown route or unknown entry
  components/
    Nav.jsx  EntryNav.jsx  ScrollToTop.jsx
    Hero.jsx
    SolarSystem.jsx  SolarSystem.css  landing backdrop: orbiting logos, cursor parallax, scroll dim
    OrbitAtlas.jsx  OrbitAtlas.css   3D orbit: drag, drift, keyboard, scroll scrub
    Inside.jsx                       gapless bento of entry anatomy
    Manifesto.jsx                    word scrub + language marquee
    Closing.jsx                      CTA and footer
```

## Routes

- `/` — the landing page and orbit
- `/languages/:id` — one entry: `python`, `java`, `php`, `cplusplus`, `javascript`, `dart`

A card's surface selects it in the orbit; the arrow in its corner links to its entry page. The
entry page is a reusable shell — overview, particulars, official reference and sibling links —
with the editorial body scheduled for the next phase.

Hosting must rewrite unknown paths to `index.html` so `/languages/*` resolves on a direct visit.

## Interaction notes

- The orbit drifts slowly, responds to dragging with inertia, and can be driven with the arrow
  keys or by selecting a card.
- The selected language is kept in the URL (`/?lang=java`), so any card can be linked. A shared
  link opens with that language already at the front; it does not force a scroll.
- The arrow-up-right on each card is a real link to `/languages/:id`; it sits beside the select
  button rather than inside it, so selecting and navigating never fire each other.
- On screens at least 1180px wide and 800px tall the section pins and the ring is scrubbed by
  scroll; elsewhere the ring responds to the section passing through the viewport.
- Everything honours `prefers-reduced-motion`: no drift, no pin, no scrubbed reveals.

## Credits

Technology logos are the property of their respective owners, vendored from
[Devicon](https://github.com/devicons/devicon) (MIT). See `src/assets/logos/LICENSE-devicon.md`.
