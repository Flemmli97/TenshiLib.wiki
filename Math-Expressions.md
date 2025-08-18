This mod contains a math parser able to parse and evaluate mathematical expressions.

Aside from common operators `=-*/%^` it also supports following functions:

| Name    | Description | Example |
| -------- | ------- | ------- |
sin|Sinus function. Note that x is in degrees unlike usually! | sin(x)
asin|Arcsinus function| asin(0x
cos|Cosinus function. Note that x is in degrees unlike usually!  | cos(x)
acos|Arccosinus function | acos(x)
tan|Tangens function | tan(x)
atan|Arctangens function | atan(x)
atan2|Arctangens function of 2 variables. Order is important| atan2(a, b)
abs|Absolute value | abs(3), abs(-3)
min|Minimum of two values | min(3, 5)
max|Maximum of two values | max(3, 5)
sqrt|Square root | sqrt(4)
ln|Natural logarithm | log(1)
random|Random floating value between first and second value | rand(1, 5)
random_integer|Random integer value between first and second value | randInt(1, 5)

## Conditionals

Boolean operations are also supported with the common logical operators (`!, ==, !=, <, <=, >, >=, &&, ||`).  
Internally boolean evaluations are represented as 1 for true and 0 for false so trying to evaluate e.g. `5 == 5` returns `1`.  
Because of that while expressions such as `!5` is technically valid (returns 0) the result might not seem clear on first glance so this is not recommended. You can go ahead and confuse yourself though ^^

You can run conditional expression using either the full ternary operator `condition ? then : else` or the single operator `condition ?: then`. Note that the single operator expands internally to `condition ? then : 0`!

Examples:  
* `5 == 5 ? 3 : -3 = 3`  
* `5 == 4 ? 3 : -3 = -3`  
* `5 == 5 ?: 3 = 3`  
* `5 == 4 ?: 3 = 0`