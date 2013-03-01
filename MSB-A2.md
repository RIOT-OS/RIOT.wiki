# Flash-Utility

In order to compile the flash utility, change into the directory `board/msba2/tools/`. Create a directory `bin`. Now run @make@ in order to compile the flash utility. 

The directory `board/msba2/tools/bin` now contains the binaries `lpc2k_pgm` and `pseudoterm`.

These executables must be in PATH so the build system can find them.