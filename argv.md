# argv

### Type
* Function

### Usage
```lisp
(argv [n])
```

### Returns
* String

### Description
(argv) will extract the [n]th argument from the command line.
Note that n is 0 as in C and C++.  So, if you started abuse with the
command line "abuse -edit", then (argv 1) returns "-edit".
