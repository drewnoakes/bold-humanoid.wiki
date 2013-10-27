# Round Table

_Round Table_ is our web-based diagnostics and real-time telemetry and debugging tool. It connects to the boldhumanoid process via WebSockets.

## Viewing the web page

You can serve the page directly from the robot. There are two ways to do this:

1. Via the libwebsockets server (slow): `http://robotname:8080`
2. Via nginx (fast, see below): `http://robotname`

## nginx

As the in-built server is quite slow you may prefer to use an lightweight but industrial quality server to serve the files. This will be available even when the boldhumanoid process is not running.

    sudo apt-get install nginx
    sudo vim /etc/nginx/conf.d/bold-humanoid.conf

Populate this new, empty config file with:

    server
    {
      listen 80 default_server;

      index index.html;
      root /home/darwin/www;
    }

Finally, start the web server.

    sudo service nginx start

Now point your browser at your robot and you should see the _Round Table_ app served on the default HTTP port (80).