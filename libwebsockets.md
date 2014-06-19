_libwebsockets_ is a library provides an efficient implementation of a [WebSocket](https://en.wikipedia.org/wiki/WebSocket) server. We use it to stream debug information from the agent to the browser.

# Source

The source code of the library is hosted as a git submodule. To ensure availability of the [original repository](http://libwebsockets.org/trac/libwebsockets), we keep a [clone of it on BitBucket](https://bitbucket.org/boldhearts/libwebsockets).

The git remotes are:

    git@bitbucket.org:boldhearts/libwebsockets.git
    git://git.libwebsockets.org/libwebsockets

# Configuration

`libwebsockets` is configurable at compile time through various CMake options. Our current configuration is:

    LWS_WITH_SSL = OFF  (SSL Support)
    LWS_SSL_CLIENT_USE_OS_CA_CERTS = 1
    LWS_USE_CYASSL = OFF (CyaSSL replacement for OpenSSL)
    LWS_WITHOUT_BUILTIN_GETIFADDRS = OFF
    LWS_WITHOUT_CLIENT = ON
    LWS_WITHOUT_SERVER = OFF
    LWS_LINK_TESTAPPS_DYNAMIC = OFF
    LWS_WITHOUT_TESTAPPS = ON
    LWS_WITHOUT_TEST_SERVER = OFF
    LWS_WITHOUT_TEST_SERVER_EXTPOLL = OFF
    LWS_WITHOUT_TEST_PING = OFF
    LWS_WITHOUT_TEST_CLIENT = OFF
    LWS_WITHOUT_TEST_FRAGGLE = OFF
    LWS_WITHOUT_DEBUG = OFF
    LWS_WITHOUT_EXTENSIONS = OFF
    LWS_WITH_LATENCY = OFF
    LWS_WITHOUT_DAEMONIZE = ON
    LWS_USE_LIBEV = 
    LWS_IPV6 = ON
    LWS_WITH_HTTP2 = OFF

# Build

Previously, we built `libwebsockets.so.*` and linked to it dynamically, however this caused occasional issues on bots. Now we link to the library statically (via `libwebsockets.a`) which avoids problems seen. For instructions on using the shared object, see an old version of this wiki page.