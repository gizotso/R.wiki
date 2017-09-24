* [R2HTML: HTML Exportation for R Objects](https://cran.r-project.org/web/packages/R2HTML/index.html)
* [htmlTable package: Advanced Tables for Markdown/HTML](https://cran.r-project.org/web/packages/htmlTable/vignettes/tables.html)
* [xtable package: Export Tables to LaTeX or HTML](https://cran.r-project.org/web/packages/xtable/index.html)
   * https://cran.r-project.org/web/packages/xtable/vignettes/xtableGallery.pdf
* knitr --> R markdown
   * http://yihui.name/knitr/demo/showcase/ 
   * http://yihui.name/knitr/ 
   * https://joshldavis.com/2014/04/12/beginners-tutorial-for-knitr/ 
   * http://kbroman.org/knitr_knutshell/pages/figs_tables.html
   * http://kbroman.org/knitr_knutshell/
* latex
   * http://www.r-statistics.com/2013/01/stargazer-package-for-beautiful-latex-tables-from-r-statistical-models-output/

# Freq Table
* table() | prop.table()
* gmodels::CrossTable
* http://stats.stackexchange.com/questions/13855/is-there-an-r-equivalent-of-sas-proc-freq

# Summary / Tables / Heatma
```splus
library(plyr)
smry <- ddply(dat, .(a, b), summarise, xmean=mean(x), ymean=mean(y), yvar=var(y))
```
* [Tables alongside Graphs](http://www.magesblog.com/2015/04/plotting-tables-alsongside-charts-in-r.html)
* [Introduction to Data Analysis and Graphical Presentation in Biostatistics book : prettyR:describe(), psych:describe(), lessR::SummaryStats()](https://books.google.fr/books?id=EkS9BAAAQBAJ&pg=PA62&lpg=PA62&dq=prettyR+package+describe+returns+table&source=bl&ots=-2U68qKWUB&sig=wTMS2LqPzviLp-EU7Wvaulef_es&hl=en&sa=X&ved=0CDUQ6AEwA2oVChMIr7bh452EyAIVC9YUCh0AaAGH#v=onepage&q=prettyR%20package%20describe%20returns%20table&f=false )

* Heatmap 
   * http://www.r-bloggers.com/visualizing-tables-with-plot-table/  
   * https://stat.ethz.ch/R-manual/R-patched/library/stats/html/heatmap.html 

* http://www.r-bloggers.com/proc-report-for-simple-statistics/  
* http://stackoverflow.com/questions/15849043/how-can-i-print-a-table-in-r-with-ascii-html-or-markdown-formating 
* http://rpubs.com/benmarwick/tables-rmarkdown
* https://sachsmc.github.io/knit-git-markr-guide/knitr/knit.htmls 
* http://www.r-bloggers.com/beautiful-table-outputs-in-r-part-2-rstats-sjplot/ 
* http://stackoverflow.com/questions/27114926/r-conditional-row-highlighting-in-html-table-created-using-xtable-or-kable 
* Stackoverflow 27114926

* htmlwidgets.org > DataTable, d3heatmap
* Pacakge ReporteRs (david gohel - use Java)

# Pivot Tables
* http://www.magesblog.com/2015/03/pivot-tables-with-r.html
* https://github.com/smartinsightsfromdata/rpivotTable 




