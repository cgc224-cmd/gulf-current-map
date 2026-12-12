# Gulf Current Map

A live ocean map covering the whole Gulf of Mexico, the Florida Straits, the Keys and the Gulf Stream, built around the Tampa Bay coast and styled after Earth Nullschool.

**Open it:** https://cgc224-cmd.github.io/gulf-current-map/

## What it shows
- **Animated currents.** NOAA RTOFS ocean model surface currents (1/12°, about 8 km), drawn as moving streaks. Falls back to NOAA CoastWatch satellite currents (0.25°) if RTOFS is unavailable. Speed and density are adjustable.
- **Color the water by:**
  - current speed
  - water temperature (NASA/JPL MUR, about 1 km)
  - temperature anomaly
  - sea surface height, for upwelling and downwelling (NOAA altimetry)
  - chlorophyll (NOAA VIIRS, gap-filled)
- **Inshore tidal currents.** NOAA current prediction stations in Tampa Bay, the passes and the channels, shown as live arrows when you zoom in. Tap one for a 7-day flood/ebb chart.
- **Base maps.** Earth (dark, Nullschool-style), high-resolution satellite for flats and oyster bars, NOAA chart, and bottom relief, plus a link that opens the same spot in Google Earth.
- **Depths.** Depth contours, soundings, seabed and obstructions from NOAA electronic navigational charts, in feet, fathoms or meters.
- **Weather radar.** A live NEXRAD radar mosaic, looped over the last 50 minutes.
- **NOAA buoys.** NDBC stations, delivered through NOAA CoastWatch ERDDAP, showing latest water temp, wind, waves and pressure.
- **Tide charts.** Tap a blue dot to see a NOAA tide curve with highs, lows, a now marker and daylight shading, for 7 days.
- **Tap anywhere** for water temperature, current, sea height, chlorophyll, position, and distance and bearing from Egmont Key.
- **Measure.** A Google Earth-style ruler giving nm, miles, km and bearing for each leg.
- **Wind tab.** The live Windy.com map, centered on Tampa Bay.
- **Forecasts tab.** Windfinder spot forecasts and NWS marine point forecasts.

## How it stays up to date
Everything loads straight from NOAA when the page opens, so it always shows the newest day NOAA has published. There's no server to maintain.

Satellite and model data. Not for navigation.
