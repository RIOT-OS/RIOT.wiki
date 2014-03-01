There's currently only one cpu/board in this family - check [Board: native](https://github.com/RIOT-OS/RIOT/wiki/Board:-native)

# Profiling

## Valgrind/cachegrind
You can use the Valgrind tool cachegrind to profile native processes.

Usage:
```
make -B clean all-valgrind
valgrind --tool=cachegrind ./bin/native/default.elf tap0
cg_annotate cachegrind.out.18541
```

The cachegrind file name contains the process ID as a suffix, so you can create profiles for several instances at the same time.
You can also use the `kcachegrind` GUI to investigate the cachegrind files.

## Valgrind/callgrind
Profiling with callgrind is not working at the moment.

## gprof
Profiling with gprof will be supported when https://github.com/RIOT-OS/RIOT/pull/789 is merged.