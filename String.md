QB is not designed for handling text. As such, there is no actual string type. While you may declare a variable to be "string," in reality it is just an array of uint8.

The following code shows the true nature of strings in QB:

```php
<?php

/**
  * @engine qb
  * @param string $s
  */
function test($s) {
  echo "$s " . count($s) . "\n";
}

test("Hello");

qb_compile();

test("Hello");

?>
```

Result:

```
Hello 1
Hello 5
```

When the test function runs as regular PHP, count($s) returns 1, because string in PHP is a scalar type. After the function has been compiled for QB, count($s) returns 5, as there are five bytes in "Hello".

QB never performs string-to-numeric conversion as the following example demonstrates:

```
<?php

/**
  * @engine qb
  * @param string $s
  */
function test($s) {
  $s += 5; 
  echo "$s\n";
}

qb_compile();

test("10000");

?>
```

Result:

```
65555
```

The += operator in this case just adds 5 to each ASCII value in the array. In regular PHP, the result would be 10005.

The string type identifier (and its scalar counterpart char) only affects the behavior of echo:

```
<?php

/**
  * @engine qb
  * @param string $s
  * @param uint8[]$a
  */
function test($s, $a) {
  echo "$s $a\n";
}

qb_compile();

test("Hello", "Hello");

?>
```

Result:

```
Hello [72, 101, 108, 108, 111]
```

If a parameter is declared to be an array of uint16 and a string is given, the byte array will be interpreted as an uint16 array:

```php
<?php

/**
  * @engine qb
  * @param uint8[]  $a1
  * @param uint16[] $a2
  */
function test($a1, $a2) {
  echo "$a1 $a2\n";
}

qb_compile();

test("Hello?", "Hello?");

?>
```

Result:

```
[72, 101, 108, 108, 111, 63] [25928, 27756, 16239]
```

A 16-bit integer takes up two bytes. A string with six bytes thus becomes an array with three uint16 elements. How the bytes are interpreted is platform dependent. x86 CPUs employ the little-endian scheme, where the first of the two bytes is the lower order byte. 'H' has the ASCII value 72 and 'e' has the value ASCII 101. The sequence "He" is therefore 72 + 101 * 256 = 25928. 

Conversion to the other primitive types work in the same manner. It's also possible to provide a string to a parameter that was declared as a multi-dimensional array, as long as the length of the string is compatible. As for example, if a parameter is declared to be float64[][8], the length of the string must be a multiple of 8 * sizeof(float64) = 64.

Where possible, the QB VM will reuse the bytes inside the string directly instead of creating a copy. This means passing even very large arrays to a PHP+QB function can be done efficiently. 

###Unicode String###

UTF-8 strings can be decoded to and from arrays of uint16 or uint32 using [[utf8_decode]] and [[utf8_encode]].