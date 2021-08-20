- Data Pipelines and Security Vignette
    - Intro
        - Package "Validation" status (not yet validated, no warranty) and general fit-for-purpose principle for *validation*, cite [R validation hub white paper](https://www.pharmar.org/white-paper/)
        - Possible business use cases 
            + Exploratory analysis on clinical trial data after DBL
            + Periodical safety review based on data snapshots
            + Potentially linking to Rave *live* EDC data
        - Different use cases, workflows, method of deployment correspond to various type of data. Data backend and access vary across organizations. 
        - Disclaimers about **user** responsibilities. 
            + Users are ultimately responsible to *validate* the outputs for their specific purposes and decision making
            + Users should consult with their IT and QA on the secure way of importing (especially sensitive) data  to `safetyGraphics` (or any other Shiny tools).
    - Common Safety Graphics Workflows / Deployment
        - Use Hosted Test App - on shinyapps.io using sample data 
        - Use Charts Exported by the App - list some ways to use the exports 
        - Run App using process created in #427 - point and click to identify data and config
        - Run App Locally with RStudio - pass in your own data and config
        - Deploy App to Rstudio connect - And other server technology?
        - Others? 
    - Data Sources 
        - Data loading overview
        - Notes on specific data sources
            - data frames - pass them to safetyGraphicsApp()
            - Other flat files (SAS files, CSV, tab-delimited) - convert to data frame with {haven} then pass them to safetyGraphicsApp()
            - Database
                - DB snapshots - Talk about server configuration concerns/strategy. maybe link to some useful packages
                - Live DB connections - data is not reactive in the app, so this is probably not going to be supported in v2. We should say this.
    - Security/Validation/QC FAQ - answer any questions and link to useful documentation for R and Shiny. refer to the various workflows above as needed.

- FAQ
 
    + **Q**: Can I deploy `safetyGraphics` to shinyapps.io to explore trial data from my organization? 
        - **A**: No, we advise against loading non-authorized, private, or non-deidentified patient data outside of your organization's firewall. Consult with your IT and QA first. There is huge risk associated with confidentiality, IP, and patient privacy. Also refer to [ShinyApps.io Chapter 8 Security and Compliance](https://docs.rstudio.com/shinyapps.io/security-and-compliance.html). 
    + **Q**: Can I deploy `safetyGraphics` to an internal rsconnect server?
        - **A**: Yes - the easiest way to do this is likely to deploy a customized app using shiny modules. In general, you'll want to use wrap `safetyGraphicsServer()`, `safetyGraphicsUI()` and `app_startup()` in the context of `shiny_app` and then call rsconnect::deployApp(). The script below shows the app deployed at [https://jwildfire.shinyapps.io/safetyGraphics/](https://jwildfire.shinyapps.io/safetyGraphics/) using demo data.

```
library(safetyGraphics)
library(shiny)

domainData<-list(
    labs=safetyData::adam_adlbc, 
    aes=safetyData::adam_adae, 
    dm=safetyData::adam_adsl
)

config <- app_startup(
    domainData=domainData, 
    meta=safetyGraphics::meta, 
    autoMapping = TRUE, 
    filterDomain="dm" 
)

shinyApp(
    ui =  safetyGraphicsUI("sg",config$meta, config$domainData, config$mapping, config$standards),
    server = function(input,output,session){
        callModule(
            safetyGraphicsServer,
            "sg",
            config$meta, 
            config$mapping, 
            config$domainData, 
            config$charts, 
            config$filterDomain
        )
    }
)

```
    + **Q**: Is {safetyGraphics} validated? 
        - **A** see above, to be expanded
    + **Q**: How do I avoid R not choking on the huge volume of lab data? (from @AlbrechtDurer)
        - **A** <<Early draft response - needs updates!>> This is a very good question @AlbrechtDurer, and in my experience the answer is complex and varies for different use cases. Focusing on specific toxicities helps, but probably isn't enough in really big studies. In those cases, I think the most important thing is to design a good data pipeline that includes both a database backend (as opposed to loading all of your study data each time you initialize the app) and visualizations that summarize the data in a reasonable way (as opposed to just plotting every single data point in a scatter plot no matter what). Fortunately this is all doable in R, and improvements in this area are our radar for safetyGraphics after v2 goes live.

