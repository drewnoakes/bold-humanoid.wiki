# Bold Hearts - Kid Size League

This repo holds the code hurriedly put together for the qualification. It continues to be developed until a grander design is agreed upon.

# compiling

## parallel builds
When compiling on the Darwin, use `make -j 2` to use both cores. There's a mesage saying `jobserver unavailable` which you can ignore. On your own computer use a higher number if you have more than two cores.

Set the default via:

    setenv MAKEFLAGS '-j8'

## dependencies

You will need the following packages in order to compile:

    sudo apt-get install libeigen3-dev libopencv-dev

Please update this list if you discover more.

## libwebsockets

I'm not sure of the best way to build this library, but this approach works.

Note, you may have to install `autoconf` and `libtool` packages on Darwin.

You need to follow these steps if you see the error: `libwebsockets.h: No such file or directory`

    git submodule init
    git submodule update
    cd libwebsockets
    ./autogen.sh
    ./configure --without-testapps --without-client --without-daemonize --without-extensions
    make
    sudo make install
    sudo ldconfig /usr/local/lib/

Given that we cannot commit to the `libwebsockets` repository, you may like to edit your `.gitmodules` file to suppress messages about untracked content:

    [submodule "libwebsockets"]
    	path = libwebsockets
    	url = git://git.libwebsockets.org/libwebsockets
    	ignore = untracked    <--- add this line!
