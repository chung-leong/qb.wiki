When you pass a GD image to a PHP+QB function, QB will convert the pixels to the format indicated by the parameter's type declaration. Color values can be represented by floating point numbers or integers. While using a floating point representation increases memory requirement fourfold, the ease of manipulation it offers generally makes it worthwhile.

##Floating Point Representations

The following type declarations are possible:

###float32[][][4]

This is the most common format. Each pixel is a four-element array of 32-bit floating point numbers, each of which represents ones of the four channels: red, green, blue, and alpha. The value of each channel varies between 0 and 1. A white pixel that is fully opaque is [1, 1, 1, 1], while a black pixel that is half transparent is [0, 0, 0, 0.5]. When changes are copied back into the original GD image upon return, QB will clamp all values to within the acceptable range: negative values become 0, while values greater than 1 become 1. 

Two initial dimensions are left undefined to accommodate incoming images of various sizes. The first dimension are the scanlines of the image. The expression `count($image)` therefore yields the height of the image. The second dimension are the pixels in a given scanline. The expresion `count($image[0])` yields the width of the image.

The intrinsic function [[sample_bilinear]] and [[sample_nearest]] can be used to obtain color values from non-integer, "off-the-grid" coordinates.

