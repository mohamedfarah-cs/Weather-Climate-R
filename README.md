# Weather and Climate Data Analysis in R

**Exploratory data analysis and regression modeling of real weather and climate data**
Mohamed Farah Mohamed · Bard College, CMSC 121 (Data Science), Fall 2025

I combined three real-world datasets, hourly weather from NOAA (London Heathrow, 2025), monthly CO₂
from the Mauna Loa Observatory, and a weather-balloon atmospheric profile, to study how temperature
relates to humidity, height, season and CO₂. A linear regression shows that **dew point alone explains
about 83% of the variation in daily temperature**.

📄 **[Read the full report (PDF)](weather_climate_analysis.pdf)** · 💻 **[R / Quarto code](weather_climate_analysis.qmd)**

<p align="center">
  <img src="temp_vs_dew_by_season_2025.jpg" width="45%">
  <img src="seasonal_weather_variability_violin.jpg" width="45%">
</p>

## Research questions

1. How does air temperature change with height in the atmosphere?
2. How is daily surface temperature related to dew point, and does this change by season?
3. How do daily temperatures in 2025 compare with monthly CO₂ concentrations at Mauna Loa?
4. How does seasonal variability differ across temperature, dew point and wind speed?
5. Can temperature be predicted from dew point and wind speed?
6. What do summary statistics show about the distribution of daily temperature?

## Data

All data comes from the [`climate`](https://cran.r-project.org/package=climate) R package, which downloads it directly:

| Dataset | Source | One row is |
|---|---|---|
| Hourly weather, 2025 | NOAA, London Heathrow station | one hourly observation |
| Monthly CO₂ | NOAA Mauna Loa Observatory | one month |
| Atmospheric sounding | University of Wyoming radiosonde archive | one height level |

## Methods

- **Data wrangling (tidyverse):** aggregated hourly observations into daily averages with `group_by()` +
  `summarize()`; created a season variable with `case_when()`; joined daily weather with monthly CO₂ by
  year and month (`left_join()`); reshaped data with `pivot_longer()` for multi-variable comparisons
- **Visualization (ggplot2):** scatter plots with regression lines, box plots, violin plots, density and
  histogram plots, faceted charts and an atmospheric profile
- **Modeling:** linear regression (`lm()`) of daily temperature on dew point and wind speed, checked with
  residual plots

## Key findings

- **Humidity drives temperature:** each 1 °C increase in dew point is associated with about a 1.2 °C
  increase in daily temperature (p < 0.001), and dew point alone explains about **83%** of the variation
  (R² ≈ 0.83). Wind speed adds nothing significant (p = 0.26).
- **Temperature falls with height**, showing the typical atmospheric lapse rate in the lower troposphere.
- **Season matters most:** spring has the widest range of temperature and dew point, summer is warmer but
  more stable, and winter is colder with slightly more variable winds.
- **CO₂ vs. daily temperature:** monthly CO₂ is only weakly related to daily temperature. Short-term weather
  is driven by season and local conditions, while CO₂'s seasonal cycle is driven by plant activity.
- **CO₂ is right-skewed** over the record, reflecting its long-term rise.

<p align="center">
  <img src="atmospheric_temperature_profile.jpg" width="30%">
  <img src="temperature_by_season_london_heathrow.jpg" width="30%">
  <img src="temperature_vs_co2_by_season.jpg" width="30%">
</p>

## Skills shown

**R** · **tidyverse** (dplyr, tidyr) · data cleaning and aggregation · joins · reshaping (pivot) ·
**ggplot2** visualization · **linear regression** · residual diagnostics · working with APIs and time data
(lubridate) · **Quarto / LaTeX** reproducible reports

## How to reproduce

```r
install.packages(c("climate", "tidyverse", "lubridate"))
```
```bash
quarto render weather_climate_analysis.qmd --to pdf
```
Rendering needs an internet connection, because the data is downloaded from NOAA.

## Next steps

Extend the analysis to multiple years and multiple stations, and add precipitation, to study long-term
trends and differences between places.
