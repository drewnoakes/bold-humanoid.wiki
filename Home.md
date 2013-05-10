[TOC]

# Bold Hearts - Kid Size League

This repo holds the code for the Bold Hearts agent in the RoboCup Humanoid Kid-Size League.

See also:

* [State Objects](State_Objects)
* [CM730](CM730)

# dependencies

You will need the following packages in order to compile:

    sudo apt-get install cmake cmake-curses-gui gdb libeigen3-dev libopencv-dev libsigc++-2.0-dev libssl-dev swig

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

## in-memory compile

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

## internal header precompilation

This can be turned on and off via `ccmake .`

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

# Python Interface
[Python Interface](Python Interface)