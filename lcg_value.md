lcg_value - Combined linear congruential generator

`float lcg_value()`

lcg_value() returns a pseudo-random number in the range of (0, 1). The function combines two CGs with periods of 2^31 - 85 and 2^31 - 249. The period of this function is equal to the product of both primes.

###Return Value:
A pseudo random float value in the range of (0, 1).

###Notes:
lcg_value() always returns a scalar presently. In future versions of QB, the function will return an array of different pseudo-random numbers when its return value is assigned to an array. Do not write code that relies on the present behavior, where the same pseudo-random number would be assigned to all array elements.