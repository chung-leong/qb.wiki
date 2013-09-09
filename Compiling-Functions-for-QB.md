A call to the qb_compile() no parameters converts all functions that have **@engine qb** in their Doc Comment section to PHP+QB functions. By default, only functions defined in the current file (i.e. the file containing the call to qb_compile) are compiled. To compile all functions without regard to their locations, pass the constant **QB_SCAN_ALL**.

Example:

```php
<?php

/**
 * sepia() - give an image a vintage photo look 
 *
 * @engine qb
 * @param image			$image
 * @param float32		$intensity
 *
 * @local float32[4][4]	$YIQMatrix
 * @local float32[4][4]	$inverseYIQ
 * @local float32[4]	$k
 */
function sepia(&$image, $intensity) {
	// convert from RGA to YIQ color space
	$YIQMatrix = array(
		array(0.299,  0.596,  0.212, 0.000),
		array(0.587, -0.275, -0.523, 0.000),
		array(0.114, -0.321,  0.311, 0.000),
		array(0.000,  0.000,  0.000, 1.000),
	);
	$image = mv_mult($YIQMatrix, $image);
	
	// clear I and Q
	$k = array(1, 0, 0, 1);
	$image *= $k;		
	
	// set I to intensity
	$k = array(0, $intensity, 0, 0);
	$image += $k;
	
	// convert pixels back to RGA color space
	$inverseYIQ = array(
		array(1.0,    1.0,    1.0,    0.0),
		array(0.956, -0.272, -1.10,   0.0),
		array(0.621, -0.647,  1.70,   0.0),
		array(0.0,    0.0,    0.0,    1.0),
	);	
	$image = mv_mult($inverseYIQ, $image);
}

qb_compile();

$image = imagecreatefrompng("images/malgorzata_socha.png");

sepia($image, 0.2);

header("Content-type: image/jpeg");
imagejpeg($image);

?>
```

You can defer the compilation process by passing **QB_START_DEFERRAL** to qb_compile(). Subsequent calls to qb_compile() would then merely queue up a list of functions. To compile everything at the same time, call qb_compile() with **QB_END_DEFERRAL** as parameter. If native compilation is switched on, QB would only invoke the C compiler once, placing all functions into a single module.

###Compiling Anonymous Function

To compile an anonymous function, pass the function object to qb_compile() as the first parameter and the type declaration as the second parameter. The type declaration should be an associative array where the keys hold the tags while the values hold the text that normally follows a tag.

Example:
```php
<?php

$a = function($a, $b) {
	$a += 5;
	$b *= 5;
	echo "$a $b\n";
	return $a + $b;
};

$decl = array(
	'engine' => 'qb',
	'param' => array(
		'int32 $a', 
		'int32 $b',
	),
	'return' => 'uint32'
);

qb_compile($a, $decl);

echo $a(7, 6), "\n";

?>
```

QB currently cannot handle closures. Functions that utilize the *use ($variable)* construct will not be compiled correctly.

###Generator Function

QB currently does not support generator.