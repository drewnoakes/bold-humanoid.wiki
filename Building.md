# Build Tools & Compilation

Your build environment should ideally be a 32-bit Ubuntu system running 13.04. You may find it easiest to run a virtual machine such as VirtualBox, especially if on a 64 bit platform.

## Package Dependencies

You will need the following packages in order to compile:

    sudo apt-get install cmake cmake-curses-gui gdb libeigen3-dev libopencv-dev\
    libsigc++-2.0-dev libssl-dev swig git gitk libpython3-dev python3-scipy

Please update this list if you discover more.

## Compiling

`bold-humanoid` uses `cmake`. To build, type:

    cmake .
    make

If you add a `.cc` file, you will need to add it to the `CMakeLists.txt` file as well.

## Parallel builds

When compiling on the Darwin, use `make -j 2` to use both cores. There's a mesage saying `jobserver unavailable` which you can ignore. On your own computer use a higher number if you have more than two cores.

Set the default via:

    setenv MAKEFLAGS '-j2'

## In-memory compile

This can be a faster option for compilation as it reduces disk IO.

    rm CMakeCache.txt && rm -rf CMakeFiles
    mkdir build
    sudo mount -t tmpfs -o size=800m tmpfs build
    cd build
    ccmake ..      # use this to toggle the precompilation setting
    cmake ..
    make

800MB is enough to hold precompiled headers without debug info.

If you are disabling precompilation, you may like to clean up the files from disk:

    find . -name *.gch | xargs rm -rf

## Internal header precompilation

This can be turned on and off via `ccmake .`