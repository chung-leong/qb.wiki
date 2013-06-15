## Installation on Mac OSX

[Download](downloads) the correct QB binary for the version of PHP installed on your system. These shared libraries are created for freshly compiled version of PHP. They may not work with the executables that comes with the operation system.

Uncompress the package and copy qb.so to the PHP extension folder. For PHP 5.3, the path is /usr/lib/php/extensions/no-debug-non-zts-20090626. For PHP 5.4, it is /usr/local/lib/php/extensions/no-debug-non-zts-20100525/.

Open php.ini in a text editor and add the content from qb.ini to it. The file should be located in /private/etc.

Restart your web server. If you had downloaded the wrong version of the QB extension, you would see an error message at this point.
 
Verify that QB is correctly installed in a PHP page that calls phpinfo(). A table containing information about QB should appear. Alternatively, you can check on the command-line by typing `<path-to-php>\php –i` or `-m`.