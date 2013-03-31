# Coding Conventions   

## General

* Avoid dynamic memory allocation (malloc/free, new etc.)! It will break real-time guarantees, increase code complexity, and make it more likely to use more memory than what is available.
* Line length: aim for not more than 80 characters per line, the absolute maximum should be at 100 characters per line.
* Please obey the Linux coding style as described in https://www.kernel.org/doc/Documentation/CodingStyle with the following modifications and additions:

## Types

* Be careful with platform depending type sizes like `int` or `long`. Use data types that includes the bit length in the name like `uint16_t` when you need to make sure that a certain variable has exactly this length.
* The usage of typedefs for structs and pointers is allowed.
* A type definition (using `typedef`) always ends with a "_t".
* If a typedef is used for a struct, it has to be specified at the struct definition (i.e., not as a separate line). E.g. like this:
```
    typedef struct {
        uint8_t a;
        uint8_t b;
    } foobar_t;
```

## Variables

* Do NOT use global variables unless it is unavoidable.
* If you declare a variable within a header file, you MUST use the keyword `extern`.
 
## Functions

* Every function needs a prototype - additional to its definition. If a prototype is specified within a c-File it has to be declared BEFORE any function definition.
* If the scope of a function is limited to one file, it MUST be declared static.
* Functions without parameters must be specified with `(void)`.
* Keep functions short! As a rule of thumb, the function's body should not exceed one screen.
* Do NOT use global macros defining more than one line of code. Use inline functions instead.
 
## Return values

* Any function must return one of the following values:
 * logical value (zero or not zero)
 * an error code (given as a negative number or zero) or a positive status value
 * the count of read or written bytes/values for I/O functions
 * the position or address (for search functions)
 * a pointer
* `NULL` indicates an error case, too.
* Do NOT return a struct or any bigger value! They would get copied to the stack, resulting in expensive operations. Moreover, some compilers have trouble with larger return values. Use pointers to structs instead, but pay attention to the lifetime of the struct.
* If possible, prefer signed types over unsigned ones, in order to add error codes later on.

## Naming

* Names of all public functions and variables must start with the name of the corresponding library, e.g.
```
    thread_getpid(void);
    hwtimer_init_comp(uint32_t fcpu);
    int transceiver_pid;
```
* Private functions and variables do NOT have this library prefix.
* Do NOT use CamelCase. Function, variable and file names as well as enums, structs or typedefs are written in lowercase with underscores.
```
    /* instead of: */
    void CameCaseNamenFunction(int camelCaseNamedVar);
 
    /* write: */
    void  camel_case_named_function(int camel_case_named_var);
```
* All files contain the copyright note and the author.
 
## Indentation and braces

* Indentations are four spaces (i.e., NO tab characters).
* Use curly braces even for one-line blocks. This improves debugging and later additions.
```
    /* instead of: */
    if (debug) println("DEBUG");
    else println("DEBUG ELSE");
 
    /* write: */
    if (debug) {
        println("DEBUG");
    } 
    else {
        println("DEBUG ELSE");
    }
```
* Commas are always followed by a space.
* For complex statements it is always good to use more parentheses - or split up the statement and simplify it.

## Includes

* The include of system headers (in <>-brackets) always precede RIOT specific includes (in quotes).
 
## Documentation

* All documentation must be in English.
* Doxygen documentation is mandatory for all header files.
* Every header file includes a general description about the functionality.
* Every function must be documented - including parameters and return value.

## Git

* Make one commit per change.
* The first line of the commit message describes the main feature of the commit.