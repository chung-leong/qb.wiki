The **@import tag directs QB to import a Pixel Bender kernel into a function:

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

```php
<?php

$image = imagecreatefrompng("images/malgorzata_socha.png");
$output = imagecreatetruecolor(imagesx($image), imagesy($image));

sepia_filter($output, $image, 0.2);

header("Content-type: image/jpeg");
imagejpeg($output);

?>
```