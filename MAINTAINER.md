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

#### Update the headlines and commentary providing insights about the data

Note: These instructions assume that you are the subject matter expert for this data and that you are prepared to produce insightful headlines and commentary based on the data. If there is another person who would be more appropriate for the task, ask them to complete these steps instead.

  - The previous step produced a file "catalog.xlsx" which includes a record for the region and each county and community for which an Insights tile should be produced.
  - Open the "catalog.xlsx" file in your spreadsheet software.
  - For each geography (record) in the table, study the corresponding chart that was produced by the notebook in the previous step (you can look at either the SVG chart or the Excel chart) and note any interesting patterns, trends, etc. Add a succint headline for the record in the "Headline" column that expresses the key takeaway for that geography. Then write some brief commentary in the "Commentary" column that elaborates on the takeaway.
  - Save your changes and close your spreadsheet software.

#### Update the presentation package metadata

  - Open "presentation.package.yaml" in your text editor.
  - Review the contents of the file.  Make any necessary revisions. Revisions are rarely required.
  - Save your changes (if necessary) and close your text editor

### Step 3: Update tileset package

Use `morpc.insights.assemble_tileset()` (included in [morpc-py](https://github.com/morpc/morpc-py)) to produce the following files:
    - tileset.package.yaml - The machine-readable specification for the tileset 
    - README.md	- The human-readable summary of the Tileset

Review both files.  Both files should be produced entirely from existing metadata. No revisions should be required.  If revisions are required, make changes to upstream metadata (typically presentation.package.yaml or data.package.yaml).

### Step 4: Push changes to github

Commit your changes in Git and push the branch to GitHub.  Initiate a pull request to merge the branch into main.

### Step 5: Initiate Insights platform update

Notify MORPC Data & Mapping leadership via email to [dataandmaps@morpc.org](mailto:dataandmaps@morpc.org) that updates are ready for review and publishing. Provide a link to the pull request in GitHub.
