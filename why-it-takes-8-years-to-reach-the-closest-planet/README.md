# Why It Takes 8 Years to Reach the Closest Planet

Data for the True Cosmic Scale video on why Mercury is so hard to reach and stop at: Mariner 10 (flyby only), MESSENGER
(the first orbiter) and BepiColombo (eight years, nine flybys, a burn that ended early). Every number in the video is a
row in `facts.csv`.

## Files

| File | What it is |
|---|---|
| `facts.csv` | Every fact, figure and quote used in the script: value, unit, source link, the sentence it rests on, and a status (`sourced` = taken from the cited page, `derived` = arithmetic or geography on sourced rows, `weak` = no primary source found, or secondary sources only; a weak row is not narrated or shown). |
| `credits.txt` | Every image in the video, with its credit line and source link. |

## Notes

- Mariner 10's time to Mercury is 146 days (NASA dates). ESA's "Why so long" page says 147. NASA is used.
- MESSENGER's launch: NSSDCA gives 3 August 2004, 06:15 UT. A NASA summary table says 2 August (US local time). UT is used.
- MESSENGER's orbit insertion burn: NSSDCA gives 00:45 UT on 18 March 2011. A NASA key-dates table says 11 March, while its text says 18 March. NSSDCA is used.
- BepiColombo's Venus flyby dates: the ESA factsheet is used. A NASA page lists different months, which conflicts with ESA.
- The Mercury Transfer Module's thrust: ESA's factsheet gives up to 290 mN. Another ESA page gives 250 mN for the two thrusters. ESA does not explain the difference, so the video does not state a thrust figure.
- Europa Clipper's Earth flyby (3 December 2026): NASA says the gravity assist "changed its path and increased its speed". No numeric speed change is published, so none is shown.
- Distances from Earth: the minimum and maximum come from NASA's fact sheet. The averages are derived from NASA orbit sizes by the point-circle method (Physics Today article), so the video says "on average".

## Licence

Data and text: CC BY 4.0 (see `LICENSE` in the root of this repository). Please credit "True Cosmic Scale
(truecosmicscale.com)" and the original sources. No images are stored here; each image's own credit is in `credits.txt`.

## Corrections

Think a figure is wrong? Open an issue with your source and we will check it and correct it publicly.
