# Youth Employment in Europe – Interactive Analytics & Forecasting Platform

Analysis of youth employment rates across European regions (NUTS 0–2, 1999–2024) using official Eurostat data (~210,000 observations), following the CRISP-DM methodology. Built in R with Shiny and Flexdashboard.

**[▶ Try the live dashboard](https://01a27cb9-85ab-33aa-131c-6e582476f2ec.share.connect.posit.cloud)** (it may take a moment to load)

> The dashboard interface and the project report are written in Spanish.

## Screenshots

### Choropleth map (Leaflet + GISCO boundaries)
![Choropleth map of youth employment rates](images/choropleth_map.png)

### Principal Component Analysis
![PCA biplot of European countries](images/pca.png)

### ARIMA forecast with 95% confidence interval
![Five-year ARIMA forecast for EU27 and Spain](images/arima_forecast.png)

## Features

- Interactive choropleth maps by region, year, sex and age group
- Faceted time-series comparison across regions
- Correlation matrix and PCA of employment attributes
- Regression with log and Yeo-Johnson transformations
- Configurable ARIMA forecasting
- STL time-series decomposition (in the project report)

## Repository structure

| Folder | Content |
|---|---|
| `Dashboard/` | Flexdashboard app, helper functions and cached Eurostat data |
| `Memoria/` | Project report (R Markdown source and rendered HTML) |
| `images/` | Screenshots used in this README |

## Run locally

Requires R (tested with 4.5.1) and an internet connection for map boundaries and region names.

```r
install.packages(c("flexdashboard", "shiny", "rmarkdown", "tidyverse", "plotly",
                   "highcharter", "fpp3", "urca", "leaflet", "geojsonio",
                   "openxlsx", "RColorBrewer", "eurostat"))

rmarkdown::run("Dashboard/DashboardEmpleoJuvenilVanessaTejeraSantos.Rmd")
```

The report source (`.Rmd`) reads some course datasets that are not included in this repository, so it cannot be re-knitted as is. See the rendered HTML or the [live demo](https://01a27cb9-85ab-33aa-131c-6e582476f2ec.share.connect.posit.cloud).

## Data sources

- Eurostat, dataset [`yth_empl_030`](https://ec.europa.eu/eurostat/databrowser/view/yth_empl_030/default/table) (youth employment rate)
- Eurostat GISCO, NUTS 2024 boundaries (© EuroGeographics for the administrative boundaries)

## Author

Vanessa Tejera Santos – Data Science & Engineering, ULPGC
