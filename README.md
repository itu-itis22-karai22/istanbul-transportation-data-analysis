# Istanbul Transportation Data Analysis

Exploratory data analysis of Istanbul's public transportation system, based on six months of hourly ridership data (March–August 2024) published by the Istanbul Metropolitan Municipality (IMM/IBB). This project was carried out during a Data Analyst internship in IMM's Information Technologies Department, and focuses on identifying usage patterns, peak demand periods, revenue distribution, and geographic hotspots across the city's transit network.

## Overview

Istanbul's transit network handles tens of millions of passages every day across buses, metro, tram, ferry, and Marmaray lines. This project processes and analyzes six months of hourly transaction-level data to answer questions such as:

- Which lines carry the most passengers, and when are they busiest?
- Does ridership actually increase on the most-used lines during religious holidays (Eid), as expected?
- Which towns generate the most demand on the busiest line?
- How does ridership vary by fare/passenger type (students & teachers, seniors, transfers)?
- How much revenue does each fare type generate on the busiest line?
- How does overall demand trend over the six-month period?

## Data Source

- **Hourly Public Transport Data Set** — Istanbul Metropolitan Municipality Open Data Portal: https://data.ibb.gov.tr/dataset/hourly-public-transport-data-set
- **Istanbul administrative boundaries (for the geospatial map)** — GADM database of Global Administrative Areas: https://gadm.org

Raw data files are **not included** in this repository (see [Data Access](#data-access) below).

## Analysis Highlights

Using `pandas`, the six monthly CSV files were cleaned, standardized (inconsistent date formats, quoting, and category codes across months), and merged into a single dataset before analysis. Key steps include:

- **Most used lines** — ranking all lines by total passages (top line: **34 / Avcılar–Zincirlikuyu**, followed by Marmaray, M2, T1, M1)
- **Peak hours** — aggregating passages by hour of day to find the busiest travel times
- **Hourly × daily heatmap** — visualizing demand intensity across all hours and days in the dataset
- **Eid vs. non-Eid comparison** — checking whether the top 5 lines actually saw increased ridership during the Eid holiday period
- **Most crowded town per line** — identifying which town generates the highest demand for every line
- **Demographic breakdown** — most-used lines and peak hours for discounted fare groups (students/teachers, passengers over 60)
- **Transfer ("Aktarma") analysis** — lines with the highest number of transfers
- **Monthly demand trend** — total ridership over the 6-month window (log-scaled line plot)
- **Revenue estimation** — estimated revenue by fare/transaction type on the busiest line, using IMM's published ticket prices, visualized as a pie chart
- **Geospatial hotspot map** — plotting the top 5 towns by ridership on the busiest line over an Istanbul basemap (GeoPandas + an interactive Folium map, see `heatmap.html`)

During the internship, the same analytical process (grouping, filtering, and aggregating ridership data) was also implemented in **SQL** as part of learning relational database querying. This repository contains the Python/pandas implementation and its visualizations; the SQL work is documented in the [internship report](internship_report.pdf).

## Tech Stack

- **Python** — pandas, GeoPandas, Shapely, Seaborn, Matplotlib, Folium
- **Jupyter Notebook** for the analysis workflow
- **SQL** — used during the internship to reproduce the same analyses (see note above)

## Repository Structure

```
istanbul-transportation-data-analysis/
├── istanbul_transportation_analysis.ipynb   # Main analysis notebook
├── heatmap.html                             # Interactive Folium map of ridership hotspots
├── internship_report.pdf                    # Full internship report (methodology, incl. the SQL work)
├── requirements.txt                         # Python dependencies
├── .gitignore
├── LICENSE
└── README.md
```

## Data Access

The hourly transportation CSV files and the GADM Turkey shapefile are not committed to this repository, since they are large, publicly re-downloadable, and not intended for redistribution. To reproduce the analysis:

1. Download the monthly hourly transportation CSV files for the desired period from the [IMM Open Data Portal](https://data.ibb.gov.tr/dataset/hourly-public-transport-data-set).
2. Download the Turkey administrative boundaries shapefile from [GADM](https://gadm.org/download_country.html) (used only for the geospatial hotspot map).
3. Update the file paths at the top of the notebook to point to your local copies of these files.

## Getting Started

```bash
git clone <this-repo-url>
cd istanbul-transportation-data-analysis
pip install -r requirements.txt
jupyter notebook istanbul_transportation_analysis.ipynb
```

## Sample Findings

- The single most used line over the 6-month period was **Line 34 (Avcılar–Zincirlikuyu)**, followed by **Marmaray**, **M2**, **T1**, and **M1**.
- Ridership peaks around **18:00, 17:00, and 08:00**, consistent with evening and morning commute hours.
- Ridership on the busiest lines during Eid did **not uniformly increase** compared to non-Eid periods — some lines saw lower average passages, highlighting a potential gap between holiday demand and service planning.
- Estimated revenue on the busiest line was heavily concentrated in **full-fare (Tam Kontur)** and **discounted-subscription (İndirimli Abonman)** transactions.

## Author

İlayda Kara — Data Analyst Intern, Istanbul Metropolitan Municipality (2024)

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
