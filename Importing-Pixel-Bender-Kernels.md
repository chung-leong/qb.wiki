The **@import tag directs QB to import a Pixel Bender kernel into a function. 

```php
<?php
/**
 * @engine qb
 * @import pbj/sepia.pbj
 *
 * @param image	$dst
 * @param image	$src
 * @param float32 $intensity
 */
function sepia_filter(&$dst, $src, $intensity) {
}

qb_compile();

?>
```