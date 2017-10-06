# R i works best with vector processing, not loops !

R supports iteration through vectors, but not through nonvector sets. We have to use indirect (but still convenient) means of
accomplishing such looping. The lapply() function and the get() functions, for example, make this possible.

Loops in R are generally slow. iterators may be more efficient than loops. See this entry in the Revolution Computing Blogs
http://blog.revolution-computing.com/2009/07/counting-with-iterators.html
> moved to http://blog.revolutionanalytics.com/2009/07/counting-with-iterators.html


http://www.magesblog.com/2012/01/say-it-in-r-with-by-apply-and-friends.html
https://www.r-bloggers.com/how-to-go-parallel-in-r-basics-tips/
Performance, vetorized loops
•	http://www.r-bloggers.com/for-loops-and-how-to-avoid-them/
•	http://www.r-bloggers.com/the-performance-cost-of-a-for-loop-and-some-alternatives/
•	http://fr.slideshare.net/bytemining/taking-r-to-the-limit-high-performance-computing-in-r-part-1-parallelization-la-r-users-group-727
•	http://blog.revolutionanalytics.com/2010/11/loops-in-r.html
Using plyr : (next iteration of plyr is dplyr)
•	http://blog.revolutionanalytics.com/2009/12/why-use-plyr.html
•	http://stackoverflow.com/questions/28983292/is-the-apply-family-really-not-vectorized
•	http://stackoverflow.com/questions/2275896/is-rs-apply-family-more-than-syntactic-sugar

library(microbenchmark)


http://www.ats.ucla.edu/stat/r/modules/prob_dist.htm
