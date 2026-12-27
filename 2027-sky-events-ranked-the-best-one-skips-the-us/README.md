# 2027 Sky Events, Ranked: The Best One Skips the US

Data for the True Cosmic Scale video that ranks the big sky events of 2027 (eclipses, three meteor showers and the planets)
by one fixed set of rules and adds up the points for London, New York and Los Angeles. Every number in the video is a row
in `facts.csv`.

## Files

| File | What it is |
|---|---|
| `facts.csv` | Every fact, figure and rule used in the script: value, unit, source link, the sentence it rests on, and a status (`sourced` = taken from the cited page, `derived` = arithmetic, geography or this video's own rule applied to sourced rows, `weak` = secondary source only; a weak row is not narrated or shown). The `scores` and `rubric` sections hold the ranking rule and each event's points. |
| `credits.txt` | Every image in the video, with its credit line and source link. |

## Notes

- The rubric rows are this video's own rules (status `derived`), not sourced numbers. Order comes only from the table.
- Meteor shower dates, rates (ZHR) and peak times come from the International Meteor Organization's 2027 Meteor Shower Calendar
  (a PDF dated 3 July 2026). Peak times are forecasts. For the Quadrantids the calendar says "shortly after 03 h UT" on 4 January;
  this table uses 03:25 UT and the calendar's stated uncertainty of about 2.5 hours.
- City points for the Quadrantids rest on the radiant's height above the horizon at the peak (radiant RA 230, Dec +49), computed
  for each city. Any peak time between about 01:55 and 06:55 UT gives the same points, so a small shift in the forecast does not
  change the ranking.
- Countries on the 2 August 2027 totality path: NASA's eclipse page (science.nasa.gov, read 26 December 2026) lists ten.
  The older GSFC decade page lists eight; NASA's page is used.
- The 6 February 2027 annular eclipse regions are NASA's wording from the same page.
- One row is `weak`: `tse_london_obscuration_pct` (42 % of the Sun covered in London). Only a secondary source gives it, so the
  video does not show or say it.
- Sources are revised as events approach. A row changes only with a cited source.

## Licence

Data and text: CC BY 4.0 (see `LICENSE` in the root of this repository). Please credit "True Cosmic Scale
(truecosmicscale.com)" and the original sources. No images are stored here; each image's own credit is in `credits.txt`.

## Corrections

Think a figure is wrong? Open an issue with your source and we will check it and correct it publicly.
