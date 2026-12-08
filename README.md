> **Moved.** This site is now part of [alps-snow](https://hlantuit.github.io/alps-snow/) (https://hlantuit.github.io/alps-snow/la-clusaz/); this repository only redirects there and is no longer updated. The code and data carry on in https://github.com/hlantuit/alps-snow.

# La Clusaz — neige & météo

A snow and weather observatory for **La Clusaz (Aravis, Haute-Savoie)**, published as a static site on GitHub Pages. French by default, with an English toggle. It is a sibling of [corbier-meteo](https://github.com/hlantuit/corbier-meteo), adapted to the Aravis.

## What it does

- **Bulletin:** a short text on the next days, always ending with the 14-day trend, written from the page's own numbers.
- **Now:** a relief map from IGN's RGE ALTI with buildings, lifts and pistes, a 15-day strip painting forecast fresh snow, snow on the ground or the rain–snow line, and the latest clear Sentinel-2 image.
- **Snow on the ground:** a snowpack model by 100 m band and slope/aspect, fitted to the morning snow depths of eight Météo-France stations around La Clusaz (925–1,965 m).
- **48 h / 15 days:** twelve models, each corrected for its own local temperature bias and weighted by its local score (verified against Le Grand-Bornand's automatic station and La Clusaz's snow reports); 51 ECMWF ensemble members.
- **Season and archive:** EC46 / SEAS5 anomalies, the season against 75 winters of ERA5, measured snow depth at La Clusaz.
- **Webcams:** the resort's Trinum cameras (village to Col de Balme).

Live forecasts are fetched by the visitor's browser from free, open services. A scheduled GitHub Action refreshes the slower products in `data/`.

## Publish it (one-off)

1. Create an empty **public** repository on GitHub named `clusaz-meteo`. GitHub Pages on private repos needs a paid plan.
2. Push this folder:
   ```bash
   git remote add origin https://github.com/hlantuit/clusaz-meteo.git
   git push -u origin main
   ```
   Alternatively, in GitHub Desktop use *File → Add local repository…*, pick this folder, then *Publish repository*.
3. **Settings → Pages:** set *Source* to *Deploy from a branch*, choose `main` and `/ (root)`. The site will appear at `https://hlantuit.github.io/clusaz-meteo/`.
4. **Settings → Actions → General:** set *Workflow permissions* to *Read and write*, so the Action can commit refreshed data.
5. **Actions → Update data → Run workflow** with `all`. This bakes the buildings, lifts and pistes, the first Sentinel-2 snow map, and fresh archive and verification files. It takes about 10 minutes.

### Optional: C3S multi-system seasonal forecast

1. Add your Copernicus/ECMWF Data Store personal access token as a repository secret named `ECMWF_DATASTORE_KEY` (*Settings → Secrets and variables → Actions*). The token is on your profile page at <https://cds.climate.copernicus.eu>.
2. Accept the licence of the dataset *seasonal-postprocessed-single-levels* once on the CDS website.

The key is only used inside the Action and never reaches the web page. Without it, the page shows SEAS5 only.

## Schedule (UTC)

| When | What |
|---|---|
| Every hour (:07) | AI-written bulletin (GitHub Models) → `data/bulletin.json` |
| Daily 05:17 and 17:17 | ERA5 archive, station snow depth → `data/climate.json` |
| Daily 11:43 and 15:43 | Sentinel-2 image → `data/snow/` |
| Mondays and Thursdays 03:41 | Model verification, biases and weights → `data/verification.json` |
| 2nd of the month | Buildings, lifts, pistes → `data/*.geojson` |
| 14th of the month | C3S multi-system seasonal forecast → `data/seasonal-c3s.json` |

Forecasts, observations and the snowpack model are fetched live by each visitor's browser, and again every 30 minutes while the page stays open.

## Methods in brief

- **Snowpack.** Hourly, per 100 m band: snowfall from the precipitation and wet-bulb temperature, degree-day melt (2 to 5 mm/°C/day through the season, plus rain heat), settling towards 350 kg/m³ (450 when wet). A precipitation factor (0.6–1.8) and a temperature offset (±2 °C) are fitted by grid search to the measured depths, weighted by distance (12 km scale) and age (10 days); the latest measurements then rescale the snowpack around each station's elevation (±350 m).

- **Phase and amount of snow.** Each model's own snowfall height is used when available, otherwise its freezing level minus 300 m, otherwise wet-bulb temperature. Fresh-snow depth uses the temperature-dependent density of Hedstrom & Pomeroy (1998). No precipitation gradient with elevation is assumed.
- **Verification.** Open-Meteo's *Previous Runs* archive (lead days 0–7) is compared with Météo-France hourly data from the data.gouv.fr tabular API, November to April. Scores used:
  - temperature: MAE after removing each model's own bias, hour by hour;
  - precipitation: ETS for days with ≥ 1 mm and ≥ 10 mm (06–06 UTC);
  - snow days: ETS for days with ≥ 5 cm of fresh snow in Le Corbier's morning report (ski seasons).

  Weights are 1/MAE² for temperature and ETS² for precipitation. One station and two winters so far, so treat the rankings as indicative.
- **Ensemble.** ECMWF ENS temperatures receive the IFS bias correction before snow is computed.

## Run locally

```bash
python -m http.server 8000   # then open http://localhost:8000
```

`tests/` contains an offline render harness: Playwright with synthetic data for every external service.

## Data and licences

Open-Meteo (CC BY 4.0) carrying Météo-France, MeteoSwiss, DWD, ItaliaMeteo, ECMWF, Met Office and NOAA models · Météo-France climatological data via data.gouv.fr (Licence Ouverte 2.0) · IGN Géoplateforme: RGE ALTI, LiDAR HD, BD TOPO (Licence Ouverte 2.0) · OpenStreetMap contributors (ODbL) · Copernicus Sentinel-2 via Element 84 Earth Search · NASA GIBS (MODIS/VIIRS) · ECMWF ERA5, SEAS5, EC46 · Copernicus C3S · webcams by Skaping (links only).

Libraries: MapLibre GL JS (BSD-3), D3 (ISC), Manrope font (OFL).
