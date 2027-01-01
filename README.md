# Laplace Links

A single-page personal link hub for Laplace.

Live: https://l2place.github.io/

Links: [GitHub](https://github.com/l2place) and [Discord](https://discord.com/users/567998036010336267).

## Files

- `index.html` — the whole page: inline CSS, animated background, particles, tap ripple, animated tab title, live visitor count
- `logo.jpg` — profile logo (also used for the circular avatar)
- `favicon.png` — browser tab icon, cropped from the logo
- `background.jpg` — full-bleed background artwork
- `README.md` — these notes

No build step. Open `index.html` or serve the folder statically.

## Notes

- Centered glass panel over the artwork: logo, name, handle, then a vertical pill stack for GitHub and Discord.
- The tab title types and erases "Laplace Links" in a loop.
- Background layers: slow pan/zoom artwork, drifting mist, a sweeping light beam, rising grain, soft bokeh orbs, dust particles, occasional streaks, and pointer ripples.
- Motion follows `prefers-reduced-motion` automatically (the manual toggle was removed).
- The live activity line reads from the existing public visitor counter on `https://l2place.github.io/` and stays hidden everywhere else or when the counter is unreachable. The displayed visits total adds 2 every 2 hours 30 minutes from 2027-01-01 00:00 UTC on top of the real recorded count (display only; the Worker data is unchanged).
