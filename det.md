det - Matrix determinant

`float det( float[][] $m )`

det() returns the determinant of matrix ***m***.

###Parameters:
> ***m*** - The matrix. It can be a single two-dimensional array or an array of two-dimensional arrays. It must be a square matrix.

###Return Value:
Determinant of ***m***. If ***m*** contains multiple matrices, the return value will be an array.

###Notes:
Currently, det() will only accept 2x2, 3x3, and 4x4 matrices.