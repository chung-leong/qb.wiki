Arrays in PHP are sophisticated data containers. You can put anything into them. Elements can be referenced to by a text string or a number. Different elements could in fact be the same object. An array can even contain itself. Very complicated and useful structures can be built with PHP arrays. This power and flexibility are not cost-free, however. Performance and memory overhead could become unbearably high when working with elements numbered in the millions.

Arrays in PHP+QB are extremely simple by comparison. They are what’re commonly called C-arrays. Essentially, an array in PHP+QB is just a blob of memory. Its elements are simply stored one after another. You can only refer to them using a numeric index. Order of insertion also does not matter in PHP+QB, unlike in regular PHP. $array[0] will always come before $array[1] in a foreach loop in PHP+QB.

Arrays in PHP+QB can either be fixed in length or expandable. The dimensions of an array are declared in a function’s Doc Comment section. A declared length of ‘*’ means an array is expandable. When a dimension is omitted (e.g. float32[]), then it is determined by what is passed to the function in case of function parameters, or the dimension of the array initializer in case of local or static variables.

Expandable arrays will grow in size as you add elements to them. Currently they do not shrink automatically, however. To reduce the size of an expandable array, you have to use unset() or [[array_resize]]().

###Fixed Length Array###

The use of fixed-length arrays will generally result in better-performing code. Where possible, use them instead of variable-length arrays. The type declaration of an fixed-length array should resemble the following:

```php

/**
 * @engine qb
 * @local int32[4]  $array
 */

```

or for a class variable:

```php
/** @var int32[4] */
```