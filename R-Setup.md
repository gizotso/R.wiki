# R Setup

## Windows env variables
* R_HOME : R directory
* R_HOME_bin : where you find R executables (R.exe, Egui.exe,...) 
* R_LIBS (optional): custom directory for R packages
```bat
:: ------ SetEnv.bat ----- 
:: R setup (since R3.2 need to tweak to point correct version i386/x64)
set R_HOME=C:\Tools\R\R-3.2.5
IF "%PROCESSOR_ARCHITECTURE%"=="x86" (set R_HOME_bin=%R_HOME%\bin\i386) else (set R_HOME_bin=%R_HOME%\bin\x64)
set PATH=%R_HOME_bin%;%PATH%
```
```bat
:: Set en variables permanently for current user 
:: (need to restart Cmd to be effective: echo %R_HOME%)
setx R_HOME "C:\Tools\R\R-3.2.5"
setx R_HOME_bin %R_HOME%\bin\x64
setx R_LIBS "C:\Tools\R\RLibs-3.2.5"
```
## Environment Variables : .Renviron / Renviron.site
Setting environment variables (ignored if R invoked with --no-environ)
* Renviron.site : At startup, Lookup : 1.$R_ENVIRON, 2. if unset/empty, $R_HOME/etc/Renviron.site.
  Note : this config file does not exists on a factory-fresh install
* .Renviron :1. current dir, 2. user's home directory

```bat
## Linux
R_LIBS=~/R/library
## Windows
R_LIBS=C:/R/library
```

## Startup script : Rprofile (.Rprofile / Rprofile.site)
* Rprofile.site (ignored if R invoked with --no-site-file)
  Lookup : $R_PROFILE, if unset try $R_HOME/etc/Rprofile.site. This code is loaded into package base
* .Rprofile (ignored if R invoked with --no-init-file)
  Lookup : 1. current dir, 2. user's home directory and sources it into the user workspace.
   
`R> example(startup)` will provide Renviron and Rprofile examples

```splus
# set a site library
# .Library.site <- file.path(chartr("\\", "/", R.home()), "site-library")
# if R_LIBS env variable is not set
# Sys.setenv(R_LIBS = "T:/PortableApps/R/R_lib_32")
# add R_LIBS to library Path
.libPaths(Sys.getenv('R_LIBS'))

# alias qq to exit without asking for saving
qq <- function() { q("no") }
```

```splus
print(version)

print(.libPaths())
[1] "C:/Tools/R/RLibs-3.2.5"     "C:/Tools/R/R-3.2.5/library"
```


# Packages
## Package Management
```splus
# list installed packages : package, LibPath, Version, Priority, Depends, Imports, ...
installed.packages()

ip0 = as.data.frame(installed.packages())
# colnames(ip) to see all available columns

ip = as.data.frame(installed.packages()[,c(1,3:4)])
rownames(ip) <- NULL
# packages that comes with R
ip_default <- ip[!is.na(ip$Priority),1:3,drop=FALSE]
# ignoring packages that comes with R (priority = base/recommended/...)
ip <- ip[is.na(ip$Priority),1:2,drop=FALSE]
print(ip, row.names=FALSE)



# available packages : package, Version, Priority, Depends, Imports, ...
ap <- as.data.frame(available.packages())
ap["devtools",c("Version","Depends","Imports","Suggests")]
ap["Hmisc",]$Depends

my_package_list=c("devtools", "Hmisc", "reshape2")
my_package_list_depends = ap[my_package_list, c("Version","Depends","Imports","Suggests")]

ap <- available.packages()
ap["ggplot2","Depends"]

# open a window with package listing by library
library()
# Packages in library 'C:/Tools/R/R-3.2.5/library':
# ...
```


## Load a Pacakge
```splus
library(tools)

```

# References
## Setup
* https://csgillespie.github.io/efficientR/3-3-r-startup.html

* https://www.rstudio.com/wp-content/uploads/2016/01/data-wrangling-french.pdf
* https://www.rstudio.com/resources/cheatsheets/

* https://shiny.rstudio.com/gallery/

* R Language Documentation : https://rdrr.io/r/

* http://tidyr.tidyverse.org/
* stringr
* lubridate

# Best packages

- [x] devtools
- [x] reshape2
- [x] dplyr
- [x] gplots
- [x] ggplot2
- [x] tables
- [x] corrplot
- [x] Hmisc
- [x] ggExtra
- [x] ggExtra
- [x] ggExtra
- [x] ggExtra
- [x] ggExtra
- [x] lessR

