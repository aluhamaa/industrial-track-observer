# Industrial track observer

Web viewer for HYSPLIT dispersion plumes from industrial point sources in north-west Russia
(Chagoda, Cherepovets, Kineshma, Kirishi), shown over NASA GIBS satellite imagery of the same day.

**Live page:** https://aluhamaa.github.io/industrial-track-observer/

## What it shows

- HYSPLIT hourly-mean concentration (`par1`, lowest layer), either one hour or the daily maximum,
  as contour lines, filled contours or grid cells (0.1° grid). Contours are drawn on log10
  concentration from the chosen threshold upward, every 1, ½ or ¼ decade.
- Background imagery of the selected date from [NASA GIBS](https://earthdata.nasa.gov/gibs):
  MODIS Terra/Aqua true colour and bands 7-2-1, Terra bands 3-6-7, VIIRS SNPP and NOAA-20
  true colour; or, without satellite data, OpenStreetMap (standard or Humanitarian style)
  or a plain background.
- An approximate satellite overpass hour at the source (nominal equator-crossing time;
  the real overpass varies by about ±1 h with the swath).
- A ruler for great-circle distance and bearing (clockwise from north).
- With *Shifted* on (it stays on when the date changes), for each MODIS overpass with cloud
  statistics: the plume and two copies of it shifted 50 km at right angles to its main axis
  (dashed), a thin line along that axis from the source, and a table with, for each distance
  ring around the source (0–10, 10–20, …, 150–200 km), the number of valid liquid-water
  pixels and their mean cloud effective radius for the plume and for both shifts together
  (in rings around their moved centres), and Δ = plume − shifted, in µm or as ln CER
  (Δln = ln plume − ln shifted). Liquid water: both MODIS cloud-phase products liquid.
  The plume is HYSPLIT at the hour the statistics used.

Data currently included: all four sources, 2018–2019.

## Usage

Pick a source and date in the panel, and an overpass for its numbers. Keys: ←/→ hour,
PageUp/PageDown day, space play/pause, P plume on/off, S shifted plumes on/off, M ruler,
Esc finish a ruler line. The view is stored in the URL, e.g.
`#loc=cherepovets&date=2018-07-16&h=8&bg=terra&style=lines`, so it can be bookmarked or shared.

To run locally: `python -m http.server 8765` in this folder, then open http://127.0.0.1:8765/.

## Data format

`data/index.json` lists the sources, their months and grid. `data/<source>/<YYYY-MM>.json.gz`
holds one month of daily HYSPLIT runs. Only non-zero cells are stored: per hourly frame a
delta-encoded flat cell index (`k = i * nlon + j`) and `round(20 * log10(concentration))`,
i.e. 0.05-decade steps (±6 %).

`data/overpass_index.json` lists the months with overpass numbers, and
`data/<source>/<YYYY-MM>.overpasses.json.gz` holds, per overpass, its time, the HYSPLIT hour
used, the plume's main axis (clockwise from north) and, per distance ring, the pixel count and
mean effective radius of the plume and of both shifts together. No other statistics are
published.

## Credits

Satellite imagery: NASA Global Imagery Browse Services (GIBS), part of NASA's ESDIS.
Map data © OpenStreetMap contributors. Dispersion: NOAA HYSPLIT model runs.
Built with [Leaflet](https://leafletjs.com) and [d3-contour](https://github.com/d3/d3-contour).

## Licence

© 2026 Andres Luhamaa. All rights reserved — the page and data may be viewed on the website but
not copied, modified or redistributed without permission. See [LICENSE](LICENSE); third-party
imagery, map tiles and libraries remain under their own terms.
