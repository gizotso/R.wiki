[R Language Definition](https://cran.r-project.org/doc/manuals/r-release/R-lang.html#Objects)

`str(object)`: object structure summary
`dput(object)`: Writes an ASCII text representation of an R object
`View(object)` : opens object viewer
`edit(object)` : opens object editor

* [Data Structures in R](http://venus.ifca.unican.es/Rintro/dataStruct.html)
![Data structures](https://github.com/gizotso/R/blob/master/wiki/img/RdataStructures.png?raw=true)

* [Programming with R - Data Types and Structures](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)

* http://www.statmethods.net/input/datatypes.html  
* http://adv-r.had.co.nz/Data-structures.html
* https://ramnathv.github.io/pycon2014-r/learn/structures.html
* http://fr.slideshare.net/TomsJAragn/understanding-r-for-epidemiologists
* http://stats.stackexchange.com/questions/3212/mode-class-and-type-of-r-objects : `typeof()` gives the "type" of object from R's point of view, whilst `mode()` gives the "type" of object from the point of view of Becker, Chambers & Wilks (1988).


# Atomic vector
Most simple type of object in R is an **atomic vector** : 1D array storing data of same mode (numeric, complex, logical, character)
 (doubles, integer, character, logical, complex and raw)

|                                             | numeric                  | Integer            | character                  | Logical                   | Complex       |
|---------------------------------------------|------------------------  |--------------------|----------------------------|---------------------------|---------------|
|                                             | `x = 12`                 | `i = 4L`           | `s = 'dude'`               | `b = FALSE`               | `z = 3 + 2i`  |
| Values                                      | 2.1e23, 3.14             |                    |                            |                           | Re(z), Im(z)  |
| Constructor                                 | `numeric(1)`             | `integer(1)`       | `character(1)`             | `logical(1)`              | `complex(1)`  |
|                                             | [1] 0                    | [1] 0              | [1] ""                     | [1] FALSE                 | [1] 0+0i      |
| Type checking                               | `is.numeric()`           | `is.integer()`     | `is.character()`           | `is.logical()`            | `is.complex()`|
| `class()`                                   | [1] "numeric"            | [1] "integer"      | [1] "character"            | [1] "logical"             | [1] "complex" |
| `mode()`                                    | [1] "numeric"            | [1] "numeric"      | [1] "character"            | [1] "logical"             | [1] "complex" |
| Object Type : `typeof()` or `storage.mode()`| [1] "double"             | [1] "integer"      | [1] "character"            | [1] "logical"             |               |
| `length()`                                  | [1] 1                    | [1] 1              | [1] 1                      | [1] 1                     | [1] 1         |
| `nchar()`                                   | [1] 1                    | [1] 1              | [1] 4                      | [1] 5                     | [1] 4         |


|                                             | numeric                  | Integer            | character                  | Logical                   | Complex       |
|---------------------------------------------|------------------------  |--------------------|----------------------------|---------------------------|---------------|
| Conversion                                  | as.numeric(FALSE) >[1] 0 | as.integer(3)[1] 3 | as.character(12) >[1] "12" | as.logical(0)>[1] FALSE   |               |
|                                             | as.numeric(TRUE)  >[1] 1 |                    | 1 > "1"                    | as.logical(15) >[1] TRUE  |               |
|                                             | FALSE > 0                |                    | FALSE > "FALSE"            | as.logical(NA) > [1] NA   |               |
|                                             | TRUE > 1                 |                    | NA > NA                    | as.logical(NA)            |               |
|                                             | "3" > 3                  |                    |                            | 0 > FALSE                 |               |
|                                             | "foo" > NA               |                    |                            | Numeric≠0 > TRUE          |               |
|                                             | TRUE à1                  |                    |                            | "FALSE","F" > FALSE       |               |
|                                             | "3" à 3                  |                    |                            | "TRUE","T" > TRUE         |               |
|                                             | "foo" à NA               |                    |                            | Others strings > NA       |               |


## Conversion


# Matrix
Matrix: 2D array storing data of same mode
