### String-Alphabetic
```Racket
(string-alphabetic? [string]) -> boolean
```
Determines whether all ’letters’ in the string are alphabetic.
> `(string-alphabetic? "123")`
> <br />
> #false
> `(string-alphabetic? "abc")`
> <br />
> #true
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

### String-Length
```Racket
(string-length [string]) → natural
```
Determines the length of a string.
> `(string-length "hello world")`
> <br />
> 11
<br />