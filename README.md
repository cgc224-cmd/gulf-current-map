# Gulf Current Map

A live Gulf of Mexico ocean map for the Tampa Bay coast, styled after Earth Nullschool.

**Open it:** https://cgc224-cmd.github.io/gulf-current-map/

## What it shows
- **Animated currents.** NOAA CoastWatch blended near-real-time surface currents (0.25°, daily), drawn as moving streaks.
- **Color the water by:**
  - current speed
  - water temperature (NASA/JPL MUR, about 1 km)
  - temperature anomaly
  - sea surface height, for upwelling and downwelling (NOAA altimetry)
  - chlorophyll (NOAA VIIRS, gap-filled)
- **NOAA buoys.** NDBC stations, delivered through NOAA CoastWatch ERDDAP, showing latest water temp, wind, waves and pressure.
- **Tide stations.** NOAA CO-OPS high/low predictions.
- **Base maps.** Ocean-floor relief, dark, satellite, or the NOAA nautical chart.
- **Wind tab.** The live Windy.com map, centered on Tampa Bay.
- **Forecasts tab.** Windfinder spot forecasts and NWS marine point forecasts.

## How it stays up to date
Everything loads straight from NOAA when the page opens, so it always shows the newest day NOAA has published. There's no server to maintain.

Satellite and model data. Not for navigation.
