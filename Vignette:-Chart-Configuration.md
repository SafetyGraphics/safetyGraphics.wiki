# Introduction

The {safetyGraphics} shiny app can be used to display a wide variety of charts. This vignette provides details about the charting process including step-by-step instructions for adding new charts and technical specifications, but first we need to talk about a 2nd package ...

# Introducing {safetyCharts}

While this is technically a vignette for {safetyGraphics}, the {safetyCharts} package is just as important here. The roles of the packages can be summarized in just a few words: 

 **The {safetyGraphics} platform displays charts from {safetyCharts}.**
 
This relationship is central to the technical framework for the safetyGraphics app. By itself, the `safetyGraphics` **platform** really doesn't do much! In fact, none of the content on the Charts tab is actually found in the `safetyGraphics` package; it's all imported from elsewhere! As you've probably guessed, the default charts live in the `safetyCharts` package. `safetyCharts` has over a dozen charts that are configured to work with {safetyGraphics}, but can also easily be used independently. 

While {safetyGraphics} and {safetyCharts} are designed to work seamlessly together, users can also add charts from other packages. In fact, several charts in {safetyCharts} are just wrappers that load charts from other packages for use in {safetyGraphics}. The rest of this vignette provides a series of step-by-step examples detailing how this process works for different types of charts. 

# {safetyGraphics} Chart Components

To add a chart to safetyGraphics, two components are required: 

1. A Configuration Object 
2. A Chart Function 

The configuration file captures metadata about the chart for use in the app and is typically saved as a YAML file. Several example configuration files are provided in the examples below, and YAML Configuration files for {safetyCharts} are saved [here](https://github.com/SafetyGraphics/safetyCharts/tree/dev/inst/config). 

The chart function typically takes a list of `settings` and a list of `data` as inputs and returns a chart object ready to be displayed in the app. Details of charting functions vary somewhat for different chart types, as explained in the examples below. 

A full technical specification of this chart configuration framework is provided in Appendix 1. 

# Example 1 - Hello World

Once you've created the configuration and chart functions, the chart can be added to the app via the `charts` parameter in `safetyGraphicsApp()`. Consider this simple "Hello World" example: 

```
# Chart Function
helloWorld <- function(data, settings){
    plot(-1:1, -1:1)
    text(runif(20, -1,1),runif(20, -1,1),"Hello World")
}

# Chart Configuration
helloworld_chart<-list(
    env="safetyGraphics",
    name="HelloWorld",
    label="Hello World!",
    type="plot",
    domain="aes",
    workflow=list(
        main="helloWorld"
    )
)

safetyGraphicsApp(charts=list(helloworld_chart))
```

It's also easy to add a custom chart to the default charts provided in {safetyCharts} using the `makeChartConfig()` function: 

```
charts <- makeChartConfig(packages="safetyCharts") # or just makeChartConfig() since safetyCharts is included by default
charts$helloworld<-helloworld_chart
safetyGraphicsApp(charts=charts)
```

Here's our Hello World the chart running in the app: 

![image](https://user-images.githubusercontent.com/3680095/129573224-0164a7ca-bb40-4c2a-af7e-83fa3750f6c8.png)

# Example 2 - Static Outlier Explorer 

Now let's consider a more complex example that makes use of the `data` and `settings` provided in `safetyGraphics`. In this section, we use {ggplot2} to create a spaghetti plot for tracking outliers in lab data. First, consider the following code which creates a stand-alone plot for a single data set:

```
# Use sample clinical trial data sets from the {safetyData} package
library(safetyData) 
library(ggplot2)
library(dplyr)

# Define data mapping using a format similar to a reactive safetyGraphics mapping 
settings <- list(
    id_col="USUBJID",
    value_col="LBSTRESN",
    measure_col="LBTEST",
    studyday_col="LBDY"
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
    p<-ggplot(data = data, plot_aes) +
        geom_path(alpha=0.15) + 
        facet_wrap(
            as.name(settings$measure_col),
            scales="free_y"
        )
    return(p)
}

spaghettiPlot(
    safetyData::sdtm_lb %>% 
        filter(LBTEST %in% c("Albumin","Bilirubin","Calcium","Chloride")), 
    settings
)
```

Running the code above should create a plot with 4 panels:

![image](https://user-images.githubusercontent.com/3680095/129230685-35b297be-34df-4766-a158-8028ff23ddde.png)

With minor modifications, this chart can be added to the {safetyGraphics} shiny app, which allows us to create the chart with any mappings/data combination loaded in the app. The `spaghettiPlot()` function above is already written to work with safetyGraphics, so we just need to create the chart configuration object. This time we'll capture the configuration in a [YAML](https://yaml.org/) file.

```
env: safetyGraphics
label: Spaghetti Plot
type: plot
domain: 
  - labs
workflow:
  main: spaghettiPlot
links:
  safetyCharts: https://github.com/SafetyGraphics/safetycharts
```

With the charting function loaded in to our session and the configuration file saved in our working directory as `spaghetti.yaml`, we can add the chart to the app as follows: 

```
library(yaml)
charts <- makeChartConfig()
charts$spaghetti<-prepareChart(read_yaml('spaghetti.yaml'))
safetyGraphicsApp(charts=charts)
```
Under the charts tab, you'll see: 

![image](https://user-images.githubusercontent.com/3680095/129575084-71b08ad4-4f09-479b-b1c3-b4845c115717.png)

If you look closely at the `spaghettiPlot()` code above, you'll noticed some details that make the chart work in the app:  

 - The chart function is written as a function taking `data` and `settings` as inputs. This is the expected parameterization for most charts in {safetyGraphics}. 
- The references to `settings` use parameters that are defined on the mapping tab. Behind the scenes, these are defined in the `safetyGraphics::meta`.
- The `spaghettiPlot` function is referenced in the `main` item the YAML `workflow`. This tells the app which function to use to draw the chart.

These details allow users to dynamically define data attributes for any labs data set, allowing the chart to be reused across many different types of data. 

This example is inspired by `safetyCharts::safety_outlier_explorer` - the [charting function](https://github.com/SafetyGraphics/safetyCharts/blob/dev/R/safety_outlier_explorer.R) and [yaml configuration file](https://github.com/SafetyGraphics/safetyCharts/blob/dev/inst/config/safetyOutlierExplorerStatic.yaml) on are GitHub.

# Example 3 - Shiny Module

{safetyGraphics} also supports defining charts as Shiny Modules. Once you're [familiar](https://shiny.rstudio.com/articles/modules.html) [with](https://mastering-shiny.org/scaling-modules.html) [modules](https://emilyriederer.netlify.app/post/shiny-modules/), they are relatively straightforward to use with safetyGraphics. 

Let's take a look at a simple module that extends the functionality of the static chart from the example above. Once again, this example is based upon `safetyCharts`, and you can see the [code](https://github.com/SafetyGraphics/safetyCharts/blob/dev/R/mod_safetyOutlierExplorer.R) and [config](https://github.com/SafetyGraphics/safetyCharts/blob/dev/inst/config/safetyOutlierExplorerModule.yaml) on GitHub. 

The config object for a module differs from a static chart is that the workflow section of the YAML file must specify `ui` and `server` functions instead of a `main` charting function.  This example defines a simple UI function that allows users to select which lab measurements should be included in the spaghetti plot from example 1: 

``` 
safetyOutlierExplorer_ui <- function(id) {
    ns <- NS(id) 
    sidebar<-sidebarPanel(
        selectizeInput(
            ns("measures"), 
            "Select Measures", 
            multiple=TRUE, 
            choices=c("")
        )
    )
    main<-mainPanel(plotOutput(ns("outlierExplorer")))
    ui<-fluidPage(
        sidebarLayout(
            sidebar,
            main,
            position = c("right"),
            fluid=TRUE
        )
    )
    return(ui)
}
``` 

Next we define a server function that populates the control for selecting measurements and then draws the plot using [`safetyCharts::safety_outlier_explorer()`](https://github.com/SafetyGraphics/safetyCharts/blob/dev/R/safety_outlier_explorer.R) charting function - which is based on the `spaghetti()` function ! Note that the server function takes a single reactive `params` object containing the data (`params$data`) and settings (`param$settings`) as input. 

``` 
safetyOutlierExplorer_server <- function(input, output, session, params) {

    ns <- session$ns
    # Populate control with measures and select all by default
    observe({
        measure_col <- params()$settings$measure_col
        measures <- unique(params()$data[[measure_col]])
        updateSelectizeInput(
            session, 
            "measures",
            choices = measures,
            selected = measures
        )
    })

    # customize selected measures based on input
    settingsR <- reactive({
        settings <- params()$settings
        settings$measure_values <- input$measures
        return(settings)
    })

    #draw the chart
    output$outlierExplorer <- renderPlot({safety_outlier_explorer(params()$data, settingsR())})
}
```

Finally, the YAML configuration file looks like this  - just the workflow and label changes from Example 1: 

```
env: safetyGraphics
label: Outlier Explorer - Module
type: module
package: safetyCharts
domain: 
  - labs
workflow:
  ui: safetyOutlierExplorer_ui
  server: safetyOutlierExplorer_server
links:
  safetyCharts: https://github.com/SafetyGraphics/safetycharts
``` 

Initializing the app as usual by adding it to the chart list: 
`charts$outlierMod<-prepareChart(read_yaml('outlierMod.yaml'))`

Unselecting a few measures gives the following display: 
![image](https://user-images.githubusercontent.com/3680095/129578650-56ee66ea-591b-42a1-9a7f-7aa3a5247a18.png)

# Example 4 - htmlwidgets and init functions

You can also add custom htmlwidgets to safetyGraphics. In fact, many of the [default charts](https://github.com/SafetyGraphics/safetyCharts/tree/dev/inst/htmlwidgets) imported from safetyCharts are javascript libraries that are imported as htmlwidgets. Like shiny modules, htmlwidgets are relatively simple to use once you are [familiar with the basics](https://www.htmlwidgets.org/). 

The biggest differences between widgets and other charts in safetyGraphics are: 

1. The widget must be contained in a package, which must be specified in the YAML file. 
2. The widget expects a `widget` item giving the name of the widget in the YAML workflow. 
3. By default, the data and settings for a widget are passed in a list (`list(data=data, settings=settings)`) to the `x` parameter in `htmlwidget::createWidget`.  

Items 1 and 2 above are simple enough, but #3 is likely to create problems unless the widget is designed specifically for usage with safetyGraphics. That is, if the widget isn't expecting `x$settings` to be a list that it uses to configure the chart, it probably isn't going to work as expected. 

Fortunately, there's a workaround built in to safetyGraphics in the form of `init` workflow functions. Init functions run before the chart is drawn, and can be used to create custom parameterizations. The init function should take `data` and `settings` as inputs and return `params` which should be a list which is then provided to the chart (see the appendix for more details). The [init function](https://github.com/SafetyGraphics/safetyCharts/blob/dev/R/init_aeExplorer.R) for the the interactive [AE Explorer](https://github.com/RhoInc/aeexplorer) is a good example. It starts by [merging demographics and adverse event data](https://github.com/SafetyGraphics/safetyCharts/blob/c37f3ac7883b15ab3d8a36e597dec85728657fd7/R/init_aeExplorer.R#L16-L18) and then proceeds to [create a customized settings object](https://github.com/SafetyGraphics/safetyCharts/blob/c37f3ac7883b15ab3d8a36e597dec85728657fd7/R/init_aeExplorer.R#L20-L43) to match [the configuration requirements](https://github.com/RhoInc/aeexplorer/wiki/Configuration) of the javascript chart renderer. This init function is then saved under `workflow$init` in the chart config object. 

The rest of the [chart configuration YAML](https://github.com/SafetyGraphics/safetyCharts/blob/dev/inst/config/aeExplorer.yaml) is similar to the examples above, and the chart is once again by passing the chart config object to `safetyGraphicsApp()`
 
# Appendix #1 - Chart Configuration Specifications

## Configuration Overview

In {safetyGraphics}, charts are defined with lists that have several required parameters. 

![image](https://user-images.githubusercontent.com/31833867/129916177-21f28a4f-ef3c-4b41-ae96-267794b465f1.png)

Chart configuration files are typically saved as YAML - the parameters used in the YAML file are:

- type: Type of chart. This generally syncs up with [shiny outputs/renderers](). See ?chartsTab for a full list of options. *Required* 
- label: A short description of the chart. *Optional. The name of the YAML file is used by default.*
- domain: The data domain(s) used in the chart *Optional. "Multiple" by default.*
- package: The package where the {htmlwidget} is saved *Required when type is "htmlwidget". Optional otherwise.*
- workflow: One or more items in the workflow used to create the chart. More detail about the in the following section. *Required* 

Before the app is initialized, the raw YAML configuration files are typically converted to a list using `safetyGraphics::makeChartConfig()`. This process adds a few additional parameters:

- name: Name of the chart - pulled from the YAML file name. 
- path: Full path of the YAML file
- functions: a list of functions that can be used to create the chart. These are typically associated with items in the `workflow` defined in the YAML config. More on this in the following section. 
 
## Configuration Workflow by chart type

The workflow section in YAML identifies one or more R functions that are used to create the chart. Every workflow must define how the chart is drawn, and some workflows also customize the default `data` and `settings` objects provided by safetyGraphics so that they can be used by the charts. The exact parameterization of the workflow is different for different chart types, so the details for each type of chart are defined below. 

### Workflow - Default

The default workflow configuration applies to all `type` values except for `htmlwidget` and `module`, which are defined below. The following workflow parameters are accepted. 

- `plot` *required* - function to generate the plot.  Takes `data` and `settings` as inputs by default, but can be customized via the `init` function described below. Should return an object that can be output using the renderer for the specified `type`. 
- `init` - function called before the chart is generated. The function should take `data` and `settings` as inputs and return `params` which should be a list which is then provided to the plot function below. If a `domain` is specified, only domain-level information is passed to the init function, otherwise named lists containing information for all domains is provided. The mapping is parsed as a list using `generateMappingList()` before being passed to the init function.  By default, init returns an unmodified list of data and settings - possibly subset to the specified domain (e.g. list(data=data, settings=settings))

### Workflow Configuration - htmlwidget

The following workflow objects are supported: 
- `widget` *Required* - the name of the widget. Note that widgets must be defined in the `package` listed in the config. 
- `init` - Same as above. Note that the parameters returned are passes as the `x` parameter in `?htmlwidgets:createWidget`

### Workflow Configuration - module

A [shiny module]() using the typical workflow.
- `server` *required* - name of the module's server function
- `ui` *required* - name of the module's ui function
- `init` - same as above.

# Appendix 2 - Technical workflow

This appendix attempts to describe most of the technical process used to render a chart using the standard safetyGraphics workflow. 

1. `safetyGraphicsApp()` is called with the default settings or with a `chartSettingsPaths`. 
2.  `app_startup` calls `MakeChartConfig()`. If no path was specified, it looks for charts in the `inst/config` folder of safetyCharts. 
3. `MakeChartConfig` converts YAML files in the specified directories to a list (code)
4. `MakeChartConfig` attempts to save the functions defined in the workflow section of the YAML to that same list under a `functions` parameter.
5. That list of charts is returned to `safetyGraphicsApp()` and then promptly passed to  `app_server` as the `charts` parameter. 
6. `app_server` then creates modules for each chart.  First, `UIs` are created via `chartsNav` (here) which then calls `ChartsTabUI` (here) which then calls the UI for each specific renderer. 
7. Then servers are created via `chartsTab` (here), which is where the workflow magic is implemented. 
8. A parameters object containing mappings and data for the chart are defined based on the specified domain (here)
9. Then, `init` functions are called to update those parameters if they are defined in the workflow (here). 
10. Next, those parameters are passed to the correct `chartRendererXXX` functions along with any relevant components of the chart object.
11. Finally, `chartRendererXXX`  just calls the relevant render function!