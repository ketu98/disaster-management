# Plan: Darjeeling Hills Hazard Watch

## Goal
Warn people in the Darjeeling–Kalimpong–Siliguri region about landslides, flash floods and river surges **before** they happen, using public data. Tell them where the nearest safe shelter is. Work alongside government systems, never against them.

## Why this region
- **3–5 Oct 2025:** extreme overnight rain caused landslides across Mirik, Kurseong, Sukhia Pokhri and Kalimpong. More than 20 people died, the Dudhia bridge (Siliguri–Mirik) collapsed, and NH10 was cut.
- **4 Oct 2023:** the South Lhonak glacial lake burst in North Sikkim. The Teesta surge destroyed the Chungthang dam and killed dozens downstream. Studies say the lake is still unstable.
- **2011:** the Sikkim earthquake shook this whole area.

## Hazards and how predictable they are

| Hazard | Predictable? | Approach |
|---|---|---|
| Landslides | Yes, 1–3 days ahead, as probability | Slope + geology + soil moisture + rainfall forecast → ML model (start from NASA LHASA 2.0, retrain on local data); Sentinel-1 InSAR for creeping slopes; Sentinel-2 change detection for new scars and cuts |
| Flash floods (Teesta, Balason, Mahananda, Mechi) | Yes, hours to days | Catchment rain forecast → runoff → height above river (HAND) for inundation; CWC gauges where public |
| Glacial lake outburst (Teesta) | Burst timing no; downstream arrival yes | Track lake area from satellite; model surge travel time to Rangpo, Melli, Teesta Bazaar, Sevoke |
| Cyclone remnants / extreme rain | Yes | ECMWF AIFS open data, Google WeatherNext (open weights) |
| Earthquakes | **No** | Hazard maps, aftershock forecasts, instant detection, pre-mapped safe spaces |

## Data sources (all open)
- Terrain: Copernicus DEM 30 m / SRTM
- Rainfall: GPM IMERG (past), ECMWF AIFS and WeatherNext (forecast)
- Soil moisture: SMAP
- Landslides: NASA LHASA 2.0 (github.com/nasa/lhasa), NASA Global Landslide Catalog, GSI inventory (Bhukosh)
- Imagery: Sentinel-1 (radar), Sentinel-2 (optical)
- Infrastructure: OpenStreetMap (roads, hospitals, schools)
- Official alerts: SACHET CAP feed, IMD, USGS, GDACS

## Architecture
1. **Ingest:** scheduled jobs pull forecasts, rainfall, soil moisture and imagery for the bbox.
2. **Models:** one per hazard, producing a risk grid per forecast hour.
3. **Impact:** combine risk with population, roads, hospitals and shelters.
4. **Serve:** risk grids as tiles or JSON → viewer and alerts.
5. **Alert:** clearly labelled forecasts; official alerts relayed as they are.

Stack: Python for the geospatial work (xarray, rasterio, scikit-learn / LightGBM). Azure Functions + Blob Storage + Cosmos DB for serving. The viewer is static three.js.

## Validation (must pass before any public alert)
- Replay Oct 2025 and Oct 2023 using only the data available beforehand.
- Publish the hit rate and false alarm rate.

## Roadmap
- **Weeks 1–4:** data pipeline, past-events map, Oct 2025 replay, real data in the viewer.
- **Months 2–3:** daily automated forecast, alerts for saved locations, offline maps.
- **Monsoon 2027:** live pilot with local partners (district disaster office, North Bengal University, NGOs); field sensors on 2–3 risky slopes.
