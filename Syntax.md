### Interpreter Commands

```Racket
#help
```
Opens the Racket-Lite online help for functions supported by the language in the current version.
<br />
<br />

```Racket
#loadFile
```
Loads/Reads a Racket (*.rkt) file and interprets it.
<br />
<br />

```Racket
#clear
```
Clears the Racket-Lite window.
<br />
<br />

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

<hr />

### Local
```Racket
(local [definition-expression] [expression])
```
Groups related definitions for use in the following )_expression_. Each definition can be either define or define-struct.
When evaluating local, each definition is evaluated in order, and finally, the body expression is evaluated. Only the expressions within the local (including the right-hand-sides of the definitions and the expression) may refer to the names defined by the definitions. If a name defined in the local is the same as a top-level binding, the inner one “shadows” the outer one. That is, inside the local, any references to that name refer to the inner one.