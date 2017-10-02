http://dbarneche.github.io/2014-12-11-ufsc/lessons/01-intro_r/data-structures.html
https://www.programiz.com/r-programming/data-frame
https://www.slideshare.net/TomsJAragn/understanding-r-for-epidemiologists
https://www.slideshare.net/sohomg/r-programming-basic-advanced

https://www.slideshare.net/RsquaredIn/r-programming-variables-data-types

http://rpy.sourceforge.net/rpy2/doc-2.1/html/robjects.html
![rpy2](http://rpy.sourceforge.net/rpy2/doc-2.1/html/_images/inheritance-876c2bf435e28a346d2a41d55e6daa067cd284d9.png)

# R Objects (data structures)
[R Language Definition](https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Objects)

- `str(object)`: object **str**ucture summary
- `dput(object)`: Writes an ASCII text representation of an R object
-  `typeof(object)`: R internal object "type". ~storage.mode()
   - `mode(object)`: object "type" in the sense of Becker, Chambers & Wilks (1988))
   - `storage.mode`: storage mode of an object  in the sense of Becker et al. (1988). (often same than mode)
- `class(object)`: R is object oriented, everything is an object. class() returns the names of the classes from which the object inherits.
- `View(object)` : opens object viewer
- `edit(object)` : opens object editor (<=> data.entry(obj))

* [Data Structures in R](http://venus.ifca.unican.es/Rintro/dataStruct.html)
![Data structures](https://github.com/gizotso/R/blob/master/wiki/img/RdataStructures.png?raw=true)
https://www.pinterest.fr/pin/540713498989659750/


* [Programming with R - Data Types and Structures](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)
* http://www.statmethods.net/input/datatypes.html  
* [Advanced R by Hadley Wickham - Data Structures](http://adv-r.had.co.nz/Data-structures.html)
* https://ramnathv.github.io/pycon2014-r/learn/structures.html
* http://fr.slideshare.net/TomsJAragn/understanding-r-for-epidemiologists
* http://stats.stackexchange.com/questions/3212/mode-class-and-type-of-r-objects

# Vectors
**Vector**: 1-D array storing data elements of **same mode** (numeric, complex, logical, character or raw).
Single number 33 or strings "toto" are still vectors of length 1. There are no more basic types in R which explains we call them atomic vectors.

R has 6 basic ('**atomic**') vector types :

| typeof    | mode      | storage.mode |
|-----------|-----------|--------------|
| logical   | logical   | logical      |
| integer   | numeric   | integer      |
| double    | numeric   | double       |
| complex   | complex   | complex      |
| character | character | character    |
| raw       | raw       | raw          |



```splus
v = 28.4   # mode(v) = [1] "numeric", typeof(v) = [1] "double"
i = 4L     # typeof(i) = [1] "integer"
s = "abc"  # mode(s) = [1] "character"
b = TRUE   # mode(b) = [1] "logical"

v = c(1, 2, 3)
##  [1] 1 2 3
length(v)
## [1] 3

names(v) = c('v1','v2','v3')
> v
v1 v2 v3
 1  2  3
```

Constructors
```R
v = character(4) ##[1] "" "" "" ""
v = logical(2)    ##[1] FALSE FALSE

v = numeric(3)
v = vector(mode="numeric", 3)
v = vector("numeric", 3)
#  [1] 0 0 0

i = 1:3 #typeof(i): integer
#  [1] 1 2 3

rep(1, 5)
#  [1] 1 1 1 1 1

seq(1, 5, .5)
#   [1] 1.0 1.5 2.0 2.5 3.0 3.5 4.0 4.5 5.0
```

```
ip = installed.packages()[,c(1,3:4)]
> colnames(ip)
[1] "Package"  "Version"  "Priority"

> attributes(ip)$dim
[1] 150   3

> attributes(ip)$dimnames
[[1]]
  [1] "acepack"       "assertthat"    "backports"     "base64enc"     "BH"            "bindr"         "bindrcpp"     
  ...
  [148] "tools"         "translations"  "utils"        

[[2]]
[1] "Package"  "Version"  "Priority"

# removing row names
rownames(ip) = NULL
```


|                                             | numeric                  | Integer            | character                  | Logical                   | Complex       |
|---------------------------------------------|------------------------  |--------------------|----------------------------|---------------------------|---------------|
|                                             | `x = 12`                 | `i = 4L`           | `s = 'dude'`               | `b = FALSE`               | `z = 3 + 2i`  |
| Values                                      | 2.1e23, 3.14             |                    |                            |                           | Re(z), Im(z)  |
| Constructor                                 | `numeric(1)`             | `integer(1)`       | `character(1)`             | `logical(1)`              | `complex(1)`  |
|                                             | [1] 0                    | [1] 0              | [1] ""                     | [1] FALSE                 | [1] 0+0i      |
| Type checking                               | `is.numeric()`           | `is.integer()`     | `is.character()`           | `is.logical()`            | `is.complex()`|
| `mode()`                                    | [1] "numeric"            | [1] "numeric"      | [1] "character"            | [1] "logical"             | [1] "complex" |
| Object Type : `typeof()` or `storage.mode()`| [1] "double"             | [1] "integer"      | [1] "character"            | [1] "logical"             |               |
| `class()`                                   | [1] "numeric"            | [1] "integer"      | [1] "character"            | [1] "logical"             | [1] "complex" |
| `length()`                                  | [1] 1                    | [1] 1              | [1] 1                      | [1] 1                     | [1] 1         |
| `nchar()`                                   | [1] 1                    | [1] 1              | [1] 4                      | [1] 5                     | [1] 4         |


## Special values
 Special values : `NA` (empty), `Inf` (infinite), `NULL`


## Vector Conversion
### to numeric
`as.numeric(expr)`

- `FALSE`-> 0
- `TRUE`-> 1
- `"3"`-> 3
- `"foo"`-> NA

implicit Conversion
- 5 + TRUE -> 6

### to integer: `as.integer(expr)`
- `3.14`-> 3

### to character: `as.character(expr)`
- `12` -> "12"                   
- `FALSE` -> "FALSE"           
- `NA` -> NA                   

**coercicion**
v <- c(1, 2, 3, 4, "Pi")
## [1] "1"  "2"  "3"  "4"  "Pi"

### to logical: `as.logical(expr)`
- `0` -> FALSE
- Numeric ≠ 0 -> TRUE
- `NA` -> NA                              
- `"FALSE", "F"` > FALSE     
- `"TRUE","T"` -> TRUE       
- Others strings -> NA     

### Vectore to Array:
adding a dimension attribute to a vector will change object's class to matrix.
```
v = c(1,2,3,4)
# set de la dim
dim(v) <- c(2,2)
> v
        [,1] [,2]
[1,]    1    3
[2,]    2    4

> class(v)
## [1] "matrix"
```

## Factor/Ordered (Vector)
Factors are special vectors to handle categorical data.
A factor includes values of associated categorical variable but also different levels allowed.
Ordered inherits from factor.

```R
factor(x, levels = sort(unique(x), na.last = TRUE)
        , labels = levels, exclude = NA, ordered = is.ordered(x))
```
- `class`: factor
- `typeof`: integer
- `mode`: numeric
- `levels()`: get levels attribute. <=> attributes(f)$levels

```R
gender <- factor(c("male", "female", "female", "male"))

## [1] male   female female male  
## Levels: female male
```

```R
of = ordered(4:1)
## [1] 4 3 2 1
## Levels: 1 < 2 < 3 < 4

class(of)
## [1] "ordered" "factor"
```

```R
attributes(gender)
## $levels
## [1] "female" "male"  
##
## $class
## [1] "factor"

levels(gender)
## [1] "female" "male"
```

```R
x = c(0, 1, 0, 1, 0)
# 0 -> Non, 1-> Oui

factor(x, levels=c(0,1), labels=c('Non','Oui') )
## [1] Non Oui Non Oui Non
## Levels: Non Oui
```

```R
factor(1:3)
factor(1:3, labels=c("A", "B", "C"))
## [1] A B C  Levels: A B C

factor(1:3, levels=1:5)
## [1] 1 2 3  Levels: 1 2 3 4 5

f = factor(c(2, 4), levels=2:5)
levels(f) ## [1] "2" "3" "4" "5"						  
as.numeric(f) #[1] 1 2
```

```R
f = factor(substring("hello", 1:5, 1:5), levels = letters)
## [1] h e l l o
## Levels: a b c d e f g h i j k l m n o p q r s t u v w x y z
as.integer(f)  
## [1]  8 5 12 1

factor(f) #<=> f[, drop = TRUE]
## [1] h e l l o
## Levels: e h l o
```

### Conversion
```splus
g = unclass(gender)
## [1] 2 1 1 2
## attr(,"levels")
## [1] "female" "male"

attributes(g) <- NULL
g
## [1] 2 1 1 2
```

- `as.character(gender)`: [1] "male"   "female" "female" "male"
- `as.numeric(gender)`: [1] 2 1 1 2

Conversion of numeric factor : preserving numeric value Tip:
```
as.numeric(factor(c(1,3)))
## [1] 1 2
as.numeric(as.character(factor(c(1,3))))
## [1] 1 3
```

# Arrays
Array: n-D Array storing data of  **same mode**. n>2, Class: array
Matrix: 2-D Array storing data of **same mode**. Class: matrix
Matrix are simply a Vector with a Dimension added to it. (But a vector is not a one-col or one-row matrix)


`matrix(data = NA, nrow = 1, ncol = 1, byrow = FALSE, dimnames = NULL)`

byrow=FALSE indicates that the matrix should be filled by columns (the default)

```
M = array(1:6, c(2,3))
M = matrix(1:6, ncol=3)
M = matrix(1:6, 2,3)
> M
        [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6

colnames(M) = paste("y", 1:3, sep="") # <=> c("y1","y2","y3")
rownames(M) = c("x1", "x2")
> M
    y1 y2 y3
x1  1  3  5
x2  2  4  6

> dimnames(M)
[[1]]
[1] "x1" "x2"

[[2]]
[1] "y1" "y2" "y3"
```

```splus
M = cbind(1:5, rnorm(5))
colnames(M) = c("i", "norm")
> M
     i        norm
[1,] 1 -2.10724485
[2,] 2  0.41537749
[3,] 3 -0.50847283
[4,] 4 -0.08884656
[5,] 5  0.29271269

M = diag(3)

M = diag(1:3)
> M
        [,1] [,2] [,3]
[1,]    1    0    0
[2,]    0    2    0
[3,]    0    0    3
```

## Conversion: Array to Vector
```splus
M = diag(3)
> as.vector(M)
[1] 1 0 0 0 1 0 0 0 1

# changing dimension
> dim(M)
[1] 3 3
dim(M) = NULL
> M
[1] 1 0 0 0 1 0 0 0 1
```

# Lists
**List**: ordered collection of objects of possibly different types. (elements of mixed data types - Heterogeneous data structure)
Lists are also referred to as *recursive vectors* as a list can contain other lists.


```splus
L = list('foo', c(1, 2))
> L
[[1]]
[1] "foo"

[[2]]
[1] 1 2
```

Constructor
```splus
L = list(txt = 'foo', val = c(1,2))
> L
$txt
[1] "foo"

$val
[1] 1 2
```

Accessing List elements

`L$txt` or `L[[1]]` : [1] "foo"

`L[1]`
> $txt <br>
[1] "foo"

## Conversion: List to Vector
`unlist()` : Returns a Vector (of same mode)

```splus
L = list(txt = 'foo', val = c(1,2))
> unlist(L)
txt  val1  val2
"foo"   "1"   "2"
```
## Conversion: List to Matrix
```splus
L = list(id=123, color='red')
> matrix(unlist(L), ncol=length(unlist(L)), nrow=1)
     [,1]  [,2]
[1,] "123" "red"
```

# Data Frames
*Data Frame*: 2D-Array where different columns can store data from **different mode**.
Data frame is a special List which elements are vectors of equal length.

* dim(df) = nrow() x ncol()
* ncol(df) = length(df)
* nrow(df)

```splus
df = data.frame( x = c(1, 2, 3)
                ,y = c(0, 10, NA)
               )
> df
  x  y
1 1  0
2 2 10
3 3 NA

#nb obs for col x
> length(df$x)
[1] 3
#nb NA for col y
> sum(is.na(df$y))
[1] 1
#nb not NA for col y
> sum(!is.na(df$y))
[1] 1

> table(df$y, useNA="always")
0   10   <NA>
1    1    1
```

sum(is.na(df$y)) [1] 1 #nb NA for col y
sum(!is.na(df$y)) [1] 1 #nb not NA for col y

# Conversion DataFrame to Vector
```splus
> as.matrix(df)
     x  y
[1,] 1  0
[2,] 2 10
[3,] 3 NA
```







# R objects and Classes
https://www.programiz.com/r-programming/object-class-introduction
http://docs.renjin.org/en/latest/library/moving-data-between-java-and-r-code.html
https://stackoverflow.com/questions/24052158/in-r-why-is-matrix-a-class-but-a-vector-is-not

`NULL`: NULL
`symbol`: a variable name
`pairlist`: a pairlist object (mainly internal)
`closure`: a function
`environment`: an environment
`promise`: an object used to implement lazy evaluation
`language`: an R language construct
`special`: an internal function that does not evaluate its arguments
`builtin`: an internal function that evaluates its arguments
`char`: a ‘scalar’ string object (internal only) ***
`logical`: a vector containing logical values
`integer`: a vector containing integer values
`double`: a vector containing real values
`complex`: a vector containing complex values
`character`: a vector containing character values
`...`: the special variable length argument ***
`any`: a special type that matches all types: there are no objects of this type
`expression`: an expression object
`list`: a list
`bytecode`: byte code (internal only) ***
`externalptr`: an external pointer object
`weakref`: a weak reference object
`raw`: a vector containing bytes
`S4`: an S4 object which is not a simple object



| ﻿                                   | Vector                       | Array / Matrix(2D)                    | List                       | Data Frame                                         |
|---------------------------------------|------------------------------|---------------------------------------|----------------------------|----------------------------------------------------|
|                                       | v = c(1, 2, 3)               | M = array(1:6, c(2,3))                | L = list('foo', c(1, 2))   | df = data.frame(x = c(1, 2, 3), y = c(0, 10, NA) ) |
| Type Checking                         | is.vector()                  | is.matrix(M), is.array(A)             | is.list()                  | is.data.frame()                                    |
| `class()`                             | [1] "numeric"                | [1] "matrix"                          | [1] "list"                 | [1] "data.frame"                                   |
| `mode()`                              | [1] "numeric"                | [1] "numeric"                         | [1] "list"                 | [1] "list"                                         |
| `typeof()`                            | [1] "double"                 | [1] "integer"                         | [1] "list"                 | [1] "list"                                         |
| `length()`                            | [1] 3                        | [1] 6                                 | [1] 2                      | [1] 2 #nb cols                                     |
| `nrow()`                              | NULL                         | [1] 2                                 | NULL                       | [1] 3 #nb rows                                     |
| `dim()`                               | NULL                         | [1] 2 3                               | NULL                       | [1] 3 2 # nrows, ncols                             |
| `dimnames()`                          | NULL                         | dimnames(M)                           | NULL                       |                                                    |
| `colnames(A)` ⇔ `dimnames(A)[[2]]`    | x                            | colnames(M) = paste("y", 1:3, sep="") | x                          | [1] "x" "y"                                        |
| `rownames(A)` ⇔ `dimnames(A)[[1]]`    | x                            | rownames(M) = c("x1","x2")            | x                          | [1] 1 2 3                                          |
| `names()` (unname() to remove names)  | names(v) = c('v1','v2','v3') |                                       | names(L) = c('txt', 'val') | names(df) = c('x','y')                             |
| `attributes()`: list object attributes| $names                       | $dim, $dimnames                       | $names                     | $names, $row.names, $class                         |
| Conversion                           | as.vector(M)                 | as.matrix(df)                         | as.list()                  | as.dataframe(M)                                    |
