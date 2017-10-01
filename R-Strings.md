# Strings : vector with mode character

## Concatenate
- `cat`: concatenate and print
- `paste` : concatenate vectors after converting to character

```
c('foo', 'bar')             ##[1] "foo" "bar"
paste('foo', 'bar')         ##[1] "foo bar"
paste0('foo', 'bar')        ##[1] "foobar"
paste('foo', 'bar', sep='') ##[1] "foobar"

paste("Today is", date())  ##[1] "Today is Wed Sep 13 20:40:11 2017"
```
```
paste('file',c(1:5), sep='_')
[1] "file_1" "file_2" "file_3" "file_4" "file_5"
```

```
# join a vector into a string
paste(letters, collapse='')
[1] "abcdefghijklmnopqrstuvwxyz"
```

```
x = 1; y = 2
toString(c(x,y))
[1] "1, 2"
```

- cat : http://www.inside-r.org/r-doc/base/cat
```
iteration=  4
cat('iteration= ', i, '\n')
iteration=  4
```

```
wd=getwd()
cat("Current working dir: ", wd)
```

## Print
- `print`:
- `sprintf`: C-style formatting function
- `message`: same formatting that Error/Warning message

```
sprintf("Current working dir: %s", wd)
[1] "Current working dir: C:/Users/family/Documents"

cat(sprintf("Current working dir: %s\n", wd))
Current working dir: C:/Users/family/Documents

print(paste("Current working dir: ", wd))
[1] "Current working dir:  C:/Users/family/Documents
```

## Split
```
strsplit("foo, bar",", ") # returns a list

[[1]]
[1] "foo" "bar"
```
```
unlist(strsplit("foo, bar",", "))
[1] "foo" "bar"
```

## Substring
```
substring('hello world', 7, 11) # start pos, <end pos>
[1] "world"
```

```
substring('hello world',1, 1:3) # vectorial substring
[1] "h"   "he"  "hel"
```
## Substitutions
Substitutions : sub et gsub (global: all occurences)
```
s = 'un pour tous et tous pour un'
sub('un',1,s)
[1] "1 pour tous et tous pour un"
gsub('un',1,s)
[1] "1 pour tous et tous pour 1"
```

## String Translation
- http://www.inside-r.org/r-doc/base/chartr  
`toupper()`, `tolower()`
```
> chartr("abcd", "1234", 'a cat')
[1] "1 31t"
```

### Regular expressions
- http://www.regular-expressions.info/rlanguage.html  


# Quoting
- http://www.inside-r.org/r-doc/base/quote
