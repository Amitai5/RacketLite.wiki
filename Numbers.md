# Number Attributes

### Rational
A rational number is any number that can be expressed as the quotient or fraction of two integers. For example, 12, 2.75, and 1/9 are all rational numbers, while √2, √-1, e, and π are not.
```Racket
(rational? 1.234) -> #true
```
<br />

### Irrational
An irrational number is any number that cannot be expressed as the quotient or fraction of two integers. For example, √2, √-1, e, and π are all irrational numbers, while 12, 1.75, and 1/11 are not.
```Racket
(rational? pi) -> #false
```
<br />

### Integer
An integer is a rational number that can be written without a fractional component. For example, 21, 4, 0, and -2048 are integers, while 9.75, π, and √2 are not.
```Racket
(integer? 1.234) -> #false
```
<br />

### Natural
A natural is a positive integer not including zero, more commonly referred to as the counting numbers. For example, 21, 4, 1, and 2048 are all naturals, while 0, -1, 9.75, π, and √2 are not.
```Racket
(natural? 1) -> #true
```
<br />

### Exact
An exact number is any number that is derived without any assumption or estimation. For example, a number derived from the function sine would not produce an exact number where a number derived from the function add would.
```Racket
(exact? -20) -> #true
```
<br />

### Inexact
An inexact number is any number that is derived with rounding or truncation. For example, a number derived from the function cosine would produce an inexact number where a number derived from the function add would not.
```Racket
(exact? #i3.14159) -> #false
```
<br />

# Number Methods

### Absolute Value
```Racket
(abs [number]) -> number
```
Determines the absolute value of a number.
> `(abs -12)`
> <br />
> 12
<br />

### Add
```Racket
(+ [number] [number] [number] ...) -> number
```
Adds up all numbers.
> `(+ 1 2 3)`
> <br />
> 6
<br />

### Add One
```Racket
(add1 [number]) -> number
```
Increments the given number by one.
> `(add1 2)`
> <br />
> 3
<br />

### ArcCosine
```Racket
(acos [number]) -> number
```
Computes the arccosine (inverse of cos) of a number.
> `(acos 0)`
> <br />
> #i1.5707963267948966
<br />

### ArcSine
```Racket
(asin [number]) -> number
```
Computes the arcsine (inverse of sin) of a number.
> `(asin 0)`
> <br />
> #i0.0
<br />

### ArcTangent
```Racket
(atan [number]) -> number
```
Computes the arctangent of the given number.
> `(atan 0)`
> <br />
> #i0.0
<br />

### Ceiling
```Racket
(ceiling [number]) -> integer
```
Determines the closest integer (exact or inexact) above a number. See [round](https://github.com/Amitai5/RacketLite/wiki/Numbers#round).
> `(ceiling 12.3)`
> <br />
> 13.0
<br />

### Cosine
```Racket
(cos [number]) -> number
```
Computes the cosine of a number (radians).
> `(cos pi)`
> <br />
> #i-1.0
<br />

### Current Seconds
```Racket
(current-seconds) -> integer
```
Determines the current time in seconds elapsed (since a platform-specific starting date in the case of Racket-Lite: January 1st, 1 AD at 12:00:00 AM).
> `(current-seconds)`
> <br />
> 63738984180
<br />

### Divide
```Racket
(/ [number] [number] [number] ...) -> number
```
Divides the first by the second (and all following) number(s).
> `(/ 12 2 3)`
> <br />
> 2
<br />

### Equal
```Racket
(= [number] [number] [number] ...) -> boolean
```
Compares numbers for equality.
> `(= 2 3)`
> <br />
> #false
<br />

### Exponent
```Racket
(expt [number] [number]) -> number
```
Computes the power of the first to the second number.
> `(expt 16 1/2)`
> <br />
> 4
<br />

### Exponential
```Racket
(exp [number]) -> number
```
Determines e raised to a number.
> `(exp -2)`
> <br />
> #i0.1353352832366127
<br />

### Floor
```Racket
(floor [number]) -> integer
```
Determines the closest integer (exact or inexact) below a number. See [round](https://github.com/Amitai5/RacketLite/wiki/Numbers#round).
> `(floor 12.3)`
> <br />
> 12.0
<br />

### Greater Than
```Racket
(> [number] [number] [number] ...) -> boolean
```
Compares numbers for greater-than.
> `(> 3 2)`
> <br />
> #true
<br />

### Greater Than or Equal
```Racket
(>= [number] [number] [number] ...) -> boolean
```
Compares numbers for greater-than or equality.
> `(>= 3 2)`
> <br />
> #true
<br />

### Greatest Common Divisor
```Racket
(gcd [integer] [integer] [integer] ...) -> integer
```
Determines the greatest common divisor of two integers (exact or inexact).
> `(gcd 6 12 8)`
> <br />
> 2
<br />

### Hyperbolic Cosine
```Racket
(cosh [number]) -> number
```
Computes the hyperbolic cosine of a number.
> `(cosh 10)`
> <br />
> #i11013.232920103324
<br />

### Hyperbolic Sine
```Racket
(sinh [number]) -> number
```
Computes the hyperbolic sine of a number.
> `(sinh 10)`
> <br />
> #i11013.232874703393
<br />

### Is Even
```Racket
(even? [integer]) -> boolean
```
Determines if some integer (exact or inexact) is even or not.
> `(even? 2)`
> <br />
> #true
<br />

### Is Exact
```Racket
(exact? [number]) -> boolean
```
Determines whether some number is exact.
> `(exact? #i12.87)`
> <br />
> #false
<br />

### Is Integer
```Racket
(integer? [any]) -> boolean
```
Determines whether some value is an integer (exact or inexact).
> `(integer? "hello world")`
> <br />
> #false
<br />

### Is Natural
```Racket
(natural? [any]) -> boolean
```
Determines whether some value is a natural (exact or inexact).
> `(natural? -2)`
> <br />
> #false
<br />

### Is Negative
```Racket
(negative? [number]) -> boolean
```
Determines if some number is strictly smaller than zero.
> `(negative? -2)`
> <br />
> #true
<br />

### Is Number
```Racket
(number? [any]) -> boolean
```
Determines whether some value is a number.
> `(number? "hello world")`
> <br />
> #false
<br />

### Is Odd
```Racket
(odd? [integer]) -> boolean
```
Determines if some integer (exact or inexact) is odd or not.
> `(odd? 2)`
> <br />
> #false
<br />

### Is Positive
```Racket
(positive? [number]) -> boolean
```
Determines if some number is strictly larger than zero.
> `(positive? -2)`
> <br />
> #false
<br />

### Is Rational
```Racket
(rational? [any]) -> boolean
```
Determines whether some value is a rational number.
> `(rational? #i3.141592653589793)`
> <br />
> #false
<br />

### Is Zero
```Racket
(zero? [number]) -> boolean
```
Determines if some number is zero or not.
> `(zero? 2)`
> <br />
> #false
<br />

### Less Than
```Racket
(< [number] [number] [number] ...) -> boolean
```
Compares numbers for less-than.
> `(< 2 2)`
> <br />
> #false
<br />

### Less Than Or Equal
```Racket
(<= [number] [number] [number] ...) -> boolean
```
Compares numbers for less-than or equality.
> `(<= 2 2)`
> <br />
> #true
<br />

### Least Common Multiple
```Racket
(lcm [integer] [integer] [integer] ...) -> integer
```
Determines the least common multiple of two integers (exact or inexact).
> `(lcm 6 12 8)`
> <br />
> 24
<br />

### Maximum
```Racket
(max [number] [number] [number] ...) -> number
```
Determines the largest number (AKA the maximum).
> `(max 36 25 16 9)`
> <br />
> 36
<br />

### Minimum
```Racket
(min [number] [number] [number] ...) -> number
```
Determines the smallest number (AKA the minimum).
> `(min 36 25 16 9)`
> <br />
> 9
<br />

### Modulo
```Racket
(modulo [integer] [integer]) -> integer
```
Finds the remainder of the division of the first number by the second.
> `(modulo 9 2)`
> <br />
> 1
<br />

### Multiply
```Racket
(* [number] [number] [number] ...) -> number
```
Multiplies all numbers.
> `(* 1 3 5)`
> <br />
> 15
<br />

### Natural Logarithm
```Racket
(log [number]) -> number
```
Determines the base-e logarithm of a number.
> `(log 12)`
> <br />
> #i2.4849066497880004
<br />

### Quotient
```Racket
(quotient [integer] [integer]) -> integer
```
Divides the first integer (also called dividend) by the second integer (also known as the divisor) to obtain the quotient.
> `(quotient 9 2)`
> <br />
> #4
<br />

### Random
```Racket
(random [natural]) -> natural
```
Generates a random natural number less than or equal to some given natural.
> `(random 42)`
> <br />
> 11
<br />

### Remainder
```Racket
(remainder [integer] [integer]) -> [integer]
```
Determines the remainder of dividing the first by the second integer (exact or inexact).
> `(remainder 9 2)`
> <br />
> 1
<br />

### Round
```Racket
(round [number]) -> [integer]
```
Rounds a number to an integer (rounds to even to break ties). See [floor](https://github.com/Amitai5/RacketLite/wiki/Numbers#floor) and [ceiling](https://github.com/Amitai5/RacketLite/wiki/Numbers#ceiling).
> `(round 12.3)`
> <br />
> 12.0
<br />

### Sign
```Racket
(sgn [number]) -> (union 1 or -1)
```
Determines the sign of a number.
> `(sgn -12)`
> <br />
> -1
<br />

### Sine
```Racket
(sin [number]) -> number
```
Computes the sine of a number (radians).
> `(sin pi)`
> <br />
> #i1.2246467991473532e-16
<br />

### Square
```Racket
(sqr [number]) -> number
```
Computes the square of a number.
> `(sqr 8)`
> <br />
> 64
<br />

### Square Root
```Racket
(sqrt [number]) -> number
```
Computes the square root of a number.
> `(sqrt 9)`
> <br />
> 3
<br />

### Subtract
```Racket
(- [number] [number] [number] ...) -> number
```
Subtracts the second (and following) number(s) from the first; negates the number if there is only one argument.
> `(- 5 3 1)`
> <br />
> 1
<br />

### Subtract One
```Racket
(sub1 [number]) -> number
```
Decrements the given number by one.
> `(sub1 2)`
> <br />
> 1
<br />

### Tangent
```Racket
(tan [number]) -> number
```
Computes the tangent of a number (radians).
> `(tan pi)`
> <br />
> #i-1.2246467991473532e-16
<br />

# Conversion Methods

### Exact To Inexact
```Racket
(exact->inexact [number]) -> number
```
Converts an exact number to an inexact one.
> `(exact->inexact 12)`
> <br />
> #i12.0
<br />

### Inexact To Exact
```Racket
(inexact->exact [number]) -> number
```
Approximates an inexact number by an exact one.
> `(exact->inexact #i12.0)`
> <br />
> 12.0
<br />

### Number To String
```Racket
(number->string [number]) -> string
```
Converts a number to a string.
> `(number->string 65)`
> <br />
> "65"
<br />