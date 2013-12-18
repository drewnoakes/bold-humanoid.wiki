# Round Table

![Round Table screenshot](round-table-header.png)

_Round Table_ is our web-based diagnostics and real-time telemetry and debugging tool. It connects to the boldhumanoid process via WebSockets.

## Viewing the web page

You can serve the page directly from the robot. There are two ways to do this:

1. Via nginx (fast, see below): `http://robotname`
2. Via the libwebsockets server (slow): `http://robotname:8080`

## Features

Round Table is a modular web application. During its use, you will enable and disable individual modules as needed for the task at hand.

Modules are listed at the top of the application:

![Round Table screenshot](round-table-modules.png)

### Camera

This module shows the camera feed, and allows controlling many variables from the vision system.

![Round Table screenshot](round-table-module-camera.png)

### Think Timing

This module shows how much time is being spent on each step within the _think loop_. An equivalent Round Table module exists for the _motion loop_ as well.

![Round Table screenshot](round-table-module-think-timing.png)

### Hardware

This module shows the history of battery level and temperatures by joint.

![Round Table screenshot](round-table-module-hardware.png)

### State Dump

This module shows the raw JSON data sent from the robot. This can be quite useful.

![Round Table screenshot](round-table-module-state-dump.png)

### 3D

This module shows a 3D scene of the robot's world view.

![Round Table screenshot](round-table-module-3d.png)

### Motion Scripts

This module shows all available motion scripts, and allows them to be executed.

![Round Table screenshot](round-table-module-motion-scripts.png)

### Trajectories

This module shows the paths taken through joint space over time by the twenty motors in the robot.

![Round Table screenshot](round-table-module-trajectory.png)

----

## Development

When working on the Round Table code, it can be convenient to host the site locally (using something like `http-server`) and have the page connect to a specific robot. You can specify the target in the URL:

    http://localhost:8080/?host=tor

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

You can test your configuration file via:

    sudo nginx -t

Finally, start the web server.

    sudo service nginx start

Now point your browser at your robot and you should see the _Round Table_ app served on the default HTTP port (80).

### Upgrading to Ubuntu 13.10

nginx is upgraded to version 1.4.1 under Ubuntu Server 13.10. It's possible that nginx fails to start after the upgrade, and testing the configuration gives:

    $ sudo nginx -t
    nginx: [emerg] a duplicate default server for 0.0.0.0:80 in /etc/nginx/sites-enabled/default:21
    nginx: configuration file /etc/nginx/nginx.conf test failed

One solution is to edit the nginx configuration (`sudo vim /etc/nginx/nginx.conf`) and comment out the line that searches for server configuration in the `/etc/nginx/sites-enabled` folder (line 72 on my computer):

    ##
    # Virtual Host Configs
    ##

    include /etc/nginx/conf.d/*.conf;
    #include /etc/nginx/sites-enabled/*;

Then start the service:

    sudo service nginx start