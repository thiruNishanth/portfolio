# Nishanth Kumar R — Animated Story Portfolio

A single-page, scroll-driven motion-graphics portfolio. The page is a story:
an engineer starts a machine → a pen is manufactured → a robotic arm hands it
off → it lands on an executive desk → the same person introduces himself,
shows his design work on a laptop, walks you to the marketing whiteboard,
and finally hands you his card.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole portfolio — HTML, CSS, SVG scenes and GSAP animation in one file |
| `assets/gsap.min.js` | GSAP animation engine (vendored locally, works offline) |
| `assets/ScrollTrigger.min.js` | Scroll-driven animation plugin |

## Run it locally / in Antigravity

1. Open this folder in Antigravity (**File → Open Folder**).
2. Open `index.html` and preview it:
   - easiest: ask the Antigravity agent to "serve index.html and open a browser preview", or
   - run `python3 -m http.server 8000` in the terminal and open `http://localhost:8000`.
3. Scroll slowly — every animation is driven by the scrollbar, not by timers.

## What to edit (search for `[` in index.html)

All placeholder content is wrapped in `[ square brackets ]`:

- **Creative Works tiles** — replace the 6 gradient tiles with `<img>` of your real designs.
- **Featured Projects** — 3 cards: title, outcome paragraph, role/tools/year tags.
- **Experience Timeline** — real dates, college name, internships.
- **Skills & Toolbox** — your actual tools.
- **Awards / Experiments** — real entries.
- **Business card** — phone, LinkedIn, city (email is already in).

## Deploy free

GitHub Pages: repo **Settings → Pages → Deploy from branch** → pick the branch, root folder. Done.
