# Cricket Score BD — Bangladesh Cricket Hub

A single-page, static web app for Bangladesh cricket: upcoming fixtures, recent
results, Test career player stats, the ICC World Test Championship 2025–27
points table, and ICC team rankings — plus a live-score section that is honest
about having no feed.

**Live demo:** enable GitHub Pages on this repo (no build step, no server).

## What it does

- **Next-match countdown** — live ticking countdown to the 1st ODI vs South
  Africa, 1 Dec 2026, 11:30 GMT / 5:30 PM Dhaka.
- **Upcoming fixtures** — the 3 ODIs + 3 T20Is of the South Africa tour
  (1–13 Dec 2026), filterable by format.
- **Recent results** — the last four Tests (WI home series + SA away series),
  with full scores and filterable by result.
- **Player stats** — Test career figures for Mushfiqur Rahim, Mominul Haque,
  Shakib Al Hasan, Litton Das, Najmul Hossain Shanto and Towhid Hridoy;
  searchable and sortable by column. Includes a Hridoy spotlight (record
  242* vs West Indies, Sylhet).
- **Points table** — full WTC 2025–27 standings with PCT bars; Bangladesh
  highlighted at #6 (36.67%).
- **ICC rankings** — Test #8, ODI #9, T20I #8.
- **EN / বাংলা toggle** for the main UI strings.
- **Live score** — attempts a public ESPN scoreboard feed on load; if no
  feed answers or no Bangladesh match is live, it says so plainly. It never
  invents a score.

## Data — verified 28 November 2026

- Fixtures/results: ESPNcricinfo Bangladesh schedule, Cricbuzz, NDTV Sports.
- WTC table: Wisden / ICC standings after SA beat BAN in the 2nd Test,
  Centurion, 25 Nov 2026 (SA 77.78%, BAN 6th, 36.67%).
- Player stats: ESPNcricinfo Statsguru, “Most runs for Bangladesh in Tests”,
  post-Centurion snapshot.
- Rankings: ICC via Cricbuzz, published 25 Nov 2026.

All embedded data is frozen as of 28 Nov 2026 and cited in the page footer.
Scores change after every match — update the embedded data and the footer
date when you refresh it.

**Known caveat:** reports of a Bangladesh–Ireland series in the same window
conflict with the South Africa tour dates and could not be reconciled from
two independent sources, so no Ireland fixtures/results are included.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```
