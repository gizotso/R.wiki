[![R Project](https://www.r-project.org/Rlogo.png)

Starting R from cmd line (R bin folder added to the %PATH%): `R`, `Rgui`. 

# Getting Help
* [R documentation](https://www.rdocumentation.org/)
* [R Language Documentation](https://rdrr.io/r/)
* [R Open (Microsoft](https://mran.microsoft.com/packages/)
```
ls() : list objects in the search path
help.start() : start the help
history() :
q() : quit
?ls : display help on a function
help("*") : display help on arithmetic operator
help("bs", try.all.packages = TRUE)
getwd() : Get working directory
setwd("C:/data") : Set the working dir

apropos("topic") #names of all objects in the search list matching the regexp "topic")
str(a) # display the internal structure of an R object
```
# R Session
## R Workspace (R session image -> .RData / .rda)
```
load("T:\\SW Dev\\R project\\statsTeachR\\introR_21_1.0\\introR\\source\\labs\\.RData")      
save.image("c:\\users\\family\\Desktop\\wk_img.RData")
# <=> save(list=ls(all=TRUE), file="c:\\...\wk_img.RData")

save.image(file="~/Logiciels/R/test.rda")
load("~/Logiciels/R/test.rda")
```

## Working Dir
`getwd()` : Get Working Dir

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
