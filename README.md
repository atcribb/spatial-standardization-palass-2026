# spatial-standardization-palass-2026

Activities for spatial standardization workshop at PalAss 2026 in Oxford, UK



Workshop scripts are located in \~/exercises. The core PBDB dataset for the exercises is located in \~/data. Additional data objects in case of internet or API connectivity issues are located in \~/data/api



Before the start of the workshop, please make sure you have R installed on your laptop and that it is the latest available version, as well as an IDE of your choice - we recommend RStudio. Please make sure your IDE is also the latest version



Next, clone or download this repository. Then in R or your IDE, please use the following command to install these packages from CRAN.



`install.packages(c("palaeoverse", "ggplot2", "rgplates", "maps", "rmacrostrat", "iNEXT", "vegan", "terra", "sf", "divvy", "remotes", "chronosphere", "smoothr")`



Please use the following command to install a further package from GitHub.



`library(remotes)`

`install\_github("PalaeoTom/divvyCompanion")`



Once all packages have been installed, please check that they all load successfully.



`library(palaeoverse)`

`library(ggplot2)`

`library(rgplates)`

`library(sf)`

`library(maps)`

`library(rmacrostrat)`

`library(divvy)`

`library(units)`

`library(terra)`

`library(vegan)`

`library(iNEXT)`

`library(divvyCompanion)`

`library(chronosphere)`

`library(smoothr)`



If any issues arise, then please contact one of the instructors when you arrive at the workshop to assist with installation and loading.

