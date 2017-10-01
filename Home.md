![R Project](https://www.r-project.org/Rlogo.png)

Starting R from cmd line (R bin folder added to the %PATH%): `R`, `Rgui`.

`q()` : quit. `q("no")` to quit without saving.

# Help !
* [R Project Getting Help page](https://www.r-project.org/help.html)
* [R documentation](https://www.rdocumentation.org/)
* [R Language Documentation](https://rdrr.io/r/)
* [R Open (Microsoft](https://mran.microsoft.com/packages/)

* `help.start()`: start the help (entry points to Manuals, Reference, Miscellaneous Material, ...)
* Package Documentation: `help(package = "datasets")`
* `demo()`: package demos "graphics", "colors". `demo(package = .packages(all.available = TRUE)` to list all demos available.
* **?** = `help()`: `?plot`, `help(plot)`, `help("plot")` display help on object.
   - `?*` help on arithmetic opertaor, `?NA`, `?log`, ...
   - `help("bs", try.all.packages = TRUE)`
   - `help("bs", package = "splines")`
   * `example()`: run example from an online help topic (that is valid entry in the online help. `?colnames` -> `example("colnames")`
* **??** = `help.search()`: search for help in all installed packages. `??xyplot`
   * use help.search("xyplot", rebuild = TRUE) to refresh help DB (useful when new packages have been installed)
* str(a) # display the internal structure of an R object
* `system.file()`: Finds the full file names of files in package
   * system.file("examples", package="shiny") [1] "T:/PortableApps/R/R_lib_32/shiny/examples"

## Help! : apropos(), find() to find object by (partial) name
`apropos()` and `find()` search objects in the loaded packages matching expression.


```R
apropos("GLM")` # objects with name containg GLM
[1] "glm"           "glm.control"   "glm.fit"       "predict.glm"  
[5] "residuals.glm" "summary.glm"

> apropos("^cor", ignore.case='TRUE') # objects beginning with cor
[1] "cor"      "cor.test"

# the R 1-2-letter things
apropos("^..?$")

# the R 8-and-more letter things
apropos("^.{8,}$")
table(nchar(apropos("^.{8,}$")))
```

`find()` returns packages where objects of a given name can be found
```R
find("plot")
[1] "package:graphics"

find("^plot", simple.words = FALSE)
[1] "package:stats"    "package:graphics"

cor <- 1:3
find("cor")
[1] ".GlobalEnv"    "package:stats"

find("cor", numeric = TRUE)                     # package position in search path (search())
find("cor", numeric = FALSE, mode = "function")  # [1] "package:stats"
rm(cor)
```

# R Session
## R Workspace (R session image -> .RData / .rda)

`ls()`: #list objects in the workspace / search path
```
name <- "Carmen"; n1 <- 10; n2 <- 100; m <- 0.5
ls(pat = "ˆm")
ls.str() # display details of in memory objects
> ls.str()
# m :  num 0.5
# name :  chr "Carmen"
lsf.str() # functions in memory

# rm(): remove an object
rm(a)
rm(a, b, c)
rm(list=ls()) # remove all workspace objects from memory
```

`history()`: R commands history


save & load workspace image
```
load("T:\\SW Dev\\R project\\statsTeachR\\introR_21_1.0\\introR\\source\\labs\\.RData")      
save.image("c:\\users\\family\\Desktop\\wk_img.RData")
# <=> save(list=ls(all=TRUE), file="c:\\...\wk_img.RData")

save.image(file="~/Logiciels/R/test.rda")
load("~/Logiciels/R/test.rda")
```

-https://en.wikibooks.org/wiki/R_Programming/Manage_your_workspace

## Working Dir
-`getwd()`: Get Working Dir
-`setwd("C:/data")`: Set the working dir


```
setwd("T:/SW Dev/R project/statsTeachR/introR_21_1.0")
source("lab1_code1.R")

#set working dir to user's home dir
path.expand("~") # ~ -> $HOME
setwd("~")
setwd("~/Desktop")
getwd()
## [1] "d:/urrutiaa/My Documents"

# Lists the content of the working directory
dir()
list.files()
```

## R datasets
- `data()` : list available datasets (pacakge datasets)
- `data(iris)` : load iris data

# R References
* [R : The R Project for Statistical Computing](https://www.r-project.org/)
* [CRAN : The Comprehensive R Archive Network](http://cran.r-project.org/)
   * CRAN Manual :http://cran.us.r-project.org/manuals.html
   * R-Intro : https://cran.r-project.org/doc/manuals/r-release/R-intro.html
* [Microsoft R Open : Enhanced R distribution (formerly known as RRO Revolution R Open from Revolution Analytics)](http://mran.revolutionanalytics.com/rro/)
   * https://mran.microsoft.com/

* [ R-bloggers](http://www.r-bloggers.com/)
* [ R programming Wikibook](https://en.wikibooks.org/wiki/R_Programming)
* [Cookbook for R](http://www.cookbook-r.com )
* [R Training basics](http://slow-data.com/r-training-basics/)
* [Learning R @wordpress](http://learnr.wordpress.com/)
* [Jonathan Baron'R Help page](http://search.r-project.org/)
* [R in action book](https://www.manning.com/books/r-in-action)
* [R for SAS and SPSS users](http://r4stats.com/books/free-version)
* [R you ready - videos links](https://ryouready.wordpress.com/r-videos/)

* https://www.rstudio.com/wp-content/uploads/2016/01/data-wrangling-french.pdf
* https://www.rstudio.com/resources/cheatsheets/
* https://shiny.rstudio.com/gallery/

# Stats with R
Data Mining / Statistics
* [Stat Teach R](http://statsteachr.org/)
* [Quick-R](http://www.statmethods.net/index.html)
* [R-Tutor An R Introduction to Statistics](http://www.r-tutor.com/)
* [HSAUR2: A Handbook of Statistical Analyses Using R @CRAN](http://cran.r-project.org/web/packages/HSAUR2/index.html)
* [Smith College - Mathematics and Statistics / SAS and R examples](http://www.math.smith.edu/~nhorton/)
