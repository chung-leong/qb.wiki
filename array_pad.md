array_pad - Pad array to the specified length with a value

`array array_pad ( array $input, int32 $pad_size, mixed $pad_value )`

array_pad() returns a copy of ***input*** padded to size specified by ***pad_size*** with value ***pad_value***. If ***pad_size*** is positive then the array is padded on the right, if it's negative then on the left. If the absolute value of ***pad_size*** is less than or equal to the length of the input then no padding takes place.

### Parameters
> ***input*** - Initial array of values to pad.

> ***pad_size*** - New size of the array.

> ***pad_value*** - Value to pad if input is less than pad_size. It must be an array with correct number of elements if ***input*** is a multi-dimensional array.

### Return Value:
A copy of ***input*** padded to size specified by ***pad_size***.

### Version
1.0 and above.
