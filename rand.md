rand - Random number

`int rand( int min, int max)`

`int rand(void)`

rand() generates a pseudo-random number. If called without the optional ***min***, ***max*** parameter, rand() returns an integer between the minimum and maximum possible value for the integer type. If you want a random number between 5 and 15 (inclusive), for example, use rand(5, 15).

###Parameters:
> ***min*** - The lowest value to return. It can be a scalar or an array.

> ***max*** - The highest value to return. It can be a scalar or an array.