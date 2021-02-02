## String Methods

### String Alphabetic
```Racket
(string-alphabetic? [string]) -> boolean
```
Determines whether all ’letters’ in the string are alphabetic.
> `(string-alphabetic? "123")`
> <br />
> #false
<br />

### String Append
```Racket
(string-append [string] [string] [string] ...) -> string
```
Concatenates the characters of several strings. 
> `(string-append "hello" " " "world" " " "good bye")`
> <br />
> "hello world good bye"
<br />

### String Contains
```Racket
(string-contains? [string] [string]) -> boolean
```
Determines whether the first string appears literally in the second one.
> `(string-contains? "at" "cat")`
> <br />
> #true
<br />

### String Copy
```Racket
(string-copy [string]) -> string
```
Copies a string.
> `(string-copy "hello")`
> <br />
> "hello"
<br />

### String Downcase
```Racket
(string-downcase [string]) -> string
```
Produces a string like the given one with all ’letters’ as lower case.
> `(string-copy "CaT")`
> <br />
> "cat"
<br />

### String Length
```Racket
(string-length [string]) → natural
```
Determines the length of a string.
> `(string-length "hello world")`
> <br />
> 11
<br />

### String Lower Case
```Racket
(string-lower-case? [string]) → boolean
```
Determines whether all ’letters’ in the string are lower case.
> `(string-lower-case? "hello world")`
> <br />
> #true
<br />

### String Numeric
```Racket
(string-numeric? [string]) → boolean
```
Determines whether all ’letters’ in the string are numeric.
> `(string-numeric? "123")`
> <br />
> #true
<br />

### String Upcase
```Racket
(string-upcase [string]) → string
```
Produces a string like the given one with all ’letters’ as upper case.
> `(string-upcase "cAt")`
> <br />
> "CAT"
<br />

### String Upper Case
```Racket
(string-upper-case? [string]) → boolean
```
Determines whether all ’letters’ in the string are upper case.
> `(string-upper-case? "HELLO WORLD")`
> <br />
> #true
<br />

### String Whitespace
```Racket
(string-whitespace? [string]) → boolean
```
Determines whether all ’letters’ in the string are white space.
> `(string-whitespace? " ")`
> <br />
> #true
<br />