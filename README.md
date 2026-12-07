# Crime in Chicago 2021–2025 – Programming for Data Science final project

We analyse five years (2021–2025) of crimes reported to the Chicago Police Department
(about 1.2 million records) with the Knowledge Discovery in Databases (KDD) process:
we clean the data, build indicators, mine frequent patterns, forecast crime over time,
detect spatial hotspots, and gather the results in an interactive Dash dashboard.

**Repository:** https://github.com/Sharankohli/chicago-crimes-project

## Team (A4 – DIA 1)
- Sharan Raj JANAKIRAMAN
- SONG Haoyu
- ZHU Xinyu
- Eliott PALETHORPE
- Dan Katel FOTSING TANKOU
- Ismael CHARNI

## Datasets
| Dataset | Source | Use |
|---|---|---|
| Crimes – 2001 to Present (years 2021–2025) | City of Chicago Open Data – https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2 | Main dataset |
| Daily weather, Chicago O'Hare (station USW00094846) | NOAA GHCN-Daily – https://www.ncei.noaa.gov/data/global-historical-climatology-network-daily/access/USW00094846.csv | External dataset (weather vs. crime) |

The dataset is **multidimensional**:
- **Temporal** – date and time of each crime
- **Spatial** – latitude/longitude, police district, ward, community area
- **Analytical** – crime type, location type, arrest, domestic

## How to run

**1. Get the project**
```bash
git clone https://github.com/Sharankohli/chicago-crimes-project.git
cd chicago-crimes-project
```
If you already have an older copy, update it with:
```bash
git fetch origin
git reset --hard origin/main      # replaces the local copy with the final version (save your own changes first)
```

**2. Install the libraries and open the notebook**
```bash
pip install -r requirements.txt
jupyter notebook JANAKIRAMAN_notebook.ipynb
```

**3. Run everything:** in Jupyter, click **Kernel → Restart & Run All** (about 3 minutes with the saved
data; Apriori, Prophet and OPTICS are the slow parts). Tested with Python 3.12, pandas 2.3, plotly 6.2, Dash 4.5,
Prophet 1.5, mlxtend 0.25, prefixspan 0.5 and scikit-learn 1.9.

All the data the notebook needs is already in the repository:
- `data/crimes_raw.parquet` – raw snapshot of the City of Chicago data, downloaded on 29 November 2026 (1,212,446 rows)
- `data/crimes_clean.parquet` – the clean data (1,186,831 crimes) and `data/crimes_sample.csv` (20,000-row sample)
- `data/weather_2021_2025.csv` – NOAA daily weather at O'Hare
- `data/police_districts.geojson` – police district boundaries, used as the background of the hotspot maps

The City of Chicago updates its data every day, so we keep this fixed snapshot to make the results reproducible;
if `data/crimes_raw.parquet` is deleted, the notebook downloads the current version from the API (about 6 minutes).

The last code cell (`main`) runs the whole pipeline, saves the static dashboard to `outputs/JANAKIRAMAN_dashboard.html`
and starts the Dash dashboard at **http://127.0.0.1:8050**.

To use the clean data in your own notebook:
```python
import pandas as pd
crimes = pd.read_parquet("data/crimes_clean.parquet")
```

## What the notebook does
| Section | Content |
|---|---|
| 1–2 | Load, explore and clean the data (shape, types, missing values, ranges, cleaning decisions) |
| 3 | Q1 – Grouping indicators (crimes and arrest rates by type, district and time) |
| 4 | Q2 – Frequent pattern mining with Apriori (conditions linked to arrests and domestic cases) |
| 5 | Q3 – Monthly crime forecast with Prophet |
| 6 | Bonus – Weather vs. crime (NOAA) |
| 6b | Bonus 2 – Sequential patterns with PrefixSpan (which crimes follow each other in a police beat during a week) |
| 7 | Q4 – Spatial clustering of hotspots with OPTICS and K-means |
| 8–9 | Dashboard (one tab per section + an interactive "Explore by year" tab) and `main` block |
| 10 | Conclusion |

## Main findings
- **Data:** 1,212,446 crimes downloaded, **1,186,831 kept** after cleaning (2.1% removed, mostly crimes without GPS position).
  Crime rose from 201,984 (2021) to a peak of 259,865 (2023), then fell to 234,324 (2025).
- **Q1 – Grouping:** **theft** is the most common crime (22%). Only **13.3%** of crimes lead to an arrest: 97% for narcotics,
  5.8% for theft. **District 8** records the most crimes; crime is highest between 15:00 and 19:00 and on weekend nights
  (the 00:00 and 12:00 peaks are partly default times for crimes whose real time is unknown).
- **Q2 – Apriori:** **weapons violation → arrest** (62% confidence, lift 4.7) and **battery at a residence → domestic**
  (84% confidence, lift 4.3) are the strongest rules (2% support, lift ≥ 1.2, 200,000-crime sample).
- **Q3 – Prophet:** every year peaks in **July–August** and is lowest in February. Tested on 2025, the model is off by
  **2.1%** (7.2% with the default trend); it forecasts about **214,500 crimes in 2026 (−8.5%)**.
- **Bonus – Weather:** warmer days have more crime (**r = 0.55**, about 40% more crimes on hot days than on freezing days),
  mostly assault and battery; rain lowers crime only slightly (−3%).
- **Bonus 2 – PrefixSpan:** in 14,222 sequences (one per police beat and week of 2025), **theft → battery** is the most
  frequent (73.7%). Compared with a random order, **fraud → theft → battery** is 26% more frequent: fraud is reported early
  in the week, battery peaks at the weekend.
- **Q4 – OPTICS / K-means:** **14 hotspots hold 42% of the 2025 narcotics crimes**, 10 of them on the **West Side**
  (district 11 alone: 15.8%). K-means (k = 5) only splits the city into large zones.

**Recommendation:** more patrols and prevention in summer and on hot days, social and drug-addiction programmes focused on
the West Side hotspots, and staff planning with the 2026 forecast. Arrest-based indicators (narcotics, weapons) partly
reflect where the police already work.

## Deliverables
| File | Content |
|---|---|
| `JANAKIRAMAN_notebook.ipynb` | Final notebook (all sections, executed) |
| `outputs/JANAKIRAMAN_dashboard.html` | Static export of the dashboard (proof that it works; opens offline) |
| `slides/JANAKIRAMAN_slides.pdf` | Presentation slides (`.pptx` version next to it) |

## Repository structure
```
├── README.md
├── requirements.txt
├── JANAKIRAMAN_notebook.ipynb      final notebook
├── drafts/                          one draft notebook per member (work before the merge)
├── data/                            raw snapshot, clean data, sample, weather, district boundaries
├── outputs/                         dashboard export (HTML) and draft figures
└── slides/                          presentation slides (PDF + PPTX)
```
