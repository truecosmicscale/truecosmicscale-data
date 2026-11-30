# From 660 m to 5,262 km: Every Moon in the Solar System, To Scale

Data for the True Cosmic Scale video "From 660 m to 5,262 km: Every Moon in the Solar System, To Scale". Every size and
count in the video is a row in `facts.csv`.

## Files

| File | What it is |
|---|---|
| `facts.csv` | Every size, count and comparison used in the video: value, unit, source link, the sentence it rests on, and a status (`sourced` = taken from the cited page, `derived` = arithmetic on sourced rows, `weak` = an estimate too uncertain to draw; not drawn to scale in the video). |
| `credits.txt` | Every image in the video, with its credit line and source link. |

## What "59" means

The video draws the 59 moons of the seven planets that have a published diameter that is not marked `weak` here
(row `moons_with_measured_diameter` says exactly which rows count). That is "a published size we can draw", not "measured
from a photograph": most of the 59 were sized from spacecraft images, but about nine small inner moons of Uranus (Cordelia,
Ophelia, Bianca, Cressida, Desdemona, Juliet, Portia, Rosalind, Belinda) were probably sized from their brightness with an
assumed reflectivity, and Naiad and Thalassa are uncertain. The video says so.

- Diameters are twice the mean radius (the radius of a sphere of the same volume), from JPL's planetary satellite physical
  parameters unless a row cites a paper or NASA fact sheet.
- Aegaeon's 0.66 km is from resolved Cassini images (Thomas & Helfenstein 2020); an older, smaller brightness estimate was
  replaced by that shape fit.
- Moons of dwarf planets other than Pluto (for example Dysnomia) are not in the count of 59; Dysnomia is shown as a marker.

## Licence

Data and text: CC BY 4.0 (see `LICENSE` in the root of this repository). Please credit "True Cosmic Scale
(truecosmicscale.com)" and the original sources. No images are stored here; each image's own credit is in `credits.txt`.

## Corrections

Think a figure is wrong? Open an issue with your source and we will check it and correct it publicly.
