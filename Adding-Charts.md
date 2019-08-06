# Introduction

# Technical Framework

## Application component overview 

## Types of Charts Supported

## Chart Settings Framework

## Metadata summary

# Example 1 - Adding an htmlwidget

# Example 2 - Adding a chart via R function
Static charts (ggplot) and plotly supported

# Example 3 - Adding a shiny module

# Appendix 1 - Step-by-Step Process

To add a new chart: 

1. Make a new branch
2. Create a widget in the `inst/folder`
   - Document requirements for the widget
3. Update metadata
   - Add a row for the new chart to `data-raw/chartsMetadata.csv`
   - Add rows for new settings to `data-raw/settingsMetadata.csv` 
   - Add defaults for new settings in `data-raw/generateSettingsMetadataDefaults.R` and re-run the file
   - Add rows for new settings in `data-raw/settingsMetadataCharts.csv` and add a column for the new chart. 
   - If needed, add rows for new the data standard mappings in `data_raw/standardsMetaData.csv`
   - Run `data-raw/csv_to_rda.R` to save the files to `data/`
4. Rebuild the repo, test out the new chart and make a PR