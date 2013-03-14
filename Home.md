# Bold Hearts - Kid Size League

This repo holds the code hurriedly put together for the qualification. It continues to be developed until a grander design is agreed upon.

# dependencies

You will need the following packages in order to compile:

    sudo apt-get install cmake cmake-curses-gui gdb libeigen3-dev libopencv-dev libsigc++-2.0-dev libssl-dev

Please update this list if you discover more.

# compiling

`bold-humanoid` uses `cmake`. To build, type:

    cmake .
    make

If you add a `.cc` file, you will need to add it to the `CMakeLists.txt` file as well.

## parallel builds
When compiling on the Darwin, use `make -j 2` to use both cores. There's a mesage saying `jobserver unavailable` which you can ignore. On your own computer use a higher number if you have more than two cores.

Set the default via:

    setenv MAKEFLAGS '-j2'

# round-table

boldhumanoid supports a web-based interface. For performance, we run the web server `nginx` to serve static content, and boldhumanoid communicates data with the browser using web sockets.

    sudo apt-get install nginx
    sudo vim /etc/nginx/conf.d/bold-humanoid.conf

Populate this new, empty config file with (change as necessary):

    server
    {
      listen 80 default_server;

      index index.html;
      root /home/drew/bold-humanoid/www;
    }

Finally, start the web server.

    sudo service nginx start

Now point your browser at your robot and you should see the _Round Table_ app.

## libwebsockets

**These steps are no longer needed**

I'm not sure of the best way to build this library, but this approach works.

Note, you may have to install `autoconf` and `libtool` packages on Darwin.

You need to follow these steps if you see the error: `libwebsockets.h: No such file or directory`

    git submodule init
    git submodule update
    cd libwebsockets
    sudo apt-get install automake autoconf libtool
    ./autogen.sh
    ./configure --without-testapps --without-client --without-daemonize --without-extensions
    make
    sudo make install
    sudo ldconfig /usr/local/lib/

Note that the `.gitmodules` file has been edited to suppress messages about untracked content in this submodule, given that we cannot commit to the `libwebsockets` repository.
-->