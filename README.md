# Spotify Dataset Analysis & Visualization with Power BI

An interactive business intelligence project exploring Spotify track data through Microsoft Power BI. The dashboard brings together high-level dataset metrics, track popularity, genre comparisons, audio characteristics, and influencer analysis in a multi-page report.

## Dashboard Preview

### 1. Overview — Spotify Dataset Analytics

![Spotify Power BI Dashboard Overview](SpotifyPowerBI_Overview.png)

The overview page summarizes the dataset and provides filters for genre, artist, explicit content, and popularity. It includes KPI cards, popular-track rankings, genre popularity comparisons, audio-feature summaries, and popularity distribution.

### 2. Audio Features & Popularity Analysis

![Spotify Power BI Additional Analysis](SpotifyPowerBI_Extra.png)

This page explores:
- The relationship between danceability and track popularity.
- The relationship between energy and valence.
- Explicit versus non-explicit track distribution.
- Popular tracks within different genres.
- Interactive genre and artist filtering.

### 3. Key Influencers

![Spotify Power BI Key Influencers](SpotifyPowerBI_KeyInfluenzers.png)

The Key Influencers visual explores which track attributes—particularly track genre—are associated with higher average popularity in the dataset. These are observational patterns and should not be interpreted as causal effects.

## Dashboard Highlights

The dashboard currently displays the following headline metrics:

| Metric | Dashboard value |
|---|---:|
| Artists | 31.428K |
| Tracks | 89.74K |
| Genres | 113 |
| Albums | 46.151K |
| Average track popularity | 33.20 |
| Average danceability | 0.56 |
| Average energy | 0.63 |
| Average valence | 0.47 |

*Values reflect the dashboard overview with its default filter selections. Results may change when report filters are applied.*

## Project Objectives

- Explore the structure and characteristics of a Spotify track dataset.
- Compare track popularity across music genres.
- Examine how audio features such as danceability, energy, and valence vary across tracks.
- Explore relationships between track characteristics and popularity.
- Present findings in an interactive, multi-page business intelligence report.

## Tools & Technologies

- **Microsoft Power BI Desktop** — report development and interactive data visualization.
- **Power BI visuals** — KPI cards, tables, bar charts, histograms, scatter plots, donut charts, slicers, and Key Influencers.
- **CSV** — source dataset.

## Repository Contents

| File | Description |
|---|---|
| `BDM_GroupProject_dashboard_UTF8.pbix` | Editable Power BI Desktop report |
| `PowerBI_dashboards.pdf` | Static PDF export of the dashboard |
| `Spotify_dataset_utf8.csv` | Dataset used by the report |
| `SpotifyPowerBI_Overview.png` | Overview page screenshot |
| `SpotifyPowerBI_Extra.png` | Audio features and popularity analysis screenshot |
| `SpotifyPowerBI_KeyInfluenzers.png` | Key Influencers page screenshot |

## How to View the Project

1. **Preview the report:** Open [PowerBI_dashboards.pdf](PowerBI_dashboards.pdf) to view the dashboard pages without installing Power BI.
2. **Explore interactively:** Download `BDM_GroupProject_dashboard_UTF8.pbix` and open it with [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
3. **Inspect the source data:** Download `Spotify_dataset_utf8.csv` from this repository.

> **Note:** The PBIX file is a Power BI Desktop report, not a browser-based interactive dashboard. To use slicers and interact with the report, open it in Power BI Desktop. The PDF and PNG files are static previews.

## Skills Demonstrated

- Exploratory data analysis
- Business intelligence and dashboard development
- Data visualization and visual storytelling
- KPI reporting and comparative analysis
- Interactive report design and filtering
- Exploratory analysis of music popularity and audio features

## Dataset & Attribution

The source CSV is included in this repository for project reproducibility. Please check the original dataset source, license, and redistribution terms before reusing or distributing the data.

## Project Context

This project was developed as a data analysis and visualization portfolio project using Microsoft Power BI. It demonstrates how a large track-level dataset can be explored and communicated through a structured, interactive dashboard.

---

For questions or professional connections, feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/sam13yee/).
