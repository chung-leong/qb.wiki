array_push - Push one element onto the end of array

`uint32 array_push ( array &$array, mixed $value )`

array_push() adds an element to ***array***, increasing its length by one. ***array*** must be an expandable array. 

###Parameters:
> ***array*** - The array to add the value to.

> ***value*** - The value to add

###Return Value:
The new length of ***array***.

###Note:
array_push() currently only accepts a single value, unlike the function in regular PHP. This is simply an oversight. It will be corrected in the future.