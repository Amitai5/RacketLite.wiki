### Absolute Value
```Racket
(abs [number]) -> number
```
Determines the absolute value of a real number.
> `(abs -12)`
> <br />
> 12
<br />

### ArcCosine
```Racket
(acos [number]) -> number
```
Computes the arccosine (inverse of cos) of a number.
> `(acos 0)`
> <br />
> 1.5707963267948966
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

### ArcSine
```Racket
(asin [number]) -> number
```
Computes the arcsine (inverse of sin) of a number.
> `(asin 0)`
> <br />
> 0
<br />

### ArcTangent
```Racket
(atan [number]) -> number
```
Computes the arctangent of the given number.
> `(atan 0)`
> <br />
> 0
<br />

### Ceiling
```Racket
(ceiling [number]) -> integer
```
Determines the closest integer (exact or inexact) above a real number. See round.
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
> -1.0
<br />

### Hyperbolic Cosine
```Racket
(cosh [number]) -> number
```
Computes the hyperbolic cosine of a number.
> `(cosh 10)`
> <br />
> 11013.232920103324
<br />

### Current Seconds
```Racket
(current-seconds) -> integer
```
Determines the current time in seconds elapsed (since a platform-specific starting date in the case of Racket-Lite, Janurary 1st, 1 AD at 12:00:00 AM).
> `(current-seconds)`
> <br />
> 63738984180
<br />

### Exponential
```Racket
(exp [number]) -> number
```
Determines e raised to a number.
> `(exp -2)`
> <br />
> 0.1353352832366127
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

### Floor
```Racket
(floor [number]) -> integer
```
Determines the closest integer (exact or inexact) below a real number. See round.
> `(floor 12.3)`
> <br />
> 12.0
<br />