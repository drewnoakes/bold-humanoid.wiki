# libwebsockets

_libwebsockets_ is a library provides an efficient implementation of a [WebSocket](https://en.wikipedia.org/wiki/WebSocket) server. We use it to stream debug information from the agent to the browser.

The source code of the library is hosted as a git submodule. To ensure availability of the [original repository](http://libwebsockets.org/trac/libwebsockets), we keep a [clone of it on BitBucket](https://bitbucket.org/boldhearts/libwebsockets).

### Copying the library to the robot

Building `boldhumanoid` on a 32 bit machine will create the required library.

Copy `libwebsockets.so.4.0.0` from `bold-humanoid/libwebsockets/lib` to the robot's `/home/darwin/lib` folder.

The end result will be this:

    $ ls -la ~/lib/libwebsockets.so.4.0.0 
    -rwxrwxr-x 1 darwin darwin 93130 Dec 12 18:06 /home/darwin/lib/libwebsockets.so.4.0.0

There should be no other copies of it on the file system (only one result):

    $ sudo find / -name libwebsocket*
    /home/darwin/lib/libwebsockets.so.4.0.0

Don't forget to reconfigure the dynamic linker bindings on the bot. You will need to tell it to search this lib folder as well:

    $ sudo ldconfig /home/darwin/lib

Test that the correct `.so` file will be dynamically linked:

    $ ldd boldhumanoid | grep websock
    libwebsockets.so.4.0.0 => /home/darwin/lib/libwebsockets.so.4.0.0 (0xb74ea000)

If you see `=> not found` then `ldconfig` did not find the library. Go back and double check.

If the file is there, but you still suspect it's the cause of an issue, double check its `md5sum` hash.

Note that there may be multiple versions of the file. Despite the `.4.0.0` suffix, this is a library that we build, and the binary may change in ways that cause runtime errors.