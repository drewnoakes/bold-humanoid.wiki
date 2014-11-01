# Debugging

## Using GDB with C++

Run the executable using GDB:

    $ sudo gdb boldhumanoid
    (gdb) r

Process runs. At a segfault, you'll be presented with a prompt:

    Program received signal SIGSEGV, Segmentation fault.
    0xb6a7d1e0 in ?? ()
    (gdb)

## Using GDB with Python

When debugging the Python script:

    $ sudo gdb python3
    (gdb) r ./boldhumanoid.py

## Ignore `SIGPIPE`

The `SIGPIPE` signal can sometimes occur within libwebsockets when a client disconnects. During normal process execution, this signal is ignored. However if gdb is attached, it'll break by default.

You can disable this behaviour via:

    handle SIGPIPE nostop noprint pass

## Useful GDB commands

* `help` for more GDB commands
* `where` shows current line number and function
* `bt` to see the current stack backtrace
* `backtrace full` shows stack with values of local variables
* `up` and `down` to move up and down the stack, or `select 3` to select the third level
* `print <expression>` evaluates the expression and print the result
* `step` steps into to current line of code (will step into functions)
* `next` steps over the current line of code (will not step into functions)
* `list` shows source code
* `info locals` lists local variables in the current frame
* `info threads` lists active threads
* `info break` lists breakpoint numbers
* `info frame` lists address, language, addresses of args/locals and registers saved in frame

Use [catchpoints](http://www.delorie.com/gnu/docs/gdb/gdb_31.html) to track other types of events such as `throw`, `catch`, `fork`, `exec`...

Remember that `Release` builds heavily optimise the code, meaning that many local variables and even function calls are inlined or optimised away. If you're having trouble debugging an issue and not seeing the things you expect in GDB, try rebuilding as a `Debug` build first. Note that debug builds run much more slowly so may introduce other issues, especially if your bug is due to a threading/timing problem.

When debugging issues on a DARwIn using GDB, you won't have the source code available.

[This article](http://www.yolinux.com/TUTORIALS/GDB-Commands.html) has some nice information on the use of GDB, including a `.gdbinit` file that helps visualise the contents of several STL containers.