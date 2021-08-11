# Overview

The `safetyGraphics` Shiny app provides an easy-to-use shiny application that can be used to create shareable safety graphics for any study. This vignette provides an overview of the app's functionality, shows how to load your own data in to the app and provides links to technical resources explaining how to customize the app.  

# safetyGraphics Demo

A demo of shiny application using demo data from the [{safetyData} package](https://github.com/SafetyGraphics/safetyData) is hosted [here](https://jwildfire.shinyapps.io/safetyGraphics/) or can be initialized with the `safetyGraphicsApp()` function in the R console. Let's take a quick look at the various pages in the app.

## Home Tab

A home page with a basic overview of the app loads when the app is opened.

![image](https://user-images.githubusercontent.com/3680095/129045822-da67d223-bc25-42ee-81c5-3c07bfcac2bd.png)

## Mapping Tab

The Mapping tab is used to tell charts which data columns and fields to use for various chart components. 

![image](https://user-images.githubusercontent.com/3680095/129053835-117fc779-0bda-4b8c-8ffe-0df8f5316a06.png)

This mapping process makes it easy to re-use charts across many different studies. The demo data has 3 data domains (labs, adverse events (aes) and demographics (dm)), but others can be added as well. The mapping tab is automatically filled in for common data standards, like the ADaM data shown here, but can also be filled in manually for non-standard data. 

## Filtering Tab

The Filtering tab allows users to interactively select which participants to include in charts. 

![image](https://user-images.githubusercontent.com/3680095/129056678-2e1dc2e0-15f9-435c-abff-326076ed3c8d.png)

This tab is created using the filter functionality included in the [{datamods} pacakge](https://github.com/dreamRs/datamods#filter). Whenever data is filtered in this tab, those filtered data are used in all charts (across all data domains). Note that the number of participants selected is always shown in the upper right hand corner of the app. 

## Charts Tab

Clicking the Charts tab opens a dropdown menu containing a series of charts related to clinical trial safety. Clicking the [Hepatic Safety Explorer](https://github.com/safetyGraphics/hep-explorer) opens this page:

![image](https://user-images.githubusercontent.com/3680095/129057688-14ed7de8-66c3-432e-840c-641eb0c29f27.png)

safetyGraphics supports many different kinds of charts including web-based interactive graphics using {htmlwidgets} (like the chart shown above), static plots, plotly plots and custom shiny modules. Each chart has a header that provides details about the chart, links to chart-specific resources and buttons that allow users to download a stand-alone html report or a .R file that reproduces the chart. See the [Custom Charts Vignette](https://github.com/SafetyGraphics/safetyGraphics/wiki/Chart-Configuration-Vignette-(v2)) for lots more detail about the safetyGraphics charting framework. 

## Settings Tab

Finally, the settings tab - shown as a gear icon ⚙️ -  

## Loading Study Data

There are 2 primary ways to load your study data in to the safetyGraphics shiny app: 

1. Using `safetyGraphicsInit()` shiny interface
2. Passing data directly to `safetyGraphicsApp()`

### Loading data with `safetyGraphicsInit()` 

`safetyGraphicsInit()` is a simple app that allows users to select charts and then load the data required via a point-and-click interface as shown below:

![image](https://user-images.githubusercontent.com/3680095/129047100-9203201e-124c-456f-b9fc-0b5c79b47a52.png)

The app dynamically determines which data sets are required for the selected charts and updates the "Data Loader" UI when the charts selection changes.

![image](https://user-images.githubusercontent.com/3680095/129047478-c1583ffa-2b3c-4e5c-9d51-2bd9c93e7c97.png)

The charts selected above just use data from the labs domain. Clicking the "Load" button next to "labs - <No data loaded>" lets you select a labs data set using the import functionality from the [`{datamods}` package](https://github.com/dreamRs/datamods#import) which allows you to select objects that are loaded in your R session or load data files from your file system. `{datamods}` supports loading anything that [{rio}](https://cran.r-project.org/web/packages/rio/index.html) can handle including text files, Excel, SAS and SPSS format. 

Once you've loaded files for all of the active data domains, the "Run App" button will become active. Click it to initialize the app. 

### Passing data to `safetyGraphicsApp()`
 
You can also initialize the app with custom data directly from the R console. The basic workflow is as follows: 

1. Load your data in to the R session
2. Save your data as a named list. The name of each list item should correspond to a safetyGraphics data domain. 
3. Run `safetyGraphicsApp()` using the `domainData` to pass the list of data frames. 

Here is a simple example of running the app with custom SDTM data from the safetyData library: 

```
library(safetyData)
sdtm <- list(
    dm=safetyData::sdtm_dm,
    aes=safetyData::sdtm_ae,
    labs=safetyData::sdtm_lb
)

safetyGraphics::safetyGraphicsApp(domainData=sdtm)
```

`safetyGraphicsApp()` also allows for additional customizations including selecting charts and loading custom metadata (see `?safetyGraphicsApp` for details). Also, note that this example and several other more advanced use-cases are included in the `safetyGraphics Cookbook - Advanced Examples` Vignette. 


---------------------------------------------------------------------

 When you open the app, you are taken to the Home Tab which contains some general information about the app and links to helpful documentation. Click on the Data Tab and you should see the "Data Upload" and "Data Preview" panels. The preview for the pre-loaded "Example data" dataset is shown by default.

<img src="https://user-images.githubusercontent.com/26064686/58193832-f4c27e80-7c91-11e9-918f-2fed9e034183.png"  width="90%">

To load your own data, simply click the browse button and select a `.csv` or `.sas7bdat` data set. Once the file is loaded, select it in the list at the bottom of the "Data Upload Panel". Once selected, the "Data Preview" panel will update automatically (along with the Settings, Charts, and Reports tabs). 

The charts in the safetyGraphics app are specifically designed for clinical trial safety monitoring, and require laboratory datasets that contain one row per participant per time point per measure. Data mappings for two common [CDISC](https://www.cdisc.org/) data standards - [SDTM](https://www.cdisc.org/standards/foundational/sdtm) and [ADaM](https://www.cdisc.org/standards/foundational/adam) - are pre-loaded in the application. As described below, the app can automatically generate charts for data sets using these standards; other data sets require some user configuration.  

## Update Settings

After loading your data, navigate to the Settings tab to customize the behavior of the charts. This tab includes a Charts panel for selecting the charts you want to visualize and other panels for different types of chart settings. For example, the "Data Mappings" panel (shown below for the "Example Data" ADaM data set) can be used to specify the column that contains the unique subject ID, and on the more general "Appearance Settings" panel, there is an option to specify a warning message to be displayed when the chart loads. You can hover the mouse over any setting label to get more details. The small numbers to the right of the settings labels indicate the number of charts that use the relevant setting. Mousing over them presents a list of these charts. 

<img src="https://user-images.githubusercontent.com/26064686/58194007-600c5080-7c92-11e9-9312-822d3be787ef.png"  width="90%">

When possible, items on the settings tab are pre-populated based on the data standard of the selected data set. If a SAS data set with labels is provided, the relevant column labels will appear within brackets [] next to their variable names. You can see this in the Data Mappings screenshot above. See the Case Studies below for more details regarding working with non-standard data and adding customizations to the charts. 

## View Chart

Once the settings configuration is complete, click on the Charts tab to view a drop-down of the available charts. A green check will display by charts that are ready to be visualized and a red X will indicate that settings need to be changed in order to render the chart. Simply click one of the options to view it. The chart tab updates automatically when settings are changed or new data is loaded. 
More details about chart functionality will be documented in separate vignettes.  

<img src="https://user-images.githubusercontent.com/26064686/58194187-da3cd500-7c92-11e9-8067-76df1987e256.png"  width="90%">

## Export Results

Navigate to the Reports tab to choose reports for export and click the "Export Chart(s)" button at the bottom to create a standalone copy of the charts using the current configuration. The export functionality combines the data, code, and settings for the charts in to a single file. In addition to the charts themselves, the export includes a summary of the tool, and code to recreate the customized charts in R. 

<img src="https://user-images.githubusercontent.com/26064686/58194279-1a9c5300-7c93-11e9-8347-b0b0f33be05b.png"  width="90%">

# Case Study #1 - Mapping Non-Standard data

## Overview

When a new data file is loaded, the app will detect whether the dataset is formatted according to ADaM or SDTM data standards.  If the uploaded dataset matches one of these standards, the settings tab will be pre-populated accordingly, and little or no custom user customization will be needed to generate a basic chart. However, no data standard is strictly required; the app also works with data in other formats. The specific data columns required varies between charts. For example, the only firm data requirements for the Hepatic Explorer chart are:

- The data must have one record per participant per timepoint per lab test. That is, the data should be long, not wide.
- The data must have columns for: 
    - Unique Subject Identifier (ID Column)
    - Name of Measure or Test (Measure Column)
    - Numeric finding or result (Value Column)
    - Numeric upper limit of normal for the test
    - Numeric lower limit of normal for the test
    - Numeric study day
- The following values must be present in the column corresponding to Measure or Test:
    - Aminotransferase, alanine (ALT)
    - Aminotransferase, aspartate (AST)
    - Alkaline phosphatase (ALP)
    - Total Bilirubin

The app also supports data sets that partially match the pre-loaded data standards. The step-by-step instructions below outline how to create a chart for one such data set. 
 
## Step-by-step

### 1. Open the App

Paste the following code into RStudio: 

```
#Code to initialize shiny application
install.packages("safetyGraphics") 
library("safetyGraphics") 
safetyGraphicsApp()
```

### 2. Load Data

Use the "Browse.." button on the data upload section of the data tab to load a non-standard data set. We'll use the `.csv` saved [here](https://github.com/SafetyGraphics/safetyGraphics/tree/master/inst/safetyGraphics_app/tests/partialSDTM.csv), but the process is similar for other data sets. Notice that once the data is loaded, the app will detect whether the data matches one of those pre-loaded standards, and a note is added to indicate whether a match is found. Our sample data is a partial match for the SDTM standard. Once you select the newly loaded data set, the app should look like the screen capture below. Click on the Charts tab and note the red X's in the drop-down indicating that user customization is needed.

<img src="https://user-images.githubusercontent.com/26064686/58194590-f2f9ba80-7c93-11e9-8e1f-bb71f79dbe91.png"  width="90%">

### 3. Select Columns

Next, click the "Settings" tab in the nav bar at the top of the page. The page should look something like this: 

<img src="https://user-images.githubusercontent.com/26064686/58195352-b9c24a00-7c95-11e9-8c75-e2ee30821ff3.png"  width="90%">

Behind the scenes, a validation process is run to check if the selected settings match up with the selected data set to create a valid chart. Green (for valid) and red (for invalid) status messages are shown after each label in the Settings tab - you can hover the mouse over the status to get more details. 

As you can see, we've got several invalid settings with red status messages. We now need to go through and update each invalid setting and turn its status icon into a green check. Once all of the individual settings are valid, the red Xs in the Charts drop-down will turn to green checks, and the chart will be created. Let's hover over the red X by the Measure Column Setting to see the detailed description of the failed check: 

<img src="https://user-images.githubusercontent.com/26064686/58195501-17ef2d00-7c96-11e9-8550-92f63593962b.png" width="90%">

As you might've guessed from the empty select box, the check failed because no value is specified for the setting. Choosing the measure column is simple. Click the select box to see pre-populated options corresponding to the columns in the data.

<img src="https://user-images.githubusercontent.com/26064686/58195765-b7142480-7c96-11e9-95ea-7848314fe6a3.png" width="60%">

Now select ID for the ID column, LBTEST for the Measure Column,  and LBDY for the Study Day Column option. Your setting page should look something like this:

<img src="https://user-images.githubusercontent.com/26064686/58195966-37d32080-7c97-11e9-9081-dedf36556052.png" width="90%">

Now we need to fill in the 4 inputs beneath Measure Column. You may have noticed that there were no options available for these inputs when the page loaded. This is because these options are field level data that depend on the Measure Column option. Once you selected a Measure Column, the options for these inputs were populated using the unique values found in that data column. To fill them in, just type the first few letters of the lab measure in the text box. For example, type "Alan" for the Alanine Aminotransferase value input and select the correct option. 

<img src="https://user-images.githubusercontent.com/26064686/58196481-656c9980-7c98-11e9-8817-04443b82f6b8.png" width="60%">

Repeat the process for the other 3 "value" inputs and viola, the red X changes to a green check, and the Hepatic Explorer chart is ready. 

<img src="https://user-images.githubusercontent.com/26064686/58196573-93ea7480-7c98-11e9-8d49-36fb1de03501.png" width="90%">

### 4. View Chart

Now that we've got the data mapping complete, just select "Hepatic Explorer" from the Chart tab drop-down. 

<img src="https://user-images.githubusercontent.com/3680095/51569449-3f9dc800-1e51-11e9-8594-6262358ac79f.png" width="80%">

The chart has lots of useful interactive features built in, but we'll cover those in a separate vignette. 

### 5. Export Chart

To export the chart, click the Reports Tab, make sure that the Hepatic Explorer has a check by it, and click the "Export Chart(s)" button. Your chart, along with the other valid charts, will be saved in an `.html` file and downloaded to your machine. 

Open the downloaded file in a new tab in your browser and you'll see tabs for each of the charts and an "Info" tab. The Hepatic Explorer tab will be identical to the chart shown above, with all of your customizations intact. The "Info" tab, shown below, has a brief description of the safetyGraphics package and source code that you can use to recreate the charts in R.

<img src="https://user-images.githubusercontent.com/26064686/58196926-4c181d00-7c99-11e9-940d-e264081694a8.png" width="90%">

The html file contains all of the data and code for the charts and is easy to share. Just send the file to the person you're sharing with, and tell them to open it in their web browser (just double-click the file) - they don't even need R. 

## Summary 

This case study shows how to create a shareable chart created using custom settings in just a few clicks. Continue reading to find out how to add customizations to your chart. 

# Case Study #2 - Adding Customizations

## Overview

Only the most basic settings used by the `safetyGraphics` displays are populated by default, but users can also add a wide variety of additional customization. We'll walk through a few common customizations for the Hepatic Explorer chart in this case study including:

- Adding grouping variables
- Adding filter variables
- Defining which rows should be included in the analyses using the Analysis Flag options
- Defining the baseline measurement using the Baseline options

## Step-by-Step

### 1. Open the App

Just paste this code in to RStudio: 

```
#Code to initialize shiny application
install.packages("safetyGraphics") 
library("safetyGraphics") 
safetyGraphicsApp()
```

We'll use the pre-loaded example data for this case study, so there is no need to load your own data file. 

### 2. Add Filters and Groups

The `SafetyGraphics` Hepatic Explorer chart offers native support for data-driven groups and filtering. Any data column can be used to add filter and grouping controls to the chart. One common use case is to add grouping by treatment arm and filtering by site, race and sex. All of this can be done with just a few clicks. As you might have guessed, you just update the "Filter columns" and "Group columns" inputs as shown:

<img src="https://user-images.githubusercontent.com/26064686/58197132-9d281100-7c99-11e9-8608-49ce299e0013.png" width="45%">

Select "Hepatic Explorer" from the Charts drop-down tab to see the following chart (with orange boxes added around the newly created filters and groups for emphasis): 

<img src="https://user-images.githubusercontent.com/26064686/58197282-ea0be780-7c99-11e9-8304-682533dccc93.png" width="90%">

A word of warning - both grouping and filtering work best using categorical variables with a relatively small number of groups (less than 10 or so). With that said, there is no official limit on the number of unique values to include in a group or filter, so if you followed the example above but chose "AGE" (with over a dozen unique integer values) instead of "AGEGR1" (with 3 categorical levels), you might not love the functionality in the chart. Fortunately, it's easy to go back and update the chart to use the categorized variable instead - just go back to the settings tab and update the corresponding setting. 

### 3. Flag Rows of Special Interest

You can also use the settings page to identify important values in the data. For the Hepatic Explorer chart, you can flag baseline values (using the "Baseline column" and "Baseline values" inputs) and values included in the analysis population (using "Analysis Flag column" and "Analysis Flag values" inputs). In both cases, you need to choose the "column" first, and then choose 1 or more corresponding "values".  Here are some suggested settings using our sample data: 

<img src="https://user-images.githubusercontent.com/26064686/58197404-2dfeec80-7c9a-11e9-8ddf-62bc0af6577b.png" width="70%">

In the Hepatic Explorer chart, adding a baseline flag enables the users to view a baseline-adjusted version of the chart. Click the chart tab, and then change the "Display Type" control to "Baseline Adjusted (mDish)". 

<img src="https://user-images.githubusercontent.com/26064686/58197487-60104e80-7c9a-11e9-8139-6e9f3d709162.png" width="90%">

We're following ADaM conventions and using "flag" columns ending in "FL" and "Y" values for the configuration here, but any column/value combination is allowed. For example, you could use study day 0 to define baseline by setting baseline column to "ADY" and baseline value to "0". 

### Summary

This case study shows how to add some basic customizations to your Hepatic Explorer chart with a few clicks in the shiny application. Note that not all customizations are available in the shiny app. You can access more granular settings by looking at the documentation for the underlying [hep-explorer github repo](https://github.com/SafetyGraphics/hep-explorer) javascript library.  
