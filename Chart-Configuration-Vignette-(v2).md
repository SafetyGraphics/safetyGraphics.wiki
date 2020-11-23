# Overview

The `safetyGraphics` shiny app can be used to display a wide variety of charts. The `safetyCharts` package contains many charts that are included by default, but users can also add charts from other packages or create their own charts from scratch. This vignette provides technical details about charting process including technical specifications and step-by-step instructions. 

# Example 1 - Static Outlier Explorer 

In this section, we create a spaghetti plot for tracking outliers in lab data. First, consider the code to create a stand-alone plot for a single data set:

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
    studyday_col="DY"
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

# draw the plot
spaghettiPlot(labs, settings)
```

Running the code above should create a plot with panels:

![image](https://user-images.githubusercontent.com/3680095/100007816-9dc3cb00-2d9a-11eb-8a82-3d9a77e6a402.png)

Adding this chart to safetyGraphics allows us to create the chart with any labs data set using our standard safetyGraphics workflow. First, create a ".yaml" configuration file in your working directory: 

```
label: Example 1 - Spaghetti Plot 
type: plot
domain: labs
workflow:
  main: spaghettiPlot
```

This YAML file tells safetyGraphics everything it needs to know to render the chart; See appendix 1 for a full specification for all chart types.  With the charting function and configuration well defined, we can initialize the app by calling `safetyGraphicsApp(chartSettingsPaths=getwd())`. Under the charts tab, you'll see this beauty: 

![image](https://user-images.githubusercontent.com/3680095/100011100-3e1bee80-2d9f-11eb-941a-0e23500d1ef7.png)

If you looked closely at the code above you may have noticed some details that allowed the chart to run with a different data set. First, the chart was written as a function taking `data` and `settings` as inputs. Though it can be overridden if needed, this is the expected parameterization for most safetyGraphics charts. Second, the references in settings used mapping parameters that are already defined in `safetyGraphics::meta`. These mappings allow users to dynamically define data attributes for any labs data set, allowing the chart to be reused across many different types of data. 

Finally, you may have noticed that the `spaghettiPlot` function is referenced in the `main` item the YAML `workflow`. This tells safetyGraphics which function to use to call the chart. In fact, the other components in the initial code chunk aren't used at all in safetyGraphics. The workflow shown in that first code chunk can be helpful when developing a new chart, but should be simplified once the chart function has been created. As such, we propose the following as a more reusable workflow, which we'll use in the remaining examples:

1. Create a new R Project.
2. Save the `spaghettiPlot()` function as `spaghettiPlot.R` 
2. Create the `spaghettiPlot.yaml` file
3. Call `safetyGraphicsApp(chartSettingsPaths=getwd())` to start the app. 

Finally, note that this particular example is inspired by `safetyCharts::safety_outlier_explorer`, so if you'd like to see a more complex implementation of this spaghetti plot, you can see the [charting function](https://github.com/SafetyGraphics/safetyCharts/blob/dev/R/safety_outlier_explorer.R) and [yaml configuration file](https://github.com/SafetyGraphics/safetyCharts/blob/dev/inst/config/safetyOutlierExplorerStatic.yaml) on GitHub.

# Example 2 - Shiny Module



# Example 3 - HTML widget

# Example 4 - Chart with Custom Initialization Function



# Appendix #1 - Chart Configuration Specifications

## Configuration Overview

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