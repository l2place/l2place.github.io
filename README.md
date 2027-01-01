# Laplace — Portfolio

Personal portfolio and link hub: an infinite 3D cover-flow drum of project covers, with GitHub, Discord and Projects links.

Live site: https://l2place.github.io/

The site is a single `index.html` with inline CSS and JavaScript. There is no build step.

- `index.html` — the full page (WebGL2 renderer with a CSS 3D fallback, selectable with `?css`).
- `README.md` — these notes.

## Filling in the real content

- `COVER_SHEET_URL` in `index.html` — public URL of the 3312 × 2480 cover sheet (12 square covers in a 4 × 3 grid). While empty, each cover draws as a flat `#1E1E25` square.
- `PROJECTS` in `index.html` — the 12 `{ title, year, href }` entries used for the cover captions and click targets.

## Controls

- Wheel, trackpad, touch or mouse drag, and arrow / Page / Space keys turn the drum.
- Click a front-facing cover to open its project.
- `prefers-reduced-motion` removes the spring and entrance animation.
