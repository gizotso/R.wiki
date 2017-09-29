# Expression
* class : expression
* mode : expression
* typeof : expression
* is.expression()

* http://adv-r.had.co.nz/Expressions.html

```R
x = 3; y = 2.5; z = 1
## expression(x/(y + exp(z)))
exp1 = expression(x / (y + exp(z)))
eval(exp1) ## [1] 0.5749019
```

```R
exp1 <- expression(x^2)
<=> parse(text = 'x^2')

eval(x) # 4 (with x = 2

# D() derivees partielles
D(exp1, "y") ## [1] 0
D(exp1, "x") ## 2 * x (class:call)

d_exp1_x = D(exp1, "x") #2 * x
eval(d_exp1_x) # 4

deparse(exp1) # deparse turns unevaluated expressions into character strings.
[1] "expression(x^2)"
```

## parse, deparse
```
foo = function(x) {
  cat('input arg is',deparse(substitute(x)), '=' , x)
}
a = 5
foo(a)
# input arg is a = 5
```

```
deparse(substitute(x)) ## [1] "x"
myplot <- function(x, y) {
    plot(x, y, xlab = deparse(substitute(x)), ylab = deparse(substitute(y)))
}
a = 1:10; b=rnorm(10)
myplot(a,b) ## labels on the lpot will be "a" and "b"
```

```
data <- data.frame(resp = rnorm(10), expl = rep(c("A", "B"), 5))
chaine <- "lm(resp ~ expl, data = data)"

# parse retourne l'expression, non évaluée
express <- parse(text = chaine)
express
#expression(lm(resp ~ expl, data = data))

# eval évalue une expression (ici retourne le linear model de resp ~ exp1)
eval(express)

# Call:
#   lm(formula = resp ~ expl, data = Data)
# 
# Coefficients:
#   (Intercept)        explB  
# -0.3551       0.7100  

 # deparse: contraire de parse...
deparse(express)
"expression(lm(resp ~ expl, data = Data))"
 

# substitute: substitue les éléments d'une expression par leur valeur
expr <- substitute(paste("lm(", v1, "~", v2, ", data =", v3, ")")
                   ,list(v1 = "resp", v2 = "expl", v3 = "Data"))
expr ##class: call
# paste("lm(", "resp", "~", "expl", ", data =", "data", ")")  


chaine <- eval(expr)
chaine
# [1] "lm( resp ~ expl , data = data )"


expr_chaine <- parse(text = chaine)
expr_chaine
#expression(lm(resp ~ expl, data = Data))

eval(expr_chaine)

# Call:
#   lm(formula = resp ~ expl, data = Data)
# 
# Coefficients:
#   (Intercept)        explB  
# -0.3551       0.7100  
```

# Formulae

class(y~x)
* class : formula
* mode : call
* typeof : language
* is.call()

```
class(y~x)
[1] "formula"

f = y ~ x1 + x2
class(f)  #[1] "formula"
mode(f)   #[1] "call"
typeof(f) #[1] "language"
```
