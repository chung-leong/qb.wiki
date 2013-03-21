A call to the qb_compile() no parameters converts all functions that have **@engine qb** in their Doc Comment section to PHP+QB functions. 

To compile all functions without regard to their locations, pass the constant **QB_SCAN_ALL** to qb_compile().

You can defer the compilation process by passing **QB_START_DEFERRAL** to qb_compile(). Subsequent calls to qb_compile() would then merely queue up a list of functions. To compile everything, call qb_compile() with **QB_END_DEFERRAL** as parameter. 