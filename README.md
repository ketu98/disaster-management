# Disaster Management: Darjeeling Hills Hazard Watch

An early-warning and prediction system for natural and man-made disasters. It starts with the Darjeeling–Kalimpong–Siliguri region, where landslides, flash floods, glacial lake outburst floods and earthquakes all occur.

It is meant to work **alongside** official warnings (NDMA / SACHET, IMD, CWC, state disaster authorities), not to replace them. Official alerts are relayed as they are. Anything this system predicts itself is labelled as a forecast.

## What's here

| Path | What it is |
|---|---|
| `viewer/index.html` | 3D hazard viewer: terrain, landslide risk, flood and Teesta surge, roads coloured by status, alerts, relief points. Open the file in a browser; no build step. |
| `docs/PLAN.md` | The plan: hazards, data sources, models, validation and roadmap. |

## Status

**Prototype.** The viewer runs on an approximate, generated terrain model and sample rainfall scenarios. Town, river and road positions are simplified but real. The October 2025 slide markers are approximate locations from news reports. Every risk number is sample data until the pipeline below is connected.

## Next steps (Week 1–4)

1. Pull open data for the region (bbox lon 88.0–88.7, lat 26.65–27.2): Copernicus/SRTM terrain, GPM IMERG rainfall, SMAP soil moisture, NASA LHASA output, GSI landslide inventory.
2. Map past landslides and floods.
3. Replay **3–5 October 2025** with only the data available before the rain, and check whether the model flags Mirik, Sukhia Pokhri and the Dudhia bridge area.
4. Feed real risk grids into the viewer in place of the sample model.

## Running the viewer

```bash
cd viewer
python3 -m http.server 8000
# open http://localhost:8000
```

three.js loads from the jsDelivr CDN.
