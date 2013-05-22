QB is a regular PHP extension. Installation is like that of other extensions. QB is currently not a part of PECL. The PEAR-based automated process is therefore not available. 

## Installation on Windows

[Download](downloads) the correct QB binary for the version of PHP installed on your system. Choose the thread-safe version if PHP is used in a threaded environment (most likely). Otherwise choose the non-thread-safe version.

Uncompress the package and copy php_qb.dll to the PHP extension folder.

Open php.ini in a text editor. In the Dynamic Extensions, add the following line:

`extension=php_qb.dll`

Open php_qb.ini from the installation package. Copy and paste its contents into php.ini. Adjust the [[configuration directives]] to suit your needs.

Restart your web server. If you had downloaded the wrong version of the QB extension, you would see an error message at this point.
 
Verify that QB is correctly installed in a PHP page that calls phpinfo(). A table containing information about QB should appear. Alternatively, you can check on the command-line by typing `<path-to-php>\php –i` or `-m`.

## Installation on Linux/Unix

The preferred installation method in the Linux/Unix is to compile from source code. Compilation of the QB virtual machine does take an extraordinary amount of memory, however. For this reason, binary packages are made available for selected Linux distros in the event that your system is resource-constraint. The installation process is essentially the same as that of Windows: download the correct package, copy qb.so to the extension directory, and activate it in php.ini.

## Compiling QB from source

There are two ways you can compile QB: using the full PHP source code or using phpize. The latter method is the one to use if you had obtained PHP through the provider of your Linux distro (i.e. using apt-get, urpmi, or yum).

### Compiling QB with phpize

First, make sure phpize is available. In a console, type phpize. If the response is “command not found,” then phpize is not installed on your computer. phpize is part of the PHP development package. In Debian distros, the package is known as "php5-dev". In distros that use RPM, it is called "php-devel". Install it by running the appropriate command.

On OSX, phpize should be available by default (starting from Leopard).

Download the QB source tarball and uncompress it. In a console, cd to the directory containing the QB source code. Enter the command `phpize`. You should get a response resembling the following:

```
PHP Api Version:         20090626
Zend Module Api No:      20090626
Zend Extension Api No:   220090626
```

Enter `./configure --help`. This lists the compilation options available for QB. There are three: `--with-arch-native`, `--with-sse` and `–with-avx`. They determine whether the compiler will generate code that makes use of SIMD instructions on x86 processors. Enabling SIMD yields a small performance boost. Most modern CPUs supports SSE 3. Starting from Core 2, Intel CPUs support SSE 4. When `--with-arch-native` is specified, gcc will automatically choose the best settings for the running CPU. Specify the SSE level manually if you're compiling for a different computer or if you're using an older version of gcc.

Make sure you have enough memory available. Compilation of the QB virtual machine requires at least 3 gigabits of memory. If you’re compiling in a memory-constraint environment, [increase the amount of swap space available](http://www.linux.com/learn/tutorials/442430-increase-your-available-swap-space-with-a-swap-file). 

Run `make` to start the compilation process. It can take a long, long time. On a system with one gigabit of physical memory or less, the process could take well over an hour. If you are compiling in a production environment, be mindful of the impact on performance.

Run `make install` to copy the compiled shared library to the expected location. 

Open php.ini in a text editor. Add the line `extension=qb.so` in the "Dynamic extension" section. Be sure to edit the correct file: There could be more than one copy of php.ini on your system if the command-line version of PHP is installed alongside the web-server plug-in.

On many Linux distro, you can activate the extension simply by copying `qb.ini` into `/etc/php.d` or `/etc/php`.