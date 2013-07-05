# libwebsockets

_libwebsockets_ is a library provides an efficient implementation of a Websocket server. We use it to stream debug information to the browser.

The library is hosted as a git submodule.

### Copying the library to the robot

Build `libwebsockets` on a 32 bit machine, then copy `libwebsockets.a` and `libwebsockets.so.4.0.0` from `bold-humanoid/libwebsockets/lib` to the robot's `/lib` folder.

The end result will be this:

    $ ls -la /lib/libwebsockets*
    -rw-r--r-- 1 root root 100880 Jul  5 19:54 libwebsockets.a
    -rwxr-xr-x 1 root root  88606 Jul  5 19:54 libwebsockets.so.4.0.0

Don't forget to reconfigure the dynamic linker bindings on the bot:

    $ sudo ldconfig
