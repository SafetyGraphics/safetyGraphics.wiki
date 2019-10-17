# Overview
safetyGraphics is designed to serve as a flexible and extensible platform for analyzing clinical trial safety. This vignette shows how users easily can add reusable custom-built charts to the safetyGraphics shiny app, and provides technical details about the app's structure in appendices. 

As of the v1.1 release, safetyGraphics supports 4 types of charts - Static charts, Plotly charts, Shiny Modules and HTML widgets. Behind the scenes, all 4 chart types have two major technical components: **code** and **metadata**. As such, making a custom chart requires the user to create an R script that defines the chart's code and metadata. This R script will be referenced by the Shiny app. The examples in the next sections describe the step-by-step process for creating a chart in detail.

The appendices of this vignette provide extensive technical detail about how the code and metadata fit together in the app. The appendices are mainly written as a technical reference for the app's developers, but may also be of interest for users creating complex custom charts. 

# Creating a Custom Chart - Step-by-Step

There are 4 primary steps required to create a custom chart for use in `safetyGraphics`:

1. Create custom chart code. 
2. Add new settings to the app (if needed). 
3. Add the chart to the app. 
4. Initialize the app.

Let's look at these steps in more detail. 

## Step 1 - Create custom chart code

All custom charts should be written as a function with 2 parameters: `data` and `settings`. These parameters are generated dynamically within the Shiny app; `data` represents the user selection in the Data module, and `settings` represents the selections in the Settings Module.

The `data` parameter is saved as a `data.frame`, and a preview of the current data is conveniently available in the data tab.  The `settings` parameter is saved as a list and is slightly more complex. Each setting shown on the settings page has a unique ID (or `text_key`) that gives its position in the settings `list`. For example, the "ID column" setting has the ID "id_col" and can be accessed via `settings[["id_col"]]`. A double dash "--" indicates a level of nesting in the list, so a setting ID of "baseline--values" would be accessed as `settings[["baseline"]][["values"]]`. Users can hover over the label for any setting on the settings tab to see its unique id. More technical documentation about the `settings` list is provided in Appendix 1.

With those two parameters in hand, it's possible to make a wide range of custom charts! As a trivial example, let's make a "chart" that counts the number of unique participants in the data current data set. 

```
countIDs<- function(data, settings){
   id_count <- unique(data[[setting$id_col]])
   print(paste0("There are ",id_count," unique ", settings$participant_label, " in the current data.")) 
}
```

Note that the function above references the id column dynamically using the `data[[setting$id_col]]` data mapping setting instead of directly specifying a column name like `data$USUBJID`. This is an important distinction that allows the chart to work with any data standard. The pattern is used repeatedly across all safetyGraphics charts. 
 
Note that the process for defining htmlwidget and shiny module charts is slightly different than the sample code above; See examples 2 and 3 below provide basic examples of those chart types. 

## Step 2 - Add custom settings to the App

Next, we'll add any new settings to the app using the `addSetting()` function. If all of the settings used by your chart are already defined, you can skip this step. For our example above, we would add the `participant_label` setting as follows: 

```
addSetting(
  text_key="participant_label", 
  label="Participant Label", 
  description="Type of participant in the study", 
  setting_type="character", 
  setting_cat="appearance", 
  default="participant", 
  settingsLocation=getwd()
)
```

Repeat as needed for multiple settings. For full details about each parameter see `?addSetting`

## Step 3 - Add the chart to the App

Next, we need to add the chart itself to the app using `addChart()`. We'd add the example above as follows:

```
addChart(
  chart="count_ids", #all lower case
  main="countIDs",  #the name of your function created in step 1
  label="Count IDs - Demo",
  settingsLocation = getwd(),
  requiredSettings=c("id_col","participant_label"),
  type="static"
)
```

For full details about each parameter see `?addChart`

## Step 4 - Initialize the app

Finally, we need to initialize the app using the updates we've made in the steps above. The easiest way to wrap up the code from steps 1, 2 and 3 in a custom R script, and then reference that script in a call to `safetyGraphicsApp()`. For example, if you save your code in `/idChart/mySettings.R` then you would call `safetyGraphicsApp(settingsLocation="/idChart", customSettings="mySettings.R")` to initialize the app. 

As expected, you see our new "Participant Label" setting under the settings tab. Let's change that option from the default value: 

[[TODO insert screenshot]]

And here is our sweet new custom chart: 

[[TODO insert screenshot]]

Three additional examples of this process are provided below. The appendices describe the technical framework in more detail and explains how to update the underlying metadata files to add a new default chart type to the application. 
 
# Example 1 - Custom Static Graphic

Now let's create a custom chart that shows the distribution of lab values with a simple boxplot like so: 

![](https://user-images.githubusercontent.com/14199771/67016263-eacc6c80-f0c5-11e9-9f03-9cc1f12a5a1d.png)

This example expands on our simple ID counter in the following ways: 
- The location of the chart script is saved as `custom_location` at the top of the script and re-used throughout. 
- The custom script is saved as "/customBoxplot/customSettings.R".  Which simplifies calling the app to: `safetyGraphicsApp(settingsLocation="/customBoxplot")` since "customSettings.R" is the default value for the `customSettings` parameter.
- The `labdist()` charting function creates an simple intermediate data frame called  `mapped_data` which is then used to render the boxplot. This avoids the need for non-standard evaluation (NSE). For more complex charts, it might be better to write your chart using the helpful NSE framework in the `rlang` package. 

Here is the full custom script: 

```
custom_location<-"customBoxplot/"

#####################################################################
# Step 1 - Write custom chart code
#####################################################################
labdist<-function(data,settings){
  mapped_data <- data %>%
    select(Value = settings[["value_col"]], Measure = settings[["measure_col"]])%>%
    filter(!is.na(Value))
  
  ggplot(data = mapped_data, aes(x = Measure, y = Value)) + 
    geom_boxplot(fill = settings[["boxcolor"]]) +
    scale_y_log10() +
    theme_bw() + 
    theme(axis.text.x = element_text(angle = 25, hjust = 1),
          axis.text = element_text(size = 12),
          axis.title = element_text(size = 12))
}

#####################################################################
# Step 2 - Initialize Custom Settings
#####################################################################
addSetting(
  text_key="boxcolor", 
  label="Box Plot Color", 
  description="The color of the boxes", 
  setting_type="character", 
  setting_cat="appearance", 
  default="gray", 
  settingsLocation=custom_location
)

#####################################################################
# Step 3 - Initialize the custom chart
#####################################################################
addChart(
  chart="labdist",
  main="labdist", 
  label="Lab Distribution - static",
  settingsLocation = custom_location,
  requiredSettings=c("boxcolor","value_col","measure_col"),
  type="static"
)
```


# Example 2 - Custom Shiny Module 

We can expand on our static boxplot from Example 1 by adding some interactivity.  Placing our boxplot in a Shiny module will allow the user to make chart-specific aesthetic adjustments on the fly.  In this example, we've added the ability to add/remove individual data points, show/hide outliers, and show/hide outliers:

![](https://user-images.githubusercontent.com/14199771/67016434-2ff09e80-f0c6-11e9-892b-94e57438ca9a.png)

This example expands on the static boxplot example in the following ways:
- Most of the underlying code for manipulating the dataset and creating the ggplot2 figure is identical to the static boxplot example. However, we've added some conditional statements to modify the boxplot based on the user selections.
- Instead of a single chart function, we now have two: the module UI function, and the module server function. The UI function has the same name as the server function, with `_UI` appended. These functions should be specified (our sourced from an external file) within customSettings.R.
- `data` and `settings` are passed to the module server function.

Here is the full custom script: 

```
custom_location<-"customBoxplot/"

#####################################################################
# Step 1 - Write custom chart module code
#####################################################################
labdist_module_UI <- function(id) {
  ns <- NS(id) 
  tagList(
    checkboxInput(ns("show_points"), "Show points?", value=FALSE),
    checkboxInput(ns("show_outliers"), "Show outliers?", value=TRUE),
    selectInput(ns("scale"), "Scale Transform", choices=c("Log-10","None")),
    plotOutput(ns("labdist"), width = "1000px")
  )
}

labdist_module <- function(input, output, session, data, settings) {
  
  ns <- session$ns
  
  mapped_data <- reactive({
    data() %>%
      select(Value = settings()[["value_col"]],
             Measure = settings()[["measure_col"]])%>%
      filter(!is.na(Value)) 
  })
  
  output$labdist <- renderPlot({
    
    req(mapped_data())
    
    # set up the plot
    p <- ggplot(data = mapped_data(), aes(x = Measure, y = Value)) +
      theme_bw() +
      theme(axis.text.x = element_text(angle = 25, hjust = 1),
            axis.text=element_text(size=12),
            axis.title = element_text(size = 12))
    
    # add/remove outliers
    if (input$show_outliers){
      p <- p + geom_boxplot(fill = settings()[["boxcolor"]]) 
    } else {
      p <- p + geom_boxplot(fill = settings()[["boxcolor"]], outlier.shape = NA) 
    }
    
    # log-transform scale
    if (input$scale=="Log-10"){
      p <- p + scale_y_log10()
    }
    
    # show individual data points
    if (input$show_points){
      p <- p + geom_jitter(width = 0.2)
    }  
 
    p
  })
}

#####################################################################
# Step 2 - Initialize Custom Settings
#####################################################################
addSetting(
  text_key="boxcolor", 
  label="Box Plot Color", 
  description="The color of the boxes", 
  setting_type="character", 
  setting_cat="appearance", 
  default="gray", 
  settingsLocation=custom_location
)

#####################################################################
# Step 3 - Initialize the custom chart
#####################################################################
addChart(
  chart="labdist_module",
  main="labdist_module", 
  label="Lab Distribution - shiny module",
  settingsLocation = custom_location,
  requiredSettings=c("boxcolor","value_col","measure_col"),
  type="module"
)
```


# Example 3 - Custom htmlwidget

# Appendix 1 - Technical Framework Details

This appendix describes the underlying framework for creating charts for the safetyGraphics shiny application in detail. Specifically, we describe 3 technical components of the app: 
- The shiny modules used to structure the app
- The metadata framework used to populate those modules
- The settings framework used to draw the charts for a specific study.

## Shiny Modules 

The application leverages shiny modules [[TODO add link]] to to improve the flexibility and extensibility of the shiny app. The app contains 4 key modules: Data loading, Settings configuration, Chart viewing and exploration, and Report generation. The charts module dynamically creates submodules for each chart, which are accessible in its drop-down menu. For additional details about these modules and descriptions of common use cases, please see the introductory [Shiny User Guide Vignette](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide).

## Chart Settings Framework

As described in the [introductory vignette](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide#update-settings), the settings Shiny Module allows users to make a [wide](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide#case-study-1---mapping-non-standard-data) [range](https://github.com/SafetyGraphics/safetyGraphics/wiki/Vignette:-Shiny-User-Guide#case-study-2---adding-customizations) of customizations to the charts for any given study.  

Behind the scenes, the settings are stored as a `list`, which is updated in real time as the user makes changes in the application. As shown in the [examples above]() [[TODO: Add link]] the current settings `list` is passed directly to the chart "renderer" function for most chart types ("static", "plotly" and "module").  However, for htmlwidgets the settings `list` is converted to a json object with the following code: 

```
settings_list <- list(...)
jsonlite::toJSON(
      settings_list,
      auto_unbox = TRUE,
      null = "null"
    )
```

Many charts have detailed standalone documentation referenced in the `repo_url` and `settings_url` fields found in the `chartsMetadata` file; for example, the `hep-explorer`'s JavaScript configuration page is [here](https://github.com/SafetyGraphics/hep-explorer/wiki/Configuration).

It's also worth noting that `safetyGraphics` includes several functions specifically designed for use with settings `list` objects . For example, you can generate a default settings `list` for a data standard using the `generateSettings()` function: 

```
safetyGraphics::generateSettings()  # no standard
safetyGraphics::generateSettings(standard="ADaM") # ADaM standard
```

Other functions for working with settings (all used liberally by the shiny app) include: `getRequiredSettings()`, `generateShell()`, `getSettingKeys()`, `getSettingValue()`,  `getSettingsMetadata()`, `setSettingsValue()`, `trimSettings()` and `validateSettings()`. 

As an added bonus, the `generateSettings()` code above provides an easy way to view the structure of the default settings object used in the app. Users can see additional details about pre-loaded settings by viewing the `safetyGraphics::settingsMetadata` data file that contains the default settings for the shiny app. `?settingsMetadata` provides detailed data specifications for the metadata file, which also match the options available in the `addSetting()` function used in the examples above. 

## Metadata framework

In general, there are 3 primary types of metadata used in the shiny app: chart metadata, setting metadata and data standard metadata. The metadata files that provide key information to the Shiny app. These files allow allow for the app to automatically be updated with new charts, settings, and standards. 

The underlying technical framework for the metadata is slightly more complex. In general, we follow the recommendations from the [Data chapter](http://r-pkgs.had.co.nz/data.html) in Hadley Wickham's R Packages book. Using that workflow, we combine 5 "raw" metadata files (saved in `data-raw\`) in to 3 data files that are available as part of the package (saved in `data\` with documentation in `R\`). An R script to convert the 5 "raw" files to the 3 files in the package is saved as `data-raw\csv-to-rda.raw`, which is re-run whenever the metadata framework is updated. 

The `addChart()` and  `addSetting()` functions (and their evil twins `removeCharts()` and `removeSettings()`) allow users to customize these metadata files without actually rebuilding the entire package. These functions simply edit, add or remove rows from the `settingsMetadata` and `chartsMetadata` files saved in `data\` and then save local copies of the files that are used in place of the default versions. This customization is likely enough for most users, but developers looking to make permanent changes to the apps default must go a level deeper and edit the files saved in `data-raw/`. More detail about those raw files is provided below, and step-by-step instructions for creating a new default chart are provided in Appendix 2. 

- **Charts metadata (chartsMetadata.csv)**: This file informs the Shiny app about all of the chart modules that should be made available to the user. The structure of this file is 1 row per chart. Columns contain chart-specific details such as chart name, type, and size. 

- **Settings Metadata for Charts (settingsMetadataCharts.csv)**: This file helps the Shiny app understand which settings are needed for the different charts. This information is incorporated in the Settings configuration and Reporting modules. The structure of this file is 1 row per unique setting and 1 column per chart.  `TRUE`/`FALSE` values are used to indicate whether the setting is relevant to a given chart.
    
- **Settings Metadata (settingsMetadata.csv)**:  This file informs the Shiny app about all of the possible settings across all of the charts.  Specifically, the file helps to populate the Settings tab of the app, and it also ensures that settings are successfully handed off to the charts. The structure is 1 row per setting and the columns contain information such as a description of the setting, type of setting (e.g. data mapping), and whether the setting is optional or required.  

- **Settings Defaults (generateSettingsMetadataDefaults.R)**: Ths file contains information about the default values for the settings (specifically for non-data mapping settings).  A `.R` file is used in place of a `.csv` to preserve the R value type (numeric, string, list, etc) of the defaults. While all settings are represented (structure of 1 row per setting), all data mapping defaults should be set to `NULL` and handled in the Standards metadata file.

- **Standards metadata (standardsMetadata.csv)**: This file contains information about the default values for the settings for each data standard (specifically for data mapping settings). The file helps the Shiny app automatically detect data standards in uploaded files, and automate settings configuration if the data is in a standard format. The structure of the file is 1 row per setting and 1 column per data standard. While all settings are represented, all rows corresponding to non-data mapping settings should be left blank.


# Appendix 2 - Step-by-Step Process for adding a default chart

1. Make a new branch of the safetyGraphics master [repository](https://github.com/SafetyGraphics/safetyGraphics).

2. Create a new charting function using the guidelines in the examples above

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