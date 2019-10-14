# Overview
Our vision for safetyGraphics is that it can serve as a flexible and extensible platform for analyzing clinical trial safety. This vignette explains the charting framework used to facilitate  and provides examples showing how users easily can add reusable custom-built charts to the safetyGraphics shiny app. 

# Charting Framework - Introduction
As of the v1.1 release, safetyGraphics supports 4 types of charts: 

1. Static  charts 
2. Plotly charts
3. Shiny Modules  
4. HTML widgets 

Behind the scenes, all 4 chart types have two major technical components: Code and Metadata. The easiest way to create a new chart is to create a simple R script that defines its code and metadata. The next section describes the step-by-step process in detail.

**Note** - Appendix 1 of this vignette provides a lot more technical detail about how the code and metadata fit together for charts; the appendix is mainly a reference for the app's developers, but may also be of interest for users creating complex custom charts. 

# Example 1 - Creating a custom static chart






# Appendix 1 - Technical Framework Details

This appendix describes the underlying framework for the safetyGraphics shiny application in detail. Specifically, 
we describe 3 technical components of the app: 
- The shiny modules used to structure the app
- The metadata framework used to populate those modules
- The settings framework used to draw the charts for a specific study.

## Shiny Modules 

The application leverages shiny modules (TODO add link) to to improve the flexibility and extensibility of the shiny app. The app contains 4 key modules: Data loading, Settings configuration, Chart viewing and exploration, and Report generation. The charts module dynamically creates submodules for each chart, which are accessible in its drop-down menu. For additional details about these modules and descriptions of common use cases, please see the introductory [Shiny User Guide Vignette](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide).

## Chart Settings Framework

As described in the [introductory vignette](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide),  In the Shiny app, all possible settings across all charts are displayed. Some settings are only relevant for a subset of the charts; this information is available on hover over the number that is next to the setting name. There are 3 types of chart settings: 

1. **Data mapping settings**: These settings inform the charts about which pieces of data are needed to create the chart. Based on the uploaded data file, the user selects columns/categories in the data that correspond to each of the data mapping settings (e.g. ID Column setting = "USUBJID").

2. **Measure settings**: These settings inform the charts about which pieces of the data are needed for...

3. **Appearance settings**: These settings are unrelated to the data. They provide instructions for the general appearance of the charts. 

You can view the structure of the safetyGraphics settings object with the following commands:
```
safetyGraphics::generateSettings()  # no standard
safetyGraphics::generateSettings(standard="ADaM") # ADaM standard
```

Behind the scenes, the settings object is created as a list.  The structure of the list is optimized for conversion to a json object, which is necessary for the htmlwidgets. The conversion happens with the following code: 

```
settings_list <- list(...)
jsonlite::toJSON(
      settings_list,
      auto_unbox = TRUE,
      null = "null"
    )
```

A useful reference is the hep-explorer JavaScript library's settings configuration [page](https://github.com/SafetyGraphics/hep-explorer/wiki/Configuration).



## Metadata framework
There are 5 metadata files that store key information about charts and settings.  The contents of the Shiny application are generated automatically by sourcing from these files.



## Metadata summary
As described above, there are 5 files (under `data/data-raw`) that provide key information to the Shiny app. When you are adding a custom chart or a new data standard, you'll need to update some or all files according to the instructions in Appendix 1. These files allow allow for the app to automatically be updated with new charts, settings, and standards. 2 files are chart-specific, meaning they contain details about charts/chart settings on a chart level.  The remaining 3 files are settings-specific; these files contain details about all possible chart settings. Additional information about the files are below:

### 1. Chart-specific metadata
- **Charts metadata (chartsMetadata.csv)**: This file informs the Shiny app about all of the chart modules that should be made available to the user. The structure of this file is 1 row per chart. Columns contain chart-specific details such as chart name, type, and size. 

- **Settings Metadata for Charts (settingsMetadataCharts.csv)**: This file helps the Shiny app understand which settings are needed for the different charts. This information is incorporated in the Settings configuration and Reporting modules. The structure of this file is 1 row per unique setting and 1 column per chart.  `TRUE`/`FALSE` values are used to indicate whether the setting is relevant to a given chart.
    
### 2. Settings-specific metadata
- **Settings Metadata (settingsMetadata.csv)**:  This file informs the Shiny app about all of the possible settings across all of the charts.  Specifically, the file helps to populate the Settings tab of the app, and it also ensures that settings are successfully handed off to the charts. The structure is 1 row per setting and the columns contain information such as a description of the setting, type of setting (e.g. data mapping), and whether the setting is optional or required.  

- **Settings Defaults (generateSettingsMetadataDefaults.R)**: Ths file contains information about the default values for the settings (specifically for non-data mapping settings).  A `.R` file is used in place of a `.csv` to preserve the R value type (numeric, string, list, etc) of the defaults. While all settings are represented (structure of 1 row per setting), all data mapping defaults should be set to `NULL` and handled in the Standards metadata file.

- **Standards metadata (standardsMetadata.csv)**: This file contains information about the default values for the settings for each data standard (specifically for data mapping settings). The file helps the Shiny app automatically detect data standards in uploaded files, and automate settings configuration if the data is in a standard format. The structure of the file is 1 row per setting and 1 column per data standard. While all settings are represented, all rows corresponding to non-data mapping settings should be left blank.


# Example 1 - Creating a custom static chart

safetyGraphics v1.1 supports custom charts created using static R graphing libraries (e.g. ggplot2) and the plotly R package. Requirements for code:

1. Chart code is contained in a single file.
2. Libraries needed to run the code are loaded at the top of the file.
3. Chart code is wrapped up into a function with 2 arguments: `data` and `settings`.
4. File name matches the function name.
5. Function returns a static figure.

# Example 2 - Creating a custom Shiny module

safetyGraphics v1.1 supports custom shiny chart modules. Requirements for code:

1. Module code is contained in a single file.
2. Libraries needed to run the code are loaded at the top of the file.
3. Arguments to the module server function include: the usual `input`/`output`/`session` plus `data` and `settings`.
4. File name matches the module server function name. The module UI function name is a match with "UI" appended to the end.

# Example 3 - Creating a custom htmlwidget
Not supported in v1.1...coming soon!

# Appendix 1 - Step-by-Step Process

To add a new chart: 

1. Make a new branch of the safetyGraphics master [repository](https://github.com/SafetyGraphics/safetyGraphics).

2. Create a new charting function that meets the requirements defined in Example 1 and Example 2.

3. Drop the file containing the charting function in the `inst/custom` directory, under the subfolder that matches the chart type (static, plotly, or Shiny module).

4. Update metadata
   - Update metadata files:
      - For all custom charts:
         - Add a row for the new chart to `data-raw/chartsMetadata.csv`
         - Add a column for the new chart to `data-raw/settingsMetadataCharts.csv`.
      - For charts that contain new settings: 
         - Add rows for new settings to `data-raw/settingsMetadata.csv` 
         - Add defaults for new settings in `data-raw/generateSettingsMetadataDefaults.R` and re-run the file.
         - Add rows for new settings in `data-raw/settingsMetadataCharts.csv`.
         - Add rows for new settings in the data standard mappings in `data_raw/standardsMetaData.csv`
   - Run `data-raw/csv_to_rda.R` to save the files to `data/`.
   - Add chart to documentation file for settingsMetadata: `R/settingsMetadata.R`. Append `chart_` to the name of your chart function/file and add it as an item in the list.

5. Update package dependencies.
If you've added a plotly chart:
   - Add plotly to DESCRIPTION file Imports
   - Add `library(plotly)` to top of `global.R` file under `inst/safetyGraphics_app`
 
6. Update package documentation with `devtools::document()`.  

7. Rebuild the R package, test out the Shiny app, and make a PR to the safetyGraphics repo.