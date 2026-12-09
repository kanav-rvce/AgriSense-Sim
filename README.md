# AgriSense-Sim

**A digital twin for crop health: simulate field conditions, pull live weather, and see crop stress before it shows in the field.**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

Crop stress is usually noticed after the damage is done. AgriSense-Sim is a "mission control" dashboard that fuses soil moisture, air temperature, humidity and solar radiation into one **Health Index**, computes the **Vapor Pressure Deficit (VPD)**, and projects how many hours remain before the soil reaches the wilting point.

**Contents:** [Highlights](#highlights) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Architecture](#architecture) · [Crop model](#crop-model) · [Setup](#getting-started) · [Limitations](#scope-and-limitations)

![Dashboard](docs/screenshots/01-dashboard.png)

## Highlights

- **Two data modes.** Simulation mode uses sliders for what-if scenarios. Live Feed mode reads temperature and humidity from the OpenWeatherMap API at the field's coordinates, with input validation, a 5 s timeout and a 10-minute cache.
- **Unified Health Index (0–1).** A weighted fusion of moisture (40%), temperature (40%) and light (20%), tuned per crop, mapped to Healthy / Stressed / Critical.
- **VPD from first principles.** Uses the Tetens equation for saturation vapour pressure, so atmospheric drying stress is quantified in kPa.
- **Multispectral-style scan.** Uploads a true-colour image and renders a proxy thermal-stress map with OpenCV (histogram equalisation plus a plasma colormap), with a Plotly intensity histogram.
- **24-hour projection.** Models soil-moisture decay from crop water demand, temperature and humidity, and reports the **time to criticality**.
- **One-click PDF audit.** Exports the twin's current state as a field audit report.
- **Custom UI.** Cyberpunk and glassmorphism styling injected into Streamlit through CSS.

## Screenshots

### Thermal stress scan

Upload a field image and get a side-by-side true-colour and stress view, plus a pixel-intensity distribution. The image shown is a synthetic demo field, not real drone data.

![Thermal scan](docs/screenshots/02-thermal-scan.png)

### 24-hour projection and geospatial view

![Analytics](docs/screenshots/03-analytics.png)

### Terminal log and PDF audit export

![Terminal](docs/screenshots/04-terminal-audit.png)

## How it works

**Vapour pressure deficit**

```
SVP = 0.61078 · exp(17.27·T / (T + 237.3))      # kPa
VPD = SVP · (1 − RH/100)
```

**Health Index**

```
moisture_score = 1 − |M − M_opt| / 100
temp_score     = 1 − |T − T_opt| / 50     (cold-stress penalty below T_min, 0.1 above T_max)
light_score    = min(radiation / 1200, 1)

health = 0.4·moisture_score + 0.4·temp_score + 0.2·light_score
```

| Health Index | Status |
|---|---|
| ≥ 0.70 | Healthy |
| 0.40 – 0.70 | Stressed |
| < 0.40, or T beyond crop limits | Critical |

**Moisture projection.** Hourly decay is `max(0.1, crop_factor · (0.3 + 0.7·T/30) − 0.15·RH/100)`. The first hour at which projected moisture reaches the 15% wilting point is reported as time to criticality.

## Architecture

```
app.py          Streamlit UI: sidebar controls, metrics, tabs (Scan / Analytics / Terminal)
engine.py       Fusion model, VPD, OpenWeatherMap client (cached), PDF report
config.py       Per-crop biological limits and water-demand constants
ui_styles.py    Custom CSS theme
```

```mermaid
flowchart LR
    S[Sliders] --> E[Fusion engine]
    W[OpenWeatherMap API] -->|live temp, humidity| E
    E --> H[Health Index, VPD, alerts]
    E --> P[24 h moisture projection]
    I[Uploaded image] --> C[OpenCV stress map]
    H --> UI[Streamlit dashboard]
    P --> UI
    C --> UI
    UI --> R[PDF audit report]
```

## Crop model

Rice, Wheat, Tomato, Corn, Soybean and Potato, each with an optimal moisture, minimum, optimal and maximum temperature, and a water-demand factor (see [config.py](config.py)). Alerts fire for cold stress, thermal death-point exposure and severe dehydration.

## Tech stack

| Layer | Technologies |
|---|---|
| UI | Streamlit, custom CSS |
| Computation | NumPy, Pandas |
| Vision | OpenCV, Pillow |
| Charts | Plotly |
| Data source | OpenWeatherMap REST API (requests) |
| Reports | fpdf2 |

## Getting started

Requires Python 3.11+.

```bash
git clone https://github.com/kanav-rvce/AgriSense-Sim.git
cd AgriSense-Sim
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py          # http://localhost:8501
```

Simulation mode works with no setup. For Live Feed, enable the toggle in the sidebar and paste a free [OpenWeatherMap](https://openweathermap.org/api) API key. The key is entered in the UI and never stored.

## Scope and limitations

- The thermal view is a **proxy** computed from a standard RGB image's brightness, not a real thermal or multispectral sensor reading.
- The Health Index weights and moisture-decay model are simple heuristics for demonstration, not agronomically calibrated.
- Live mode supplies only temperature and humidity; moisture and radiation still come from the sliders.
- Not tested against field data.

## Future work

Real multispectral indices (NDVI/NDRE), soil-sensor ingestion, calibrated crop models, forecast-driven projections, and automated tests.
