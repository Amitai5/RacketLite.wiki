### Interpreter Commands

```Racket
#help
```
Prints out all signatures for functions supported by the language in the current version. Used as a quick reference for syntax in Racket-Lite.

```Racket
#clear
```
Clears the Racket-Lite window.

<hr />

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
Defines a variable called name with the value of _expression_. The variable name’s cannot be the same as that of another function or variable, and the name itself must not appear in _expression_.

<hr />

### If
```Racket
(if [question-expression]
    [then-answer-expression]
    [else-answer-expression])
```
When the value of _question-expression_ is #true, if evaluates and/or returns the _then-answer-expression_. 
When the value of _question-expression_ is #false, if evaluates and/or returns the _else-answer-expression_.
If the _question-expression_ is neither #true nor #false, if reports an error.