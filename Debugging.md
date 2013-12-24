# Debugging

## Using GDB with C++

Run the executable using GDB:

    $ sudo gdb boldhumanoid
    (gdb) r -u 2

Process runs. At a segfault, you'll be presented with a prompt:

    Program received signal SIGSEGV, Segmentation fault.
    0xb6a7d1e0 in ?? ()
    (gdb)

## Using GDB with Python

When debugging the Python script:

    $ sudo gdb python3
    (gdb) r ./boldhumanoid.py -u 2

## Useful GDB commands

* `help` for more GDB commands
* `bt` to see the current stack backtrace
* `up` and `down` to move up and down the stack, or `select 3` to select the third level
* `info locals` lists local variables in the current frame
* `info threads` lists active threads
* `info break` lists breakpoint numbers

Remember that `Release` builds heavily optimise the code, meaning that many local variables and even function calls are inlined or optimised away. If you're having trouble debugging an issue and not seeing the things you expect in GDB, try rebuilding as a `Debug` build first. Note that debug builds run much more slowly so may introduce other issues, especially if your bug is due to a threading/timing problem.