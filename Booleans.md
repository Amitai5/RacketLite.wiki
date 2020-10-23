## Boolean Methods

### And
```Racket
(and expression expression expression ...) -> boolean
```
Evaluates to #true if all the expressions are #true. If any expression is #false, the and expression evaluates to #false (and the expressions to the right of that expression are not evaluated.)
If any of the expressions evaluate to a value other than #true or #false, and reports an error.

### Or
```Racket
(or expression expression expression ...) -> boolean
```
Evaluates to #true as soon as one of the expressions is #true (and the expressions to the right of that expression are not evaluated.) If all of the expressions are #false, the or expression evaluates to #false.
If any of the expressions evaluate to a value other than #true or #false, or reports an error.

### Not
```Racket
(not [boolean]) -> boolean
```
Negates a boolean value.
> `(not #false)`
> <br />
> #true
<br />

## Boolean Conversions

