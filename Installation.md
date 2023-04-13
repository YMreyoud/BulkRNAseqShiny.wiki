# Installation

## 1. Install the package from github

This package has been tested using R version 4.2.2. This tool also requires instllation of R.utils, devtools, and BiocManager if not already installed.
``` r
  # Install devtools and BiocManager if not already installed
  install.packages(c('devtools','BiocManager', 'R.utils')
  devtools::install_version("Matrix", version = "1.5.3", force = TRUE) #Make sure Matrix version is 1.5.3 or newer!
  
  # Install BulkRNAseqShiny
  devtools::install_github("YMreyoud/BulkRNAseqShiny")
```

##  2. Launch package
To launch the interactive package, use one of the following commands:
``` r
  BulkRNAseqShiny::shinyBulk() #For Bulk-RNAseq analysis
  BulkRNAseqShiny::shinySC() #FOr single-cell RNAseq analysis
```
This will open an browser-based window for interactive use of the tool.
Note: you may need to click 'open in browser' at the top of the window if the window is gray.