# Crime in Chicago 2021–2025 – Programming for Data Science final project

We analyse five years (2021–2025) of crimes reported to the Chicago Police Department
(about 1.2 million records) with the Knowledge Discovery in Databases (KDD) process:
we clean the data, build indicators, mine frequent patterns, forecast crime over time,
detect spatial hotspots, and gather the results in an interactive Dash dashboard.

**Repository:** https://github.com/Sharankohli/chicago-crimes-project

## Team
- Sharan Raj JANAKIRAMAN
- SONG Haoyu
- ZHU Xinyu
- Eliott PALETHORPE
- Dan Katel FOTSING TANKOU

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
```bash
pip install -r requirements.txt
jupyter notebook JANAKIRAMAN_notebook.ipynb
```
Run all cells. The clean data is already in the repository (`data/crimes_clean.parquet`,
1,186,831 crimes). Re-building it from scratch downloads the raw data from the City of Chicago API
(about 6 minutes) and saves it in `data/`; later runs read the saved file.

To use the clean data in your own notebook:
```python
import pandas as pd
crimes = pd.read_parquet("data/crimes_clean.parquet")
```
The dashboard opens at http://127.0.0.1:8050.

## What the notebook does
| Section | Content |
|---|---|
| 1–2 | Load, explore and clean the data (shape, types, missing values, ranges, cleaning decisions) |
| 3 | Q1 – Grouping indicators (crimes and arrest rates by type, district and time) |
| 4 | Q2 – Frequent pattern mining with Apriori (conditions linked to arrests) |
| 5 | Q3 – Monthly crime forecast with Prophet |
| 6 | Bonus – Weather vs. crime (NOAA) |
| 7 | Q4 – Spatial clustering of hotspots with OPTICS and K-means |
| 8–9 | Dashboard and `main` block |

## Main findings
_To be completed when all analyses are finished._

## Repository structure
```
├── README.md
├── requirements.txt
├── JANAKIRAMAN_notebook.ipynb      final notebook
├── drafts/                          one draft notebook per member
├── data/                            crimes_clean.parquet (clean data) + crimes_sample.csv
├── outputs/                         dashboard export and figures
└── slides/                          presentation slides
```
