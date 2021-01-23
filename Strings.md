### String-Alphabetic
```Racket
(string-alphabetic? [string]) -> boolean
```
Determines whether all ’letters’ in the string are alphabetic.
> `(string-alphabetic? "123")`
> <br />
> #false
<br />

### String-Append
```Racket
(string-append [string] [string] [string] ...) -> string
```
Concatenates the characters of several strings. 
> `(string-append "hello" " " "world" " " "good bye")`
> <br />
> "hello world good bye"
<br />

### String-Contains
```Racket
(string-contains [string] [string]) -> boolean
```
Determines whether the first string appears literally in the second one.
> `(string-contains "at" "cat")`
> <br />
> #true
<br />

### String-Copy
```Racket
(string-copy [string]) -> [string]
```
Copies a string.
> `(string-copy "hello")`
> <br />
> "hello"
<br />

### String-Downcase
```Racket
(string-downcase [string]) -> [string]
```
Produces a string like the given one with all ’letters’ as lower case.
> `(string-copy "CaT")`
> <br />
> "cat"
<br />

### String-Length
```Racket
(string-length [string]) → natural
```
Determines the length of a string.
> `(string-length "hello world")`
> <br />
> 11
<br />