# Overview

The safetyGraphics shiny app can be used to display a wide variety of charts. Several charts are included by default, and many more can be added! This vignette provides details about how to add charts to safetyGraphics, and then walks through several examples with step-by-step instructions.

# Steps to Add a Chart

There are 3 steps required to add a chart in `safetyGraphics`

1. Create a configuration file
2. Create workflow functions
3. Initialize the app

Let's take a look at a simple example and then discuss technical details.

# Example 1 - Labs Box Plot

To create a simple chart, first create a "labsBoxPlot.yaml" configuration file with the following content: 
```
label: Example 1 - Box Plot of Lab Data
type: plot
domain: labs
workflow:
  main: labsBoxPlot
```

Next, create `labsBoxPlot.R` in the same location: 

```
labsBoxPlot <- function(data,settings){
    mapped_data <- data %>%
        select(
             CustomValue = settings[["value_col"]], 
             CustomMeasure = settings[["measure_col"]]
        )

    ggplot(data = mapped_data, aes(x = CustomMeasure, y = CustomValue)) + geom_boxplot() 
}
```

Finally, save the files in your working directory and initialize the app by calling `safetyGraphicsApp(chartSettingsPaths=getwd())`. Under the charts tab, you'll see this beauty: 

<insert screenshot>

Next, we'll discuss more details regarding the chart configuration and workflow functions. 

# Chart Configuration
Chart configuration files are typically saved as YAML - the parameters used in the YAML file are:

- type: Type of chart. This generally syncs up with [shiny outputs/renderers](). See ?chartsTab for a full list of options. *Required* 
- label: A short description of the chart. *Optional. The name of the YAML file is used by default.*
- domain: The data domain(s) used in the chart *Optional. "Multiple" by default.*
- package: The package where the `{htmlwidget}` is saved *Required when type is "htmlwidget". Optional otherwise.*
- workflow: One or more items in the workflow used to create the chart. More detail about the in the following section. *Required* 

The YAML configuration files are generally processed using `safetyGraphics::makeChartConfig()`, which converts them to an R list which is then passed to `safetyGraphicsApp()`. This process adds a few additional parameters:

- name: Name of the chart - pulled from the YAML file name. 
- path: Full path of the YAML file
- functions: a list of functions that can be used to create the chart. These are typically associated with items in the `workflow` defined in the YAML config. More on this in the following section. 
 
# Workflow Configuration

The workflow section of the configuration defines the process used to draw a chart by identifying one or more R functions that are loaded in to shiny and then used to create the chart. Every workflow must define how the chart is drawn, and many workflows will also customize the `data` and `mapping` objects used by safetyGraphics so that they can be used by the charts. 

Any number of functions can be identified, but only a few key functions will be called directly by the shiny app (other functions can then be called within those key functions as needed). The exact parameterization of the workflow is different for different chart types, so the details for each type of chart are defined below. 

## Workflow - Default

The default workflow configuration applies to all `type` values except for `htmlwidget` and `module`, which are defined below. The following workflow parameters are accepted. 

- `plot` *required* - function to generate the plot.  Takes `data` and `settings` as inputs by default, but can be customized via the `init` function described below. Should return an object that can be output using the renderer for the specified `type`. 
- `init` - function called before the chart is generated. The function should take `data` and `settings` as inputs and return `params` which should be a list which is then provided to the plot function below. If a `domain` is specified, only domain-level information is passed to the init function, otherwise named lists containing information for all domains is provided. The mapping is parsed as a list using `generateMappingList()` before being passed to the init function.  By default, init returns an unmodified list of data and settings - possibly subset to the specified domain (e.g. list(data=data, settings=settings))

## Workflow Configuration - htmlwidget

The following workflow objects are supported: 
- `widget` *Required* - the name of the widget. Note that widgets must be defined in the `package` listed in the config. 
- `init` - Same as above. Note that the parameters returned are passes as the `x` parameter in `?htmlwidgets:createWidget`

## Workflow Configuration - module

A [shiny module]() using the typical workflow.
- `server` *required* - name of the module's server function
- `ui` *required* - name of the module's ui function
- `init` - same as above.

# Workflow Functions

<Section describing function creation coming soon> 

# Adding Custom Charts to safetyGraphics

The charts in the app are defined using the `charts` parameter in `safetyGraphicsApp()`. There are 2 functions that can be used to easily generate a custom list of charts: 
- `MakeChartConfig(files, dirs)` - Takes a list of yaml config files and/or directories containing yaml config files and returns a list object with the all configs found in those locations (relative to the working directory). This is frequently used behind the scenes since the default value for the `charts` parameter in `safetyGraphicsApp()` is `MakeChartList(dirs="inst/config/charts")`. 
- `AddChartConfig(charts, file)`  **coming soon?** - Adds the config(s) found single yaml file to an existing charts list. 

To add a single chart defined in "myCustomChart.yaml" to the safetyGraphics you could run:

```
defaultCharts<-MakeChartConfig(dirs="inst/config/charts")
customCharts<-addChartConfig(defaultCharts,"myCustomChart.yaml") 

#Or the code below gives the same result
#customCharts <-MakeChartConfig(dirs="inst/config/charts", files=c("myCustomChart.yaml"))  

safetyGraphicsApp(charts=customCharts)
```