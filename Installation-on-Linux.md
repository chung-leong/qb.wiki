## Installation on Linux

The preferred installation method in the Linux is to compile from source code. Compilation of the QB virtual machine does take an extraordinary amount of memory, however. For this reason, [[binary packages|downloads]] are made available for selected Linux distros in the event that your system is resource-constraint. The installation process is essentially the same as that of [[Windows|Installation on Windows]]: download the correct package, copy qb.so to the extension directory, and activate it in php.ini.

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

Enter `./configure --help`. This lists the compilation options available for QB. There are three: `--with-cpu`, `--with-sse` and `–with-avx`. They determine whether the compiler will generate code that makes use of SIMD instructions on x86 processors. Enabling SIMD yields a small performance boost. Most modern CPUs supports SSE 3. Starting from Core 2, Intel CPUs support SSE 4. `--with-cpu` let you specify a CPU family to optimize for. If you specify `--with-cpu=native`, gcc will automatically choose the best settings for the current CPU. 

Make sure you have enough memory available. Compilation of the QB virtual machine requires at least 2 gigabits of memory. If you’re compiling in a memory-constraint environment, [increase the amount of swap space available](http://www.linux.com/learn/tutorials/442430-increase-your-available-swap-space-with-a-swap-file). 

Run `make` to start the compilation process. It could take a long time. On a system with one gigabit of physical memory or less, the process could take well over an hour. If you are compiling in a production environment, be mindful of the impact on performance.

Run `make install` to copy the compiled shared library to the expected location. 

Open php.ini in a text editor. Add the line `extension=qb.so` in the "Dynamic extension" section. Be sure to edit the correct file: There could be more than one copy of php.ini on your system if the command-line version of PHP is installed alongside the web-server plug-in.

On many Linux distro, you can activate the extension simply by copying `qb.ini` into `/etc/php.d` or `/etc/php`.

### Compiling QB with full PHP tarball

This is the method to use if you wish to link QB into PHP statically. If you have not yet done so, download the source tarball from the PHP web site. Extract files in the package to a directory of your choice, then place the QB source code into `ext/qb`. Run `./buildconf --force` to update the configuration script, then run `./configure --enable-qb` plus any other additional options (possibly including those mentioned in the preceding section). Finally, run `make` to compile PHP. 

To compile QB as a shared library instead, use `--enable-qb=shared`.