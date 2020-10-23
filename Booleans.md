## Boolean Methods

### And
```Racket
(and expression expression expression ...) -> boolean
```
Evaluates to #true if all the expressions are #true. If any expression is #false, the and expression evaluates to #false (and the expressions to the right of that expression are not evaluated.)
If any of the expressions evaluate to a value other than #true or #false, and reports an error.
<br />
<br />

### Equal
```Racket
(boolean=? [boolean] [boolean]) -> boolean
```
Negates a boolean value.
> `(boolean=? #true #false)`
> <br />
> #false
<br />

### Is Boolean
```Racket
(boolean? [any]) -> boolean
```
Determines whether some value is a boolean.
> `(boolean? 42)`
> <br />
> #false
<br />

### Is False
```Racket
(false? [any]) -> boolean
```
Determines whether some value is a boolean.
> `(false? #true)`
> <br />
> #false
<br />

### Not
```Racket
(not [boolean]) -> boolean
```
Negates a boolean value.
> `(not #false)`
> <br />
> #true
<br />

### Or
```Racket
(or expression expression expression ...) -> boolean
```
Evaluates to #true as soon as one of the expressions is #true (and the expressions to the right of that expression are not evaluated.) If all of the expressions are #false, the or expression evaluates to #false.
If any of the expressions evaluate to a value other than #true or #false, or reports an error.
<br />

<br />

## Boolean Conversions

### Boolean To Integer
```Racket
(boolean->integer [boolean]) -> integer
```
Produces an integer for the given boolean.
> `(boolean->integer #true)`
> <br />
> 1
<br />

### Boolean To String
```Racket
(boolean->string [boolean]) -> string
```
Produces a string for the given boolean.
> `(boolean->string #true)`
> <br />
> "true"
<br />