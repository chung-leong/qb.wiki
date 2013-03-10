PHP+QB functions are typically compiled first as PHP functions (imported Pixel Bender kernels are the sole exception). Despite having the exact same syntax, PHP+QB really should be considered as its own separate programming language, however. _Semantically_, PHP+QB can differ quite substantially from regular PHP. The same expression can be one thing in the former and something else entirely in the latter:

There is strict typing in PHP+QB. Variables will never go from one type to another. In particular, integers are not automatically promoted to floating point when the value it holds exceeds the maximum. When an integer overflow occurs, the variable wraps around to its minimum possible value. For example, if $a has the value 255 and was declared as **uint8**, an increment operation would change the value to 0. 

Integer can be signed or unsigned in PHP+QB. The signedness of a variable changes the behavior of the bitwise shift operators. [Arithmetic shift](http://en.wikipedia.org/wiki/Arithmetic_shift) is performed on signed integers (like in PHP). [Logical shift](http://en.wikipedia.org/wiki/Logical_shift) is performed on unsigned integers.

String is not a primitive type in PHP+QB. When a string is passed to a PHP+QBfunction, it will be interpreted as a blob of one of the primitive types. The keyword “string” in QB type declaration means “an expandable array of uint8.” The expression $s[1] yields the ASCII value of the second character of $s. For example, if $s is “100”, the value of $s[1] is 48 (the codepoint of zero). In PHP, you would get 0 instead due to automatic type conversion.

In PHP+QB, division of one integer by another integer produces an integer. The expression 7 / 8 gives 0, for instance. In PHP, the same operation yields 0.875.

The % operator can be used on floating point numbers in QB. In PHP, you would need to call fmod().

In general, the design goal of QB is to follow the semantic of PHP as closely as possible. Where divergence occurs, it is always due to either strict typing or difference in array representation.