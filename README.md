# colorado-river-water-quality
Final project: water quality trends and discharge relationships along the Colorado River

# Water Quality Along the Colorado River

Final project for ESS 523A (Environmental Data Science), Fall 2026 — Rachel Holle

This R Markdown report uses public USGS data to explore water quality at eight monitoring sites along the Colorado River and its tributaries, from the headwaters in Colorado to Lees Ferry, Arizona (1980–2023). It asks:

1. Have ion concentrations (calcium, magnesium, sodium, potassium, sulfate, chloride, bicarbonate) changed over time during low-flow periods?
2. How do concentrations change with streamflow at each site?

## Methods
- Downloads and cleans water quality and discharge data with {dataRetrieval}, using a custom function and `map()`
- Maps the monitoring sites with {sf} and {tmap}
- Tests long-term trends with Mann-Kendall / Sen's slope, using `nest()` and `map()`
- Models concentration–discharge (C–Q) relationships with log–log linear models
- Interactive figures with {plotly}

## How to run it
1. Clone this repo and open `COriver-water-quality.Rproj` in RStudio.
2. Install the packages: `tidyverse`, `dataRetrieval`, `sf`, `tmap`, `plotly`, `trend`, `broom`, `tigris`.
3. Knit `COriver_final.Rmd`. The first knit downloads the data into a `data/` folder (this takes a few minutes); later knits read the saved files.

Data files are not stored in this repo. They are downloaded from public USGS sources when the report runs.

## Output
`COriver_final.html` is the knitted report.