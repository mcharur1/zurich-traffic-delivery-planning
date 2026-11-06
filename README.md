# When Does Zurich's Traffic Peak? A Multivariate Analysis of 2024 Road Volume for Urban Delivery Planning
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) 
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat-square&logo=rstudioide&logoColor=white) 
![ggplot2](https://img.shields.io/badge/ggplot2-276DC3?style=flat-square) 
![sf](https://img.shields.io/badge/sf-276DC3?style=flat-square)

Course project for the *R Bootcamp* (MSc Applied Data Science & AI). We analyse hourly road traffic counts in Zurich for 2024 to support delivery scheduling, combining traffic, road infrastructure, weather and calendar data.

**[View the report](https://mcharur1.github.io/zurich-traffic-delivery-planning/report/zurich-traffic-report.html)**

## Questions

1. When do intraday and weekly traffic peaks occur?
2. How does weather, in particular freezing conditions, relate to traffic volume?
3. How does traffic volume vary across road types?
4. Which temporal, calendar, weather and infrastructure factors explain traffic volume (multiple regression)?

## Data sources

| Source | Content | Access |
|---|---|---|
| City of Zurich open data [1] | Hourly motorised traffic counts, 2024 | Downloaded by URL when the report is knitted |
| OpenStreetMap [2] | Road names, lane counts, speed limits | Queried with `osmdata` when knitted |
| MeteoSwiss [3] | Hourly weather (temperature, precipitation) | Downloaded by URL when knitted |
| `data/meteoswiss_parameters.csv` | MeteoSwiss parameter metadata | Included |
| `data/holidays_school_breaks.csv` | Public holidays and school breaks | Included |

## Repository structure

```
├── data/
│   ├── holidays_school_breaks.csv
│   └── meteoswiss_parameters.csv
└── report/
    ├── zurich-traffic-report.Rmd     R Markdown source
    └── zurich-traffic-report.html    Knitted report
```

## How to run

1. Open `report/zurich-traffic-report.Rmd` in RStudio.
2. Install the packages used in the first chunk (among others `osmdata`, `sf`, `dplyr`, `data.table`, `ggplot2`, `leaflet`, `maptiles`, `tidyterra`, `kableExtra`).
3. Click **Knit**. An internet connection is needed, since traffic, weather and OpenStreetMap data are downloaded.

## Limitations

Traffic volume is a proxy for exposure, not travel time. OpenStreetMap lane and speed attributes are incomplete, weather comes from a single station, and the regression estimates associations, not causal effects. See Section V of the report.

## References

[1] Stadt Zürich, "Verkehrszählung motorisierter Individualverkehr 2024," data.stadt-zuerich.ch.
[2] OpenStreetMap contributors, openstreetmap.org (ODbL).
[3] MeteoSwiss, Open Government Data, data.geo.admin.ch.
