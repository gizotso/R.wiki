# Selector, Indexing, Subset, Logical Index, Slicing, ...

## Vector
`v = 1:5`
> `[1] 1 2 3 4 5`

### accessing element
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
## Logical Indexing
`v>2`
> `[1] FALSE FALSE  TRUE  TRUE  TRUE`

`v[v>2]`
> `[1] 3 4 5`

`v[v %% 2 == 0]`
> `[1] 2 4`

`v[c(TRUE, FALSE)]`: recycling
> `[1] 1 3 5`

## Indexing
`which(v>2)`
> `[1] 3 4 5`

`v[which(v>2)]`
> `[1] 3 4 5`

# Data Frame
data.frame(id=c(1,2,3,NA)
          ,char=c('a','b','c','d'))

subset()