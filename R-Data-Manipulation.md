# Data Manipulation in R
- Acessing elements : Selector, Index/Logical Index, Subsetting, Slicing&Dicing
- Modify elements
- **Recycling** : sequenced over in construction
- Operations / Transformations

- https://www.programiz.com/r-programming/vector
- http://www.statmethods.net/management/subset.html
- http://adv-r.had.co.nz/Subsetting.html
- https://rhandbook.wordpress.com/tag/slicing-and-dicing-of-data-frame/

## Vector
`v = 1:5`
> `[1] 1 2 3 4 5`

### accessing elements
`v[2]`:  2nd elt
> `[1] 2`

`v[ c(1,3) ]`: 1st a,d 3rd elements
> [1] 1 3

`v[(2:3)]` : [1] 2 3

### accessing named elements
```
names(v) = paste('e',1:5,sep="")
v['e4']
4
```

```
v = c(i=1, j=2)
v[1]  <=> v['j']
```

## Logical Indexing
`v>2`
> `[1] FALSE FALSE  TRUE  TRUE  TRUE`

`v[v>2]`
> `[1] 3 4 5`

`v[v %% 2 == 0]`
> `[1] 2 4`

`v[c(TRUE, FALSE)]`: **recycling** happens here
> `[1] 1 3 5`

## Indexing
`which(v>2)`
> `[1] 3 4 5`

`v[which(v>2)]`
> `[1] 3 4 5`

## remove elements
x = c(1,2,3)
x[-1] # remove first elt
[1] 2 3


## Operations
`1 + 1:5`
> `[1] 2 3 4 5 6`

vector multiplication
```
outer(1:5, 1:2)
     [,1] [,2]
[1,]    1    2
[2,]    2    4
[3,]    3    6
[4,]    4    8
[5,]    5   10
```

# Data Frame
data.frame(id=c(1,2,3,NA)
          ,char=c('a','b','c','d'))

subset()

A = array(1:3, c(2,4)) # recycle 1:3 3 times"