# MORPC Insights Tileset Package Maintainer's Guide - insights-pop

## Introduction

This document explains the procedures for updating the "insights-pop" tileset in the [MORPC Insights](https://morpc.org/insights) platform.  The update process should be completed any time new data is available for inclusion in the platform.  The tileset includes data from several upstream sources. If updates are expected from more than one source, it may be appropriate to defer updates to the tileset package until all upstream data is available. The upstream sources are listed below, along with their expected update cycles. The actual release dates may vary from cycle to cycle.

## Expected update cycles

This tileset includes data from the following sources.  The expected update cycle is indicated. The published schedule is linked (where applicable).

  - [Census intercensal estimates](https://www.census.gov/programs-surveys/popest/about/schedule.html) - Updated approximately every 10 years, a year or two following the decennial census.
  - [Census post-censal county estimates](https://www.census.gov/programs-surveys/popest/about/schedule.html) - Updated annually in March.
  - [Census post-censal city/village estimates](https://www.census.gov/programs-surveys/popest/about/schedule.html) - Updated annually in May.
  - MORPC county/city/village/township estimates - Updated annually in September
  - MORPC county projections - Updated every four years early in the Metropolitan Transportation Plan (MTP) update cycle.
  - MORPC city/village/township projections - Updated every four years later in the MTP update cycle.

## Update procedure

### Pre-requisites

  - Verify that updates to one or more of the input datasets has been captured in the upstream workflow.  The upstream workflows are:
    - Census intercensal estimates (county): [morpc-censuspep-standardize](https://github.com/morpc/morpc-censuspep-standardize)/morpc-censuspep-standardize-county-intercensal.ipynb
    - Census intercensal estimates (cities/villages): [morpc-censuspep-standardize](https://github.com/morpc/morpc-censuspep-standardize)/morpc-censuspep-standardize-subcounty-intercensal.ipynb
    - Census post-censal estimates (county): [morpc-censuspep-standardize](https://github.com/morpc/morpc-censuspep-standardize)/morpc-censuspep-standardize-county.ipynb
    - Census post-censal estimates (cities/villages): [morpc-censuspep-standardize](https://github.com/morpc/morpc-censuspep-standardize)/morpc-censuspep-standardize-subcounty.ipynb
    - MORPC county/city/village/township estimates: [morpc-popest](https://github.com/morpc/morpc-popest)
    - MORPC county projections: [morpc-projections-countypop](https://github.com/morpc/morpc-projections-countypop)
    - MORPC city/village/township projections 
  - Verify that the desired updates have been collected in the output of [morpc-pop-collect](https://github.com/morpc/morpc-pop-collect). If they have not, run that workflow to collect them.
  - Verify that you are working in a branch in your local copy of insights-popest.  This will ensure that you don't accidentally overwrite the already-published content before the new content is ready.

### Step 1: Update data package

  - Ensure that your local copy of morpc-pop-collect includes the desired updates (see above)
  - Run the insights-pop-temporal.ipynb notebook
  - Inspect the outputs (data table, SVG charts, Excel charts, metadata files) to make sure they include the updated value and that they look correct otherwise. Note that two outputs (catalog.xlsx, presentation.package.yaml) are essentially templates for the presentation package and will be finished in the next step.

### Step 2: Update presentation package

Note: These instructions assume that you are the subject matter expert for this data and that you are prepared to produce insightful headlines and commentary based on the data. If there is another person who would be more appropriate for the task, ask them to complete these steps instead.

  - Open the commentary spreadsheet, "./input-data/insights-pop-commentary.xlsx", in your spreadsheet software.
  - For each geography (record) in the table, study the corresponding chart that was produced by the notebook in the previous step (you can look at either the SVG chart or the Excel chart) and note any interesting patterns, trends, etc. Add a succint headline for the record in the "Headline" column that expresses the key takeaway for that geography. Then write some brief commentary in the "Commentary" column that elaborates on the takeaway.
  - Save your changes and close your spreadsheet software.
  - Run the insights-pop-temporal.ipynb notebook again. This will incorporate the updated commentary into the catalog ("./catalog.xlsx") and update the tileset package metadata.

### Step 3: Review metadata

The prior step automatically produced several files containing tileset metadata.  Review the files and make sure everything looks good. All of these files are constructed by the insights-pop-temporal.ipynb notebook. If revisions are required, make the necessary changes to the code in the notebook.

  - data.package.yaml - The machine-readable specification for the Insights Data Package
  - presentation.package.yaml - The machine-readable specification for the Insights Presentation Package
  - tileset.package.yaml - The machine-readable specification for the Insights Tileset Package
  - README.md	- The human-readable summary of the tileset
  - catalog.xlsx - This is an exerpt of the Insights master catalog. It will be merged into the master catalog as part of the Insights platform update process (see below)

### Step 4: Push changes to github

Commit your changes in Git and push the branch to GitHub.  Initiate a pull request to merge the branch into main.

### Step 5: Update ArcGIS Online dashboard

The following steps will update the interactive dashboard that users see when they click the target data product link from the Insights tiles.

  - Log in to ArcGIS Online
  - Locate the item page for hosted table "[morpc_insights_pop_temporal](https://morpc.maps.arcgis.com/home/item.html?id=2f1ae344b24f44398f09dccb61d45347)" (item ID 2f1ae344b24f44398f09dccb61d45347).  Make sure you DO NOT accidentally chose the item page for the associated CSV file (this has a different item ID).
  - Update the data for the hosted table.
    - Select the "Update from a file" option
    - Select the "Overwrite entire feature layer" option
    - Select the file "./output_data/morpc-insights-pop-temporal.csv" in your local "insights-pop" GitHub repository working directory
    - Verify that the update finishes successfully
  - [View the dashboard](https://www.arcgis.com/apps/dashboards/d1291225631545438293bdfcfffaef6b) as a user would see it (ideally in an incognito window).
  - Verify that the dashboard shows the latest data that you just added.  
    - If the new data is visible and the charts look correct, no further action is required.
    - If the new data is not visible or the charts do not look correct, continue with the remaining steps to edit the dashboard. This is common when there was a major update, such as when new population projections are released.
  - Locate the item page for the dashboard "[MORPC Insights - Historical and Forecasted Population](https://morpc.maps.arcgis.com/home/item.html?id=d1291225631545438293bdfcfffaef6b)" (item ID d1291225631545438293bdfcfffaef6b)
  - Edit the dashboard, making any changes needed to ensure that all data is visible and the charts look correct.
  - Save the changes to the dashboard
  - [View the dashboard](https://www.arcgis.com/apps/dashboards/d1291225631545438293bdfcfffaef6b) as a user would see it (ideally in an incognito window). Verify that everything still looks correct.

### Step 6: Initiate Insights platform update

As soon as possible after updating the dashboard, notify MORPC Data & Mapping leadership via email to [dataandmaps@morpc.org](mailto:dataandmaps@morpc.org) that updates are ready for review and publishing. Provide a link to the pull request in GitHub.

Data & Mapping leadership will review the final content.  If everything looks good, they will coordinate the updates for the Insights platform.  The following two things need to happen at approximately the same time:

  1. Your branch will be merged into the main branch in GitHub. This will make the new figures accessible to the Insights platform.
  2. The Insights master catalog will be updated in ArcGIS Online.  This will cause the platform to display the new headlines, commentary, and figures.
