# Ranfurlie today

The course page for members and guests at Ranfurlie Golf Club: https://andranf.github.io/ranfurlie-today/ and its field book, `/book/`.

- `index.html` is edited here. Feeds: `ranfurlie-greens/members/day.json` (jobs, comps, 6th hole rain gauge, pins switch), `members/book.json` (field book), `pins/today.json` and `pins/greens.json` (only when pins are on), Open-Meteo (forecast). The 14-day rain strip appears by itself once `gauge.days` is in `day.json`: `[{"d":"2026-12-25","mm":0.0}, ...]`, with `null` for a missed reading.
- `book/` is built from `ranfurlie-greens/fieldbook/_build` (`python3 fieldbook/_build/build.py <greens repo> <this repo>`). Change it there, not here, or the next build puts it back. `book/season.js` holds what to look for each month.
