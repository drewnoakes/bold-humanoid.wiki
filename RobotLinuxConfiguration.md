# Bash configuration

We have a login-time bash script for consistent environments on the robots. This script is the `.bash_team` file, which we keep in version control. Append the following text to `~/.bashrc`:

    # load team configuration
    if [ -f ~/.bash_team ]; then
        . ~/.bash_team
    fi

---

# Allow `sudo` without a password

You can specify that the user `darwin` does not have to enter a password when using `sudo`. Be careful with this.

    sudo visudo

At the *end* of the file, include the line:

    darwin ALL = NOPASSWD: ALL

If, after saving the file and exiting, you're asked _What now?_ then there was a problem with your edit. Do NOT save the file or you may lock yourself out of the machine.

---

# Packages

Install some packages on the robot:

    sudo apt-get install gdb valgrind nginx mbrola mbrola-en1 avahi-daemon wicd-curses beep hexedit htop python3-numpy tree v4l-utils

Details:

* `gdb` is useful for debugging crashes, setting breakpoints, and so on
* `valgrind` is useful for finding invalid memory usage, etc
* `nginx` is a web server used for [Round Table](RoundTable)
* `mbrola` and `mbrola-en1` is a nice synthesis package for our robots' voices
* `avahi-daemon` is a ZeroConf (Apple Bonjour-like) network discovery tool that broadcasts the robot's hostname on the local network, making it easier to find the robot
* `wicd-curses` is a command line WiFi network configuration tool

---

# Avahi

Avahi works out of the box, when installed (on the robot as well as on your machine) the robot can be reached via `darwinN.local`.

To enable SSH server discovery, run:

    sudo cp /usr/share/doc/avahi-daemon/examples/ssh.service /etc/avahi/services/
    sudo restart avahi-daemon

To test, run the following on your machine:

    avahi-browse -t _ssh._tcp

To make useful, install `avahi-ui-utils` and run `bssh` to browse ssh servers and start a session with a GUI.

---

# The boldhumanoid executable

The [deploy script](Deployment) copies all resources (including `.bash_team`) to the agent.

---

# Agent configuration

Create the file `configuration-agent.json` in darwin's home directory. Modify the `uniform-number` and `inherits` values accordingly.

    {
      "inherits": "configuration-hatfield.json",
      "uniform-number": 2,
      "team-number": 3
    }

---

# The boldhumanoid service

Create the file `/etc/init/boldhumanoid.conf` containing:

    # boldhumanoid - the bold hearts kid-size league agent
    description "Bold Hearts kid-size league agent"
    start on runlevel [2345]
    stop on runlevel [!2345]
    respawn
    chdir /home/darwin
    exec ./boldhumanoid >> log 2>&1

After creating this file, run this command to reload config (or reboot the robot):

    sudo initctl reload-configuration

---

# nginx

As the in-built server is quite slow you may prefer to use an lightweight but industrial quality server to serve the files. This will be available even when the boldhumanoid process is not running.

    sudo apt-get install nginx
    sudo vim /etc/nginx/conf.d/bold-humanoid.conf

Populate this new, empty config file with:

    server
    {
      listen 80 default_server;

      gzip on;
      gzip_min_length 1000;
      gzip_types text/* application/json application/x-javascript;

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

---

# Packages and resource monitoring

See the page on [packages](Packages) for an explanation of how we monitor the installed packages, disk usage and other metrics across our [inventory of robots](RobotInventory).