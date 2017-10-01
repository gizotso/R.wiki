# Operators
-	+, -, *, /
-	^ : puissance. ex: 2^3
- factorial(): factorial function. factorial(4) > [1] 24
-	%%: modulo. 7%%3 > [1] 1
-	%/% : division entire. 7%/%3 > [1] 2
-	<, >, <=, >=, ==, !=
-	! x: NON logique
-	X & y : logical AND
-	X && y
-	X | y ; logical OR
-	X || y :
-	XOR(x, y) : Exclusive OR

- set operators (x, y, e) : 	vectors (of the same mode) containing a sequence of items (conceptually) with no duplicated values.
   - union(x, y)
   - intersect(x, y)
   - setdiff(x, y)
   - setequal(x, y): TRUE|FALSE are sets equals
   - is.element(e, x) <=> e %in% x

```R
x <- c(1:5)
y <- c(3:8)
union(x, y)
intersect(x, y)
setdiff(x, y)
setequal(x, y)
```

# Conditions


# loops

```
i = c(1:5)
for (k in i) print(k * 10)

```

```
for (k in 1:5){
	print(k)
}

for (value in c("My", "second", "for", "loop")) {
  print(value)
}

```

```
x=c(1:5,5:1)
y <- numeric(length(x))
for (i in 1:length(x)) if (x[i] %% 2) y[i] <- 0 else y[i] <- 1
 [1] 0 1 0 1 0 0 1 0 1 0 #  <=> y[x%%2 == 0] = 0; y[x%%2 != 0] = 1;

 ```

# Functions
x = c(1,2,3,0,10,10,5,4)
max(c(x,NA)) # [1] NA : if any **NA** in a vector, result returns NA
max(x, na.rm=TRUE)# [1] 10
# <=>
max(x[which(is.na(x)==FALSE)])

- lengh(x): nb of elements of x
- sum(x), prod(x)
   - prod(x^2), prod(1:10)
- min(x), max(x)
- range(x): c(min(x), max(x))
- **which**
   - which(x ==10): index of elements for which logical evaluation returns true
   - which(x>5)
   - which.max(x) : index of the maximum of x
   - which.min(x): index of the minimum of x
- **match**(x, table, nomatch = NA_integer_, incomparables = NULL)
   - x = 1:10; y = 7:20; match(x, y, nomatch = 0) = [1] 0 0 0 0 0 0 1 2 3 4
     intersect_x_y = y[match(x, y, nomatch = 0)]= [1]  7  8  9 10. # cf base function intersect(x,y)
   - `%in%` (match(x, table, nomatch = 0) > 0)
     1:5 %in% c(2,4) = [1] FALSE  TRUE FALSE  TRUE FALSE
- rank(x): x's elements Rank. >`[1] 2 3 4 1 7 7 6 5`

## Numeric Functions
- abs(x)
- sqrt(x)
- round(x, n): round x elements with n digits
   - round(c(pi, exp(1), 2.999), 2) = [1] 3.14 2.72 3.00
- log(x) => log(x, base=exp(1)): **ln** natural logarithm (has the number e (≈ 2.718) as its base.
- log10(x) => log(x, 10): common logarithm
- exp(x)


http://www.statmethods.net/management/functions.html

## Statistical Functions
- mean(x), median(x)
- var(x) | cov(x) : variance of x’s elts (calculated sur n-1)
if x is a matrix[data.frame, var-cov matrix is calculated
- cor(x): Correlation matrix if if x is a matrix[data.frame]
- var(x, y) | cov(x, y): Covariance btw x and y, or btw x cols and y cols for matrix|data.frames
- cor(x, y): Linear correlation btw x and y or correlation matrix for matrix|data.frames
- scale(x): centre et réduit les données. center = FALSE|TRUE, scale = FALSE|TRUE. x_reduced = (x-mean(x))/sd(x)
- cumsum(x), cumprod(x), cummin(x), cummax(x): cumulative functions
   - cumsum(x): vector which ith element is sum of element from x[1] to x[i]  x[1:i]
- pmin(x, y, ...), pmax(x, y, ...):  ‘parallel’ maxima (or minima) of the argument vectors. Vector which ith element is min resp max btw x[i], y[i], …
pmax(5:1, 3.14) = [1] 5.00 4.00 3.14 3.14 3.14

## Manipulation Functions
- sort(x): sort x elements in ascending order. for desc order : rev(sort(x)).
sort(c('red','blue','green')) = [1] "blue"  "green" "red"  
- rev(x): reverse order of x elements.
rev(1:3) = [1] 3 2 1
- unique(x): unique(c(1,3,4,5,1,NA)) = [1]  1  3  4  5 NA
- na.omit(x): remove NA from a vector resp entire rowsfor a matrix/data.frame if NA for one col
   - na.omit(c(1,2,3,NA))
   - na.omit(matrix(c(1:5, NA), 3,2))
- na.fail(x): returns an error message if x contains 1 or more NA
   - na.fail(c(1,2,NA)): Error in na.fail.default(c(1, 2, NA)) : missing values in object
- subset(x, ...): Subsetting Vectors, Matrices and Data Frames
   - subset(airquality, Temp > 80, select = c(Ozone, Temp))
   - subset(airquality, Day == 1, select = -Temp) #"-" to un-select a column

## samples
- sample(x, size, replace=FALSE): random samples and permutations. Takes a sample of the specified size from the elements of x with or without replacement.
   - set.seed(1); sample(1:6, 10, replace=TRUE) # Roll Die 10 times
   - sample(c(0,1), 100, replace = TRUE) # 100 Bernoulli trials
- rnorm: sample from normal distribution N(0,1)
   - rnorm(n)
   - rnorm(1, mean=280, sd=10)
- runif: uniform distribution
   - runif(n, min=0, max=1): runif(10) returns 10 uniform random numbers on [0, 1]
- choose(n, k): number of combinations of k elements from n elements. Combinaisons sans répétition/remise, ex: tirage simultané k cartes dans un jeu de n cartes.
[Combinatoire @Wikiversity](https://fr.wikiversity.org/wiki/Combinatoire)
- combn(x, m): generates all combinations of n elements, taken m at a time.
   - combn(1:4, 2)
   - choose(4,2) = 6 = factorial(n) / (factorial(k) * factorial(n-k))
- perm <- function(n, k) { factorial(n) / factorial(n-k)} # permutations avec répétition

Random data with R: http://www.math.csi.cuny.edu/Statistics/R/simpleR/stat007.html


# Programming Functions
rnorm2 <- function(n,mean,sd) { mean+sd*scale(rnorm(n)) }
