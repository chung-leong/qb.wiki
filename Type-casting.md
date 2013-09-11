The regular type-casting syntax does not work in PHP+QB, as the QB [[primitive types|Types]] are not PHP keywords. To cast a value to a specific type, use the _type_($expr) syntax instead.

Example:

```php
<?php

/**
 * @engine qb
 * @local float64 $a
 */
function test_function() {
	$a = 1234.5678;
	echo uint32($a), "\n";
	echo uint8($a), "\n";
}

qb_compile();
test_function();

?>
```

Result:
```
1234
210
```