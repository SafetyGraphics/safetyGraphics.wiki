# Overview

The `safetyGraphics` Shiny app provides an easy-to-use point-and-click interface to create shareable safety graphics for any study. You can open up the app using the code below, or visit a hosted version [here](https://becca-krouse.shinyapps.io/safetyGraphicsApp/).

```
#Code to initialize shiny application
devtools::install_github("ASA-DIA-InteractiveSafetyGraphics/safetyGraphics") 
library("safetyGraphics") 
safetyGraphicsApp()
```

# Typical Workflow

After opening the app, a user will typically follow the workflow below. In short, she will load data (once), tweak settings and view her charts (maybe more than once), and then export a snapshot of her charts for other users. 

<img src="https://user-images.githubusercontent.com/3680095/51403731-f4b14700-1b16-11e9-9d5a-fb31df48bb87.png" width="60%" height="60%">

This workflow lines up with the items in the toolbar for the App.

<img src="https://user-images.githubusercontent.com/3680095/51495225-794ad200-1d70-11e9-9b1b-9c602dac27a1.png"  width="60%" height="60%">

More information about each step in the process is shown below.

## Load Data

When a user opens the app, they are taken to the Data Tab with "Data Upload" and "Data Preview" panels. The preview for the pre-loaded "Example data" set is loaded by default.

<img src="https://user-images.githubusercontent.com/3680095/51489521-6b3f8600-1d5d-11e9-907a-1fce165edad9.png"  width="60%" height="60%">

To load your own data, simply click the browse button and select a `.csv` or `.sas7bdat` data set. Once the file is loaded, select it in the list at the bottom of the "Data Upload Panel". Once selected, the "Data Preview" panel will update automatically (along with the Settings and Chart tabs). 

### Data Standards

The charts in the safetyGraphics app are specifically designed for clinical trial safety monitoring, and require laboratory datasets that contain one row per participant per time point per measure. Data mappings for two common [CDISC](https://www.cdisc.org/) data standards - [SDTM](https://www.cdisc.org/standards/foundational/sdtm) and [ADaM](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) - are pre-loaded in the application. Whenever a new data set is loaded, the app attempts to detect whether the data matches one of those standards, and a note is added to indicate whether a match is found, as shown below. 

<img src="https://user-images.githubusercontent.com/3680095/51490050-e81f2f80-1d5e-11e9-83b2-7138d2fad87f.png"  width="40%" height="40%">

## Update Settings

After loading their data, the user can use the Settings tab to customize the behavior of the charts. This tab includes panels for "Data Mapping" (shown below for the "Example Data" ADaM data set), like specifying the column that contains the unique subject ID, and for more general "Appearance Settings", like specify a warning message to be displayed when the chart loads. Users can hover the mouse over any setting label to get more details. 

<img src="https://user-images.githubusercontent.com/3680095/51495648-f1fe5e00-1d71-11e9-97e6-939ef6d08a9b.png"  width="60%" height="60%">

When possible, items on the settings tab are pre-populated based on the data standard of the selected data set and the default settings for the charts. See the Case Studies section below for more details regarding working with non-standard data and adding user customizations to the charts. 

## View Chart

Once the settings configuration is complete and a green check is shown in the navigation bar, click the chart tab to view the chart. The chart tab updates automatically when settings are changed or new data is loaded. The eDish chart using the customizations in the "Adding Custom Functionality" section is shown below. Each chart has its own set of interactive features and clinical uses, which are documented in separate vignettes. 

<img src="https://user-images.githubusercontent.com/3680095/51504626-c8a3f900-1d96-11e9-91d5-3641378844f1.png"  width="60%" height="60%">

## Export Results

Finally, click the "Export Chart" button to create a standalone copy of the chart using the current configuration. The export functionality combines up the data, code and settings for the chart in to a single file. In addition to the chart itself, the export includes a summary of the tool, and code to recreate the customized chart in R. 

<img src="https://user-images.githubusercontent.com/3680095/51543124-b61ad580-1e11-11e9-8fe2-fe1a67a83583.png"  width="60%" height="60%">

# Case Study #1 - Mapping Non-Standard data

When a user loads a new data set, default settings are generated based on the detected data standard, and used to populate the settings tab. Most of the required settings are pre-populated for for data sets using the ADaM and SDTM standards so little or no custom user customization is needed to see a basic chart. 

Behind the scenes a validation process is run to make sure the current settings match up with the selected data set to create a valid chart. In the navigation bar, a green check or red x is shown to indicate whether the current settings can be used to create a chart. Further, Green (for valid) and red (for invalid) status messages are shown after each label in the settings tab. Users can hover the mouse over the status to get more details. 


For data sets that do not use the ADaM and SDTM standards, users can complete the data mapping process manually. Settings where no matching data column was found will have red notes. The dropdown will automatically be populated with all columns in the data set, as shown. 

![image](https://user-images.githubusercontent.com/3680095/51504095-d441f080-1d93-11e9-9daf-293a027bd831.png)

The validation is re-run each time a setting changes. Once the user selects columns for all required data mappings, the validation icons in the navigation bar will turn to green checks. 

It's likely that additional data domains, like adverse events, will be added in later releases. 

# Case Study #2 - Adding Customizations


Only the most basic settings are populated by default, but users can also add additional customization including:

- adding grouping variables
- adding filter variables
- defining which rows should be included in the analyses using the Analysis Flag options
- defining the baseline measurement using the Baseline options

Common uses of these customizations include adding grouping by treatment arm and filtering by site, race and sex as shown below.

![image](https://user-images.githubusercontent.com/3680095/51504442-d9a03a80-1d95-11e9-8bd0-da48b1c503e6.png)
