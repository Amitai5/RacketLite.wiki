### Define
```Racket
(define (name [variable] [variable] ...) [expression])
```
Defines a function named name. The expression is the body of the function. When the function is called, the values of the arguments are inserted into the body in place of the variables. The function returns the value of that new expression.
The function name’s cannot be the same as that of another function or variable.
<br />
```Racket
(define name [expression])
```
Defines a variable called name with the value of [expression]. The variable name’s cannot be the same as that of another function or variable, and the name itself must not appear in [expression].

<br />
<br />

### If
```Racket
(if [question-expression]
    [then-answer-expression]
    [else-answer-expression])
```
When the value of [question-expression] is #true, if evaluates and/or returns the [then-answer-expression]. 
When the the value of [question-expression] is #false, if evaluates and/or returns the [else-answer-expression].
If the [question-expression] is neither #true nor #false, if reports an error.