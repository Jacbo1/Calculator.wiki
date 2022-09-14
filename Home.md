# Basics
**;** can be put at the start of a line to comment it out and make it not run.  
**Variable names will overwrite existing keywords for constants or functions.**  
**Numbers can be input** as normal decimal numbers or in the form of `12.34E-3` which is the same as `12.34 * 10^-3`. **Binary** is accepted as `0b101` and **hexadecimal** is accepted as `0xABC123` and is case-insensitive.  
**Implied multiplication** groups terms. `2x` is the same as `2*x` and `1/2x` is the same as `1/(2*x)`. This does not apply to exponents where `2x^2` is equal to `2*x^2`.  
**Variables** can be assigned with `abc=123+456`. Variables can also be reassigned.  
**Each line** is a separate input. They can be an expression or a variable assignment to an expression/number.  
**Vectors** are entered as `<x,y,z>`. Expressions can be used inside them and almost all operations and functions work on both numbers and vectors.  
**Trigonometry functions** work in **degrees** instead of radians.
By default, numbers are rounded to 10 decimal places for the final answer and put into scientific notation if they have at least 6 0s after the decimal place (less than 0.000001) or greater than 1,000,000,000,000,000.
Assigning to a variable on the last line will cause the final answer to not be rounded and won't be displayed in scientific notation. The answer will be displayed up to 100 decimal places.

# Operators
* \+ addition
* \- subtraction
* \* multiplication
* / division
* ^ power
* % mod
* . dot product (for 2 vectors)
* x cross product (for 2 vectors)

# Constants
Constants are accurate to 50 decimal places
* e
* pi

# Functions
There are 2 types of functions: ones that require parentheses and ones that don't.  
* **sin** - Does not require parentheses. Works on numbers and vectors. `sin(45)`.
* **cos** - Does not require parentheses. Works on numbers and vectors. `cos(45)`.
* **tan** - Does not require parentheses. Works on numbers and vectors. `tan(45)`.  
* **asin** - Does not require parentheses. Works on numbers and vectors. `asin(0.5)`.
* **acos** - Does not require parentheses. Works on numbers and vectors. `acos(0.5)`.
* **atan** - Does not require parentheses. Works on numbers and vectors. `atan(0.5)`.
* **atan2(y, x)** - Takes 2 inputs (y, x) and returns the angle from the origin to this position. Requires parentheses. Works on numbers and vectors. `atan(25, -5)`.
* **deg** - Converts a value from radians to degrees, Does not require parentheses. Works on numbers and vectors. `deg(1.5)`.
* **rad** - Converts a value from degrees to radians, Does not require parentheses. Works on numbers and vectors. `rad(30)`.
* **round(number, digits?)** - Takes 1 or 2 inputs. With 1 input, it will round the number to the nearest integer. With 2 inputs, the second input is th enumber of decimal places to round to. Requires parentheses. `round(12.234, 2)` will round to 12.23.
* **floor** - Floors a value. `floor(1.5)` returns 1. `floor(-1.5)` returns -2. Does not require parentheses. Works on numbers and vectors.
* **ceil** - Gets the ceiling of a value. `ceil(1.5)` returns 2. `ceil(-1.5)` returns -1. Does not require parentheses. Works on numbers and vectors.
* **min(...)** - Takes any amount of inputs and returns the lowest number. When vectors are involved, it will return a vector with each component being the lowest number on its respective axis and numbers count towards all 3 axes. Requires parentheses. `min(1,2,3)` will return 1. `min(-5,<0,-6,3>,<1,2,-10>)` will return `<-5,-6,-10>`.
* **max(...)** - Takes any amount of inputs and returns the highest number. When vectors are involved, it will return a vector with each component being the highest number on its respective axis and numbers count towards all 3 axes. Requires parentheses. `max(1,2,3)` will return 3. `max(-5,<0,-6,3>,<1,2,-10>)` will return `<1,2,3>`.
* **clamp(x, min, max)** - Clamps the number or vector to within the min and max bounds. Essentially the same as `min(max(x, min), max)`. (Note that using a variable called `min` or `max` will replace the function with the variable.) Requires parentheses. Works on numbers and vectors.
* **log(base?, number)** - Gets the log of a value. Takes 1 or 2 inputs. If given 1 input, it will use base 10. Otherwise, the first number will be used as the base of the log. Requires parentheses. Works on numbers and vectors.
* **getx(vector)** - Gets the x component of a vector. Requires parentheses. Only works on vectors.
* **gety(vector)** - Gets the y component of a vector. Requires parentheses. Only works on vectors.
* **getz(vector)** - Gets the z component of a vector. Requires parentheses. Only works on vectors.
* **length(vector)** - Gets the length/magnitude of a vector. Requires parentheses. Only works on vectors.
* **norm(vector)** - Normalizes a vector turning it into a unit vector (retain direction but will have a length of 1). `norm(<0,0,0>)` returns `<0,0,0>`. Requires parentheses. Only works on vectors.
* **abs** - Gets the absolute value of a number or vector. Does not require parentheses. `abs(-1.5)` returns 1.5.
* **sign** - Gets an integer corresponding to the sign of a number or vector. Returns 0 if the number is 0, 1 if it is positive, and -1 if it is negative. If used on a vector, it will return the vector equivalent of using this on each component. `sign(-123)` returns -1. `sign(<123,0,-123>)` returns `<1,0,-1>`. Does not require parentheses.
* **sqrt** - Gets the square root of a number or vector. Does not require parentheses.
* **sigfig4** - Returns a number or vector using 4 significant figures.

## Binary
* **band(...)** - Performs bitwise AND on all inputs.
* **bor(...)** - Performs bitwise OR on all inputs.
* **bxor(...)** - Performs bitwise XOR on all inputs.
* **bnot(x, bits?)** - Performs bitwise NOT. If `bits` is not provided, it will essentially trim all leading 0s from the left and the result may have less bits than before.
* **bshift(x, shift)** - Shifts the bits left or right with left being positive `shift` and right being negative `shift`.

# Summation and product/pi notation
Summation and product notation have special features. The first input is a variable to use that will increment by 1 starting at the lower bound and ending at the upper bound inclusive. The expression will be calculated each time. After each iteration, `a(n)` (a0, a1, ...) will be stored to the **function's** variables (it will not modify the entire input's variables). Initial values can be defined before computing the summation by putting them on lines above it. These variables can be access within the summation's/product notation's expression using `a_expression` where `expression` should result in an integer (it will be cast to an integer which floors the value if positive and ceils the value if negative). For example if `expression` results in 1, the variable `a1` will be used. This works with any variable name but only `a` will be stored by the function.
* **sum(variable, lower bound, upper bound, expression)** - Computes a summation on the expression
* **prod(variable, lower bound, upper bound, expression)** - Computes product notation on the expression
**Examples**
```
a0=3
sum(n,1,5,n+a_(n-1))
```
This returns 50.
```
abc1=5
abc2=10
abc3=7
sum(n,1,3,abc_n)
```
This returns 22.

# Settings
The work output can be toggled off to give more space to write the input.  
Enabling "Only 1 instance" will make the program behave differently on launch. If it finds any other instances of the calculator running, it will close them and not open. If it doesn't find any other instances of the calculator running, it will open. This is useful for acting as a key bind.  
An AutoHotkey script like this can be used to override the calculator key on your keyboard if you have one:
```
#NoEnv
SendMode Input
SetWorkingDir %A_ScriptDir%

Launch_App2::
    run PathToCalculator\Calculator.exe
    return
```