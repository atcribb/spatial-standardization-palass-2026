# spatial-standardization-palass-2026

Activities for spatial standardization workshop at PalAss 2026 in Oxford, UK.

## Repository contents

Workshop scripts are located in `exercises/`. The core PBDB dataset for the exercises is located in `data/`. Additional data objects in case of internet or API connectivity issues are located in `data/api/`.

## Before the workshop

Install the most recent stable version of R (currently R 4.6.2) from [CRAN](https://cran.r-project.org/). RStudio is an editor for R; it is optional, but recommended. Download the free RStudio Desktop from [Posit](https://posit.co/download/rstudio-desktop/). Install R before RStudio, and keep both up to date.

Download this repository onto your own machine (or make your own fork here on GitHub and clone your forked repository) and open the project folder. Ensure your working directory is set to the project folder with `setwd()` (and use `getwd()` to check your working directory). In RStudio, open the `.Rmd` files in `exercises/`. You can also run the full document from the R console with `rmarkdown::render("exercises/01-spatial-bias.Rmd")` (replace the filename for another exercise). If you are using an IDE, such as VSCode, please ensure you have the R extension installed and are familiar with how to run markdown files. These are R Markdown documents: they combine written instructions with R code chunks. Run a chunk with its green arrow (see your own software shortcuts for how to run chunks, or you can run it line-by-line like any other script). To run the whole document and create an output file, select **Knit** in RStudio. Follow the exercises in order and save your work in the repository folder.

## Install packages

Use the most recent versions of all packages. Even if these are packages you use frequently in your own research, we recommend updating your packages so that everyone has the same functionality across packages. The commands below install or update the CRAN packages and the workshop's GitHub package. Run them in the R console (not in a document's text). Package versions on CRAN can change; these commands install the latest available versions when run.

``` r
install.packages(c(
  "palaeoverse", "ggplot2", "rgplates", "maps", "rmacrostrat",
  "iNEXT", "vegan", "terra", "sf", "divvy", "remotes",
  "chronosphere", "smoothr", "units", "rmarkdown"
))
remotes::install_github("PalaeoTom/divvyCompanion", force=TRUE)
```

The workshop was prepared with current releases of these packages; exact versions are intentionally not pinned, so that installation gets the latest compatible releases. If R asks to update packages, choose **Update all**. Restart R after installation if prompted.

## Check your installation

Run these commands in the console. They should complete without errors:

``` r
library(palaeoverse)
library(ggplot2)
library(rgplates)
library(sf)
library(maps)
library(rmacrostrat)
library(divvy)
library(units)
library(terra)
library(vegan)
library(iNEXT)
library(divvyCompanion)
library(chronosphere)
library(smoothr)
<<<<<<< HEAD
=======
library(rmarkdown)
>>>>>>> 4414e281cb23c1ed74765225b0960e50a5614f49
```

Some spatial packages may take a while to install and may require system components on your computer. If installation or loading fails, copy the full error message and contact an instructor before the workshop. If an exercise needs an online service, check your internet connection; we will arrange fallback API data if necessary.

If any issues arise, then please contact one of the instructors when you arrive at the workshop to assist with installation and loading.
