# Packages
* https://mran.microsoft.com/package
* http://en.wikibooks.org/wiki/R_Programming/Packages
* https://www.r-bloggers.com/installing-r-packages/
* [Search Path for package (libPaths)](https://stat.ethz.ch/R-manual/R-devel/library/base/html/libPaths.html)
* default (3.1.0 - 2014 portableApps) : basen boot, class, cluster, codetools, compiler, datasets, foriegn, graphics, grDevices, grid, KernSmooth, lattice, MASS, Matrix, methods, mgcv, nlme, nnet, parallel, rpart, spatial, splines, stats, stats4, survival, tcltk, tools, utils

`library(help = splines)` : documentation on package 'splines'

## Repositories
Rgui : choose repositories (CRAN, CRAN extra by default)
setRepositories()

## R CRAN : The Comprehensive R Archive Network
* https://cran.r-project.org/
   * https://cran.rstudio.com (CRAN mirror)
   * [CRAN Mirrors](https://cran.r-project.org/mirrors.html)

CRAN mirrot can be selected in Rgui : "Choose Cran Mirror"
`chooseCRANmirror()`<br>
`chooseCRANmirror(graphics=FALSE)`

```
# set a CRAN mirror at startup
local({r <- getOption("repos")
       r["CRAN"] <- "http://cran.revolutionanalytics.com"
       options(repos=r)
      })
```


## Package Management
### Installed Packages (R libraries)
```splus
# list installed packages
installed.packages()

ip <- installed.packages(fields = c ("Package", "Version"))
ip[, c("Package", "Version")]
ip["graphics", c("Package", "Version")]


ip = as.data.frame(installed.packages())
# colnames(ip) to see all available columns
# package, LibPath, Version, Priority, Depends, Imports, ...

ip = as.data.frame(installed.packages()[,c(1,3:4)])
rownames(ip) <- NULL
# packages that comes with R
ip_default <- ip[!is.na(ip$Priority),1:3,drop=FALSE]
# ignoring packages that comes with R (priority = base/recommended/...)
ip <- ip[is.na(ip$Priority),1:2,drop=FALSE]
print(ip, row.names=FALSE)
```

```
# open a window with package listing by library (all packages available)
library()
library(lib.loc = .Library)
  # Packages in library 'C:/Tools/R/R-3.2.5/library':
  # ...

# listing of all available packages
dir(.libPaths())

search()
```

Package Version and Description (on installed packages)
```
packageVersion("tools")
packageDescription("stats")
packageDescription("stats", fields = c("Package", "Version"))
packageDescription("stats", fields = "Version")
packageDescription("stats", fields = "Version", drop = FALSE)
```

### Available Packages (CRAN mirrors)
```splus
# available packages : package, Version, Priority, Depends, Imports, ...
ap <- as.data.frame(available.packages())
ap["devtools",c("Version","Depends","Imports","Suggests")]
ap["Hmisc",]$Depends

my_package_list=c("devtools", "Hmisc", "reshape2")
my_package_list_depends = ap[my_package_list, c("Version","Depends","Imports","Suggests")]

ap <- available.packages()
ap["ggplot2","Depends"]

new.packages()
```



### Install a Packages
Install in a specific R library (usefull to keep separate default packages from additionnal and also when not having root access / Run as admin)
* set R_LIBS package to point to the desired location. This will be default location where packages will be installed.
* add this library to search path : `.libPaths(Sys.getenv('R_LIBS'))`. This can be done at R startup (.Renviron or .Rprofile in home dir).

Depending on install order, dependencies installed will change.
?? .libPaths() default search under R_LIBS + Install
   .libPaths( c( .libPaths(), "~/userLibrary") )
?? R_LIBS_USER, R_LIBS_SITE.

```splus
install.packages("ggplot2", lib=Sys.getenv('R_LIBS'))
library(ggplot2, lib.loc="/data/Rpackages/")

install.packages('knitr', dependencies = TRUE)

# specify CRAN mirror
install.packages('RMySQL', repos='http://cran.us.r-project.org')

install.packages("pmg", dependencies=TRUE)
# Windows users may also run the following scripts to install required libraries
source("http://www.math.csi.cuny.edu/pmg/installpmg.R")

install.packages(c("rj", "r.gd"), repos=http://download.walware.de/rj-1.1)

# http://rattle.togaware.com/
install.packages("rattle", repos="http://rattle.togaware.com", type="source")
```

* https://stackoverflow.com/questions/25017195/install-a-local-r-package-with-dependencies-from-cran-mirror
* https://stackoverflow.com/questions/4090169/elegant-way-to-check-for-missing-packages-and-install-them

### Install from source files
download.packages()

R CMD INSTALL /usr/local/R-pkg/package_1.0-2.tar.gz
R CMD INSTALL RJSONIO_0.2-3.tar.gz
R CMD INSTALL --build RJSONIO_0.2-3.tar.gz

install.packages(path_to_file, repos = NULL, type="source")

install.packages("RJSONIO", repos = "http://www.omegahat.org/R", type="source")
install.packages("http://cran.r-project.org/src/contrib/Archive/RNetLogo/RNetLogo_0.9-6.tar.gz", repo=NULL, type="source")

library(devtools)
install_github("twitter/AnomalyDetection")

https://stackoverflow.com/questions/1474081/how-do-i-install-an-r-package-from-source

### Updgrade R Package
`update.packages()` : updates all the packages installed with the newest version available in the repositories

```splus
update.packages(c("ggplot2", "reshape2", "dplyr"))`
update.packages(checkBuilt=TRUE, ask=FALSE)
```


### Remove a Package
`remove.packages()` : remove a package <br>
`uninstall.packages()` : uninstall

```splus
remove.packages()
remove.packages("survival", lib=Sys.getenv('R_LIBS'))

uninstall.packages(c("reshape", "plyr"))
```



### Upgrade R
InstallR package
https://cran.r-project.org/web/packages/installr/index.html
```splus
# installing/loading the package:
if(!require(installr)) {
  install.packages("installr")
  require(installr)
} #load / install+load installr
updater() # updates R
```

* http://stackoverflow.com/questions/1401904/painless-way-to-install-a-new-version-of-r-on-windows
* https://cran.r-project.org/bin/windows/base/rw-FAQ.html#What_0027s-the-best-way-to-upgrade_003f
* https://cran.r-project.org/contrib/extra/batchfiles/

## Load a Package
```splus
library(tools)
# attach(tools)

# if package is not in the Lib Search path
library("zoo", lib.loc="C:/Tools/R/RLibs")
```

```splus

require(splines) # package
detach(package:splines)

## or also
library(splines)
pkg <- "package:splines"
detach(pkg, character.only = TRUE)

library("stats4") # loads the package  "stats4"
library(h=stats4) # gives help for all functions
data(package=”stats4”) # gives the list of all available datasets

detach("package:pretty") #detache a package from the current environment

```

## obsolete packages
* https://rpubs.com/wch/275466
* https://support.rstudio.com/hc/en-us/articles/219949047-Installing-older-versions-of-packages
* https://stackoverflow.com/questions/25721884/how-should-i-deal-with-package-xxx-is-not-available-for-r-version-x-y-z-wa/25721890

* [CRAN FAQ : How can I get CRAN package binaries for outdated versions of R?](https://cran.r-project.org/doc/FAQ/R-FAQ.html)

```
local({r <- getOption("repos")
       r["CRAN"] <- "http://cran.r-project.org"
       options(repos=r)
})
```

## Create your own packages
* http://r-pkgs.had.co.nz/package.html
* https://cran.r-project.org/doc/contrib/Lemon-kickstart/kr_pack.html


# Best packages

- [x] devtools
   - stringr : Make it easier to work with strings. See also tm, tau, scraper, languageR
- [x] Hmisc (default)
- [x] reshape2
- [x] dplyr : A Grammar of Data Manipulation (next iteration of plyr, split-apply-combine paradigm for R)
- [x] gplots
- [x] [ggplot2](http://ggplot2.org/) : A plotting system for R, based on the grammar of graphics, which tries to take the good parts of base and lattice graphics and none of the bad parts.
- [x] ggExtra
- [x] playwith
- [x] gridExtra
- [x] prettyR : pretty descriptive Stats
- [x] psych
- [x] lessR
- [x] tables
- [x] xtable
- [x] xlsx
- [x] corrplot
- [x] psy
- [x] Epi
- [x] MASS
- [x] foreign
- [x] XLConnect
- [x] RCurl
- [x] htmlTable
- [x] knitr
- [x] rmarkdown
- [x] shiny
- [x] shinyjs
- [x] twitteR
- [x] wordcloud

* R markdown / R Notebook : formatR, caTools, rprojroot, rmarkdown
* plotly : D3.JS Charts and Maps for R
* used @ti : mvoutlier, Design, R.oo, tseries, plotrix
* [TidyVerse](http://tidyr.tidyverse.org/): ggplot2, dplyr, readr, tidyr, purr
* lubridate : Make Dealing with Dates a Little Easier
* datasets, AER, Ecdat
* [foreach](https://mran.microsoft.com/package/foreach/) : Provides Foreach Looping Construct for R
* XLConnect, xlsReadWrite, foreign, speedR, sas7bdat, SASxport, RODBC
* Epicalc, msm, alr3, car, Zelig, sfsmisc
* R.utils, caroline, memisc, gdata
* hints : hints(fit) # returns a list of function using lm objects.
* descr :  functions to describe weighted categorical variables and functions to facilitate the character encoding conversion of objects.
* Hmisc (Harrel Miscellaneaous): many functions useful for data analysis, high-level graphics, utility operations, functions for computing sample size and power, importing datasets, imputing missing values, advanced table making, variable clustering, character string manipulation, conversion of R objects to LaTeX code, and recoding variables
* [Top 100 R packages 2013](http://www.r-statistics.com/2013/06/top-100-r-packages-for-2013-jan-may/)
* [Quick list of useful packages](https://support.rstudio.com/hc/en-us/articles/201057987-Quick-list-of-useful-R-packages)



```
## devtools :dependencies stringi, magrittr, BH, mime, R6, stringr, brew, xml2, httr, curl, memoise, whisker, evaluate, digest, rstudioapi, jsonlite, roxygen2, rversions, git2r
## Hmisc : dependencies Formula, latticeExtra, acepack, gridExtra
## latticist : not anymore in R 3.2
## playwith : ## dependency cairoDevice, gWidgetsRGtk2, gWidgets, gridBase
## lessR : ## also installing the dependencies minqa, nloptr, RcppEigen, lme4, SparseM, MatrixModels, pbkrtest, quantreg, car, leaps, MBESS, sas7bdat, readxl, triangle
## rattle : ## RGtk2
## htmlTable : ## dependencies formatR, highr, markdown, yaml, knitr
## shiny : ## crayon, XML, httpuv, htmltools, Cairo, testthat
## Rmcdr :## dependencies zoo, sandwich, e1071, RcmdrMisc, tcltk2, abind
```

# Install my Packages
```
my_package_list=c("devtools", "Hmisc", "reshape2", "dplyr", "gplots", "ggplot2", "ggExtra", "playwith", "gridExtra", "prettyR", "psych", "lessR", "tables", "xtable", "xlsx", "corrplot", "psy", "Epi", "MASS", "foreign", "XLConnect", "RCurl", "htmlTable", "knitr", "rmarkdown", "shiny", "shinyjs", "twitteR", "wordcloud")
```

# R IDE
- R Studio : https://www.rstudio.com/
- R commander (Rcmdr package)
- Rattle/TogaWare : Rattle: A Graphical User Interface for Data Mining using R
   - http://rattle.togaware.com/
   - http://rattle.togaware.com/rattle-install-mswindows.html
   - Book : Data mining with Rattle and R
- Rexcel
- Plugin eclipse: StatET (walware)
   - `install.packages(c("rj", "rj.gd"), repos="http://download.walware.de/rj-1.1")`
   - For RJ 2.0 (StatET 3.4):
`install.packages(c("rj", "rj.gd"), repos="http://download.walware.de/rj-2.0")`


# Web interfaces for R / R Web Application
- [R Web Interfaces](https://cran.r-project.org/doc/FAQ/R-FAQ.html#R-Web-Interfaces)
- [Rook : a web server interface for R](http://cran.r-project.org/web/packages/Rook/index.html )
- [Rapache : Web Application Development with R and Apache](http://rapache.net/)
   - [Blog](http://www.r-bloggers.com/r-web-application-%E2%80%93-%E2%80%9Chello-world%E2%80%9D-using-rapache-7min-video-tutorial/)
   - http://www.r-statistics.com/2010/02/r-web-application-hello-world-using-rapache-7min-video-tutorial/
- https://www.opencpu.org/
- Rserve, R-node
- Shiny by Rstudio : a web application framework (based on node.js)
shinydata
   - http://www.r-bloggers.com/search/shiny
- ShinyApps
   - http://www.statstudio.net/free-tools/dists/
   - http://www.showmeshiny.com/



- R >Ipython notebook
   - http://stackoverflow.com/questions/18917069/r-is-there-something-like-ipython-notebook-for-r
   - http://www.r-bloggers.com/ipython-notebook-for-r-quickstart-for-ubuntu/
   - http://stackoverflow.com/questions/10294052/a-web-interface-to-an-r-program
