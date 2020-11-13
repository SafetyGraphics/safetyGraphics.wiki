# Overview

The safetyGraphics shiny app can be used to display a wide variety of charts. This vignette provides technical details about charting process including technical specifications and step-by-step instructions. Let's start with an example!

# Example 1 - Outlier Explorer 

In this section, we create a spaghetti plot and add it to the safetyGraphics app; the following sections circle back and walk through the details. First, create a stand-alone plot for a single data set:

```
# Load labs data
labs <- read.csv(
    'https://raw.githubusercontent.com/RhoInc/data-library/master/data/clinical-trials/renderer-specific/adbds.csv',
    stringsAsFactors = FALSE, 
    na.strings = c("NA","")
)

# Define data mapping using a format similar to a safetyGraphics mapping 
settings <- list(
  id_col="USUBJID",
  value_col="STRESN",
  measure_col="TEST",
  studyday_col="DY",
)

# Define a plotting function that takes data and settings as inputs 
spaghettiPlot <- function( data, settings ){
    # define plot aes - note use of standard evaluation! 
    plot_aes <- aes_(
        x=as.name(settings$studyday_col), 
        y=as.name(settings$value_col), 
        group=as.name(settings$id_col)
    )
    #create the plot
    p<-ggplot(data = labs, aes_(x = measure_col, y = CustomValue)) +
    geom_path(alpha=0.15) + 
    facet_wrap(
        as.name(measure_col),
         scales="free_y"
    )
    return(p)
}

# draw the plot
spaghettiPlot(labs, settings)

```

OK - we've got a plot with panels:

**insert screenshot**

To add this chart to safetyGraphics, create a ".yaml" configuration file in your working directory: 

```
label: Example 1 - Spaghetti Plot 
type: plot
domain: labs
workflow:
  main: spaghettiPlot
```

Finally, just initialize the app by calling `safetyGraphicsApp(chartSettingsPaths=getwd())`. Under the charts tab, you'll see this beauty: 

**insert screenshot**

Notice that the chart ran just fine with with the default labs data in safetyGraphics. Next, we'll discuss more details regarding the chart configuration and workflow functions. 

# Chart Configuration

Chart configuration files are typically saved as YAML - the parameters used in the YAML file are:

- type: Type of chart. This generally syncs up with [shiny outputs/renderers](). See ?chartsTab for a full list of options. *Required* 
- label: A short description of the chart. *Optional. The name of the YAML file is used by default.*
- domain: The data domain(s) used in the chart *Optional. "Multiple" by default.*
- package: The package where the `{htmlwidget}` is saved *Required when type is "htmlwidget". Optional otherwise.*
- workflow: One or more items in the workflow used to create the chart. More detail about the in the following section. *Required* 

Before the app is initialized, the raw YAML configuration files are typically converted to a list using `safetyGraphics::makeChartConfig()`. This process adds a few additional parameters:

- name: Name of the chart - pulled from the YAML file name. 
- path: Full path of the YAML file
- functions: a list of functions that can be used to create the chart. These are typically associated with items in the `workflow` defined in the YAML config. More on this in the following section. 
 
# Workflow Configuration

The workflow section in YAML identifies one or more R functions that are used to create the chart. Every workflow must define how the chart is drawn, and some workflows also customize the default `data` and `settings` objects provided by safetyGraphics so that they can be used by the charts. The exact parameterization of the workflow is different for different chart types, so the details for each type of chart are defined below. 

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

- Any number of functions can be identified, but only a few key functions will be called directly by the shiny app (other functions can then be called within those key functions as needed).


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

# Steps to Add a Chart

There are 3 steps required to add a chart in `safetyGraphics`

1. Create a configuration file
2. Create workflow functions (if needed)
3. Initialize the app

Let's take a look at an example and then discuss technical details.