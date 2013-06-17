# Using GDB

## C++

Run the executable using GDB:

    $ sudo gdb boldhumanoid
    (gdb) r -u 2

Process runs. At a segfault, you'll be presented with a prompt:

    Program received signal SIGSEGV, Segmentation fault.
    0xb6a7d1e0 in ?? ()
    (gdb)

Type `bt` to see the current stack backtrace.

Type `help` for more GDB commands.

## Python

When debugging the Python script:

    $ sudo gdb python3
    (gdb) r ./boldhumanoid.py -u 2