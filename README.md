# Laplace — Profile

A single-page personal link hub for Laplace.

Live: https://l2place.github.io/

Links: [GitHub](https://github.com/l2place) and [Discord](https://discord.com/users/567998036010336267).

## Files

- `index.html` — the whole page: inline CSS, motion toggle, particles, card interactions, live visitor count
- `avatar.jpg` — profile avatar
- `background.jpg` — background artwork
- `favicon.svg` — site icon

No build step. Open `index.html` or serve the folder statically.

## Notes

- Centered glass profile panel over the dark cinematic backdrop: avatar, name, handle, then two link buttons (GitHub, Discord), with a live activity line and centered footer.
- Motion follows `prefers-reduced-motion` and can be toggled in the header; the choice is stored in local storage.
- The live activity line reads from the existing public visitor counter on `https://l2place.github.io/` and stays hidden everywhere else or when the counter is unreachable. The displayed visits total adds 2 every 2 hours 30 minutes from 2027-01-01 00:00 UTC on top of the real recorded count (display only; the Worker data is unchanged).
