mt_rand - Better random value

`int mt_rand( int min, int max)`

`int mt_rand(void)`

Many random number generators of older libcs have dubious or unknown characteristics and are slow. By default, PHP uses the libc random number generator with the [[rand]]() function. The mt_rand() function is a drop-in replacement for this. It uses a random number generator with known characteristics using the [Mersenne Twister](http://www.math.sci.hiroshima-u.ac.jp/~m-mat/MT/emt.html), which will produce random numbers four times faster than what the average libc rand() provides.

If called without the optional min, max arguments mt_rand() returns a pseudo-random value the minimum and maximum possible value for the integer type. If you want a random number between 5 and 15 (inclusive), for example, use mt_rand(5, 15).

###Parameters:
> ***min*** - The lowest value to return. It can be a scalar or an array.

> ***max*** - The highest value to return. It can be a scalar or an array.

###Return Values:
A pseudo-random number between ***min*** and ***max*** when the two parameters are provided. When they are not, the range is determined by the type of the variable to which the return value is assigned. If $a = mt_rand() and $a is _uint8_, then the pseudo-number returned will be between 0 and 255. If the variable is _int32_ instead, the range becomes –2,147,483,648 to 2,147,483,647. If ***min*** or ***max*** is an array, then the return value is also an array, the size of which match the larger or ***min*** and ***max***.

###Notes:
Although the return type of mt_rand() is controlled by the context of how the return value is used, the size is not. If you assign mt_rand() to an array with four elements, all four will end up with the same value. The present behavior is considered counterintuitive and will be corrected in future versions of QB, so that you will get four different pseudo-numbers instead.