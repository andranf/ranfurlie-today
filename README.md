# Ranfurlie today

The course page for members and guests at Ranfurlie Golf Club: https://andranf.github.io/ranfurlie-today/ and its field book, `/book/`.

- `index.html` is edited here. Feeds: `ranfurlie-greens/members/day.json` (jobs, comps, 6th hole rain gauge, pins switch), `members/book.json` (field book), `pins/today.json` and `pins/greens.json` (only when pins are on), Open-Meteo (forecast). The 14-day rain strip appears by itself once `gauge.days` is in `day.json`: `[{"d":"2026-12-25","mm":0.0}, ...]`, with `null` for a missed reading.
- `book/` is built from `ranfurlie-greens/fieldbook/_build` (`python3 fieldbook/_build/build.py <greens repo> <this repo>`). Change it there, not here, or the next build puts it back. `book/season.js` holds what to look for each month, which months each plant flowers and who recorded each call. The front page reads it too.
- `pins/` is today's pins, one green at a time (29 Dec 2026). It is built from `ranfurlie-greens` `pins/_build` on the shed PC (`python3 public_dash/pins/_build/build.py`): change it there, not here. No slope maps, slope figures or staff tools ever go on this copy. The page, and the strip on the front page, stay off until `pins` is true in `day.json` (`members_day.py pins on`). To look before then: `/pins/?preview` and `/?pins`.
- Run the build after editing `index.html` as well. It checks every page, data file and file name here for species that are kept off public pages, and stops if it finds one.
- `book/calls/` holds short recordings from iNaturalist, CC0 or CC BY only. The person who made each one is credited on the species card. Only add a recording whose licence allows trimming (not ND or NC).

## Links for signs on the course

A printed sign can't be changed, so these addresses must keep working. Add new ones, but never rename or reuse one.

| Pattern | Opens |
|---|---|
| `/#<section>` | A section of the front page: `rain`, `week`, `now`, `solar`, `ponds`, `fb` |
| `/pins/` and `/pins/#<hole>` | Today's pins, or one hole, e.g. `/pins/#7` |
| `/book/#<species>` | One species card, by its id in `species.js`, e.g. `/book/#grasstriggerplant`, `/book/#banjofrog` |
| `/book/#at-<place>` | A marked spot: what's there, what's in flower or calling, and a log button that already knows the spot |
| `/book/#log` | The form for logging a find |

Places are in `PLACE` in `members.js`: `4th-planting`, `9th-pond`, `main-dam`, `1st-tee`. Ids are lower case with no spaces. An address that isn't recognised opens the page as normal, so an old sign never leads to an error.

| Where the sign goes | Address |
|---|---|
| 6th hole rain gauge | https://andranf.github.io/ranfurlie-today/#rain |
| 4th hole planting | https://andranf.github.io/ranfurlie-today/book/#at-4th-planting |
| Pond by the 9th tee | https://andranf.github.io/ranfurlie-today/book/#at-9th-pond |
| 1st tee or clubhouse | https://andranf.github.io/ranfurlie-today/book/#at-1st-tee |
| Main dam (spare) | https://andranf.github.io/ranfurlie-today/book/#at-main-dam |
