# Overview

The safetyGraphics shiny app can be used to display a wide variety of charts. Each chart included in the app must have a configuration file, which is most commonly saved in a YAML file, which is described in detail in this document. 

Lets start by looking at the configuration file for an interactive AE Timeline graphic, save as aeTimelines.yaml:

```
chart: aeTimelines
label: Safety Timelines
type: htmlwidget
domain: aes
depends: 
  - safetyCharts  
workflow:
  - widget: aeTimelines

```

The parameters are: 

- chart: the name of the chart object
- label: short description of the chart
- type: type of chart. This generally syncs up with [shiny outputs/renderers](). See ?chartsTab for a full list of options.
- depends: any package dependencies for your charts. 
- workflow: one or more items in the workflow used to create the chart. More detail in the following section. 


# Workflow

The workflow section of the configuration defines the process used to draw a chart by identifying one or more R functions that are loaded in to shiny and then used to create the chart. Every workflow must define how the chart is drawn, and many workflows will also customize the `data` and `mapping` objects used by safetyGraphics so that they can be used by the charts. 

Any number of functions can be identified, but only a few key functions will be called directly by the shiny app (other functions can then be called within those key functions as needed). The exact parameterization of the workflow is different for different chart types, so the details for each type of chart are defined below. 

## Workflow - Default

The default workflow configuration applies to all `type` values except for `htmlwidget` and `module`, which are defined below. The following workflow parameters are accepted. 

- `plot` *required* - function to generate the plot.  Takes `data` and `settings` as inputs by default, but can be customized via the `init` function described below. Should return an object that can be output using the renderer for the specified `type`. 
- `init` - function called before the chart is generated. The function should take `data` and `settings` as inputs and return `params` which should be a list which is then provided to the plot function below. If a `domain` is specified, only domain-level information is passed to the init function, otherwise named lists containing information for all domains is provided. The mapping is parsed as a list using `generateMappingList()` before being passed to the init function.  By default, init returns an unmodified list of data and settings - possibly subset to the specified domain (e.g. list(data=data, settings=settings))

## Workflow - htmlwidget

The following workflow objects are supported: 
- `widget` *Required* - the name of the widget. Note that widgets must be defined in the first package listed under dependencies. 
- `init` - Same as above. Note that the parameters returned are passes as the `x` parameter in `?htmlwidgets:createWidget`

## Workflow - module

A [shiny module]() using the typical workflow.
- `server` *required* - name of the module's server function
- `ui` *required* - name of the module's ui function
- `init` - same as above.

# Adding Custom Charts to safetyGraphics

The charts in the app are defined using the `charts` parameter in `safetyGraphicsApp()`. There are 2 functions that can be used to easily generate a custom list of charts: 
- `MakeChartConfig(files, dirs)` - Takes a list of yaml config files and/or directories containing yaml config files and returns a list object with the all configs found in those locations (relative to the working directory). This is frequently used behind the scenes since the default value for the `charts` parameter in `safetyGraphicsApp()` is `MakeChartList(dirs="inst/config/charts")`. 
- `AddChartConfig(charts, file)` - Adds the config(s) found single yaml file to an existing charts list. 

To add a single chart defined in "myCustomChart.yaml" to the safetyGraphics you could run:

```
defaultCharts<-MakeChartConfig(dirs="inst/config/charts")
customCharts<-addChartConfig(defaultCharts,"myCustomChart.yaml") 

#Or the code below gives the same result
#customCharts <-MakeChartConfig(dirs="inst/config/charts", files=c("myCustomChart.yaml"))  

safetyGraphicsApp(charts=customCharts)
```







