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

## Rpofile (.Rprofile / Rprofile.site)
$R_HOME/etc/Rprofile.site

```bat
## Linux
R_LIBS=~/R/library

## Windows
R_LIBS=C:/R/library
```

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

## .Renviron / Renviron.site

# Packages
## Package Management
```splus
# list installed packages
installed.packages()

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
https://www.rstudio.com/wp-content/uploads/2016/01/data-wrangling-french.pdf
https://www.rstudio.com/resources/cheatsheets/

https://shiny.rstudio.com/gallery/

http://tidyr.tidyverse.org/
stringr
lubridate

# Best packages
