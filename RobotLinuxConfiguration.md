# Ubuntu Server installation

We are currently using Ubuntu 13.10 Server on the robots. As they are 32-bit computers, we use the i386 version.

Follow these steps to perform a clean install on a robot. This will completely erase the bot, resulting in a fresh install.

* Download the [ISO file](http://releases.ubuntu.com/13.10/) `ubuntu-13.10-server-i386.iso`.
* Use Ubuntu's _Startup Disk Creator_ to create a bootable USB key.
* Place this USB key into the robot, put in a LAN cable that provides internet access via DHCP, and turn the robot on.
* The bot should boot off the USB key automatically (if not, you'll need to go into the BIOS and enable this.)
* Select the English language and UK keyboard, etc.
* You will have to choose a hostname. We use names such as `darwin4`. Check the [robot inventory page](RobotInventory) to see which name to use.
* The username should be `darwin`. Ask someone what password to use if you are not sure.
* Do not encrypt the home directory.
* Replace the entire 3.8 GB volume drive using the LVM (guided) option.
* No proxy (unless you know otherwise.)
* No automatic updates.
* Select the _OpenSSH Server_ so we can connect to the bot via SSH.
* Wait a while for everything to copy over.
* Install GRUB into the MBR.
* When the system reboots, remove the USB key.

Once rebooted, run the following general housekeeping:

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get dist-upgrade

If a `dist-upgrade` is done, reboot and uninstall old kernel(s). Use `uname -a` and `ls /boot` to verify there aren't any old versions kicking about.

---

# Bash configuration

We have a login-time bash script for consistent environments on the robots. This script is the `.bash_team` file, which we keep in version control. Append the following text to `~/.bashrc`:

    #!bash
    export BOLD_HUMANOID_DIR=~/

    # load team configuration
    if [ -f $BOLD_HUMANOID_DIR/.bash_team ]; then
        . $BOLD_HUMANOID_DIR/.bash_team
    fi

It's also nice to turn colour prompts on by uncommenting the line:

    force_color_prompt=yes

---

# Allow `sudo` without a password

You can specify that the user `darwin` does not have to enter a password when using `sudo`. Be careful with this.

    sudo visudo

At the *end* of the file, include the line:

    darwin ALL = NOPASSWD: ALL

If, after saving the file and exiting, you're asked _What now?_ then there was a problem with your edit. Do NOT save the file or you may lock yourself out of the machine.

---

# Configure SSH

### Disable reverse DNS lookup

By default, sshd does a reverse DNS lookup on client IPs when they connect. Our bots often don't have internet access, and so this can take around ten seconds to time out. It doesn't add any security, and should be disabled.

    sudo vim /etc/ssh/sshd_config

At the end of the file, add:

    UseDNS no

Save, then run:

    sudo restart ssh

### Disable MOTD banner

    sudo vim /etc/pam.d/sshd

Comment out the lines:

    #session    optional     pam_motd.so  motd=/run/motd.dynamic noupdate
    #session    optional     pam_motd.so # [1]

---

# Packages

Install some packages on the robot.

### Utilities

    sudo apt-get install gdb valgrind nginx espeak mbrola mbrola-en1 alsa-utils avahi-daemon \
                         wicd-curses beep hexedit htop tree v4l-utils

Details:

* `gdb` is useful for debugging crashes, setting breakpoints, and so on
* `valgrind` is useful for finding invalid memory usage, etc
* `nginx` is a web server used for [Round Table](RoundTable)
* `mbrola` and `mbrola-en1` is a nice synthesis package for our robots' voices
* `alsa-utils` includes tools such as `alsamixer` which helps control [audio](Audio)
* `avahi-daemon` is a ZeroConf (Apple Bonjour-like) network discovery tool that broadcasts the robot's hostname on the local network, making it easier to find the robot
* `wicd-curses` is a command line WiFi network configuration tool
* `htop` is a nice replacement for `top`
* `tree` is a convenient way of viewing a directory structure
* `v4l-utils` shows information about connected [cameras](Camera)

The installation of `wicd-curses` will prompt you to add users to the `netdev` group. Be sure to check the `darwin` user (with the space key) before continuing.

If after installing audio tools you see errors related to ALSA lib (test via `espeak hello`) then you may just need to reboot.

### Libraries

    sudo apt-get install libopencv-core2.4 libopencv-highgui2.4 libespeak1 python3-numpy libjpeg8 libncurses5 libfftw3-3

Details:

* `libopencv-core2.4` and `libopencv-highgui2.4` is used by our executable
* `libespeak1` is used for our agent's voice
* `python3-numpy` is required for Python scripting
* `libjpeg8` and `libcurses5` are used by the Robotis tools
* `libfftw3-3` is used for whistle/sound recognition

---

# Audio

Add the `darwin` user to the `audio` group:

    sudo addgroup darwin audio

Then use `alsamixer` to set the audio level. All channels should be muted except for `Master` and `Surround`. Test the sound by running `espeak hello`.

For more information, see the [audio page](Audio).

---

# GRUB configuration

We modify a few settings in the grub configuration to:

* prevent waiting after a failed boot (usually this is just accidental power cycling)
* make a beep sound when booting (this doesn't seem to work -- no speaker?)
* increase compatibility with some HDMI screens

Open the file:

    sudo vim /etc/default/grub

Edit/uncomment the lines within so that the following parameters are set (other lines omitted and should be left unchanged in the file):

    GRUB_CMDLINE_LINUX_DEFAULT="video=LVDS-1:d"
    GRUB_RECORDFAIL_TIMEOUT=5
    GRUB_INIT_TUNE="480 440 1"

Save the file and regenerate the Grub configuration by running:

    sudo update-grub

These settings will be applied at the next boot.

---

# Disable IPv6

The rationale for disabling IPv6 is twofold:

* Potentially slightly faster startup
* Few networks implement IPv6 well and attempting to negotiate on this protocol gives no benefit and the potential for problems (we spend a lot of time messing around on strange networks)

Be very careful editing this file!

    sudo vim /etc/sysctl.conf

Add at end of file:

    # IPv6 disabled
    net.ipv6.conf.all.disable_ipv6 = 1
    net.ipv6.conf.default.disable_ipv6 = 1
    net.ipv6.conf.lo.disable_ipv6 = 1

To reload these parameters, run `sudo sysctl -p`.

Now edit the hosts file:

    sudo vim /etc/hosts

And comment out all the `ip6-*` lines at the bottom.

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

We run the `boldhumanoid` executable as an upstart service on the robots. The configuration for this is under source control, and is pushed when a full deploy (`bh deploy N`) is done.

The following symlink must be made:

    sudo ln -s /home/darwin/upstart.conf /etc/init/boldhumanoid.conf

The service will now automatically start when the robot boots, and may be manually controlled via commands such as:

    sudo start boldhumanoid
    sudo stop boldhumanoid
    sudo restart boldhumanoid

We also have the `bh` script that allows performing these actions both locally and remotely in fewer keystrokes.

---

# nginx

As the in-built server is quite slow you may prefer to use the lightweight industrial quality server `nginx` (Engine X) to serve the files. This will be available even when the `boldhumanoid` process is not running.

    sudo apt-get install nginx
    ...
    $ nginx -v
    nginx version: nginx/1.4.1 (Ubuntu)

With `nginx` installed we must edit the configuration:

    sudo vim /etc/nginx/nginx.conf

Change the `Gzip Settings` section and edit it to contain:

    ##
    # Gzip Settings
    ##

    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_disable "msie6";
    gzip_min_length 1000;
    gzip_types text/* application/json application/x-javascript application/xml;

This will enable GZip compression of files for browsers that support this encoding, and will dramatically improve load times for such clients. Chrome/Firefox and modern IE all support this.

Back up the default configuration into its parent directory with:

    sudo mv /etc/nginx/sites-available/default /etc/nginx/sites-available-default.bak

Now edit the site configuration:

    sudo vim /etc/nginx/sites-available/default

The file should be empty. Populate it with:

    index index.html;
    
    server
    {
        listen 80 default_server;
        root /home/darwin/www;
    }

_NOTE:_ if you are installing `nginx` on your local workstation, you may need to change the `root` path in the configuration to point to wherever you have checked the `bold-humanoid` repository to.

You can test your configuration file via:

    $ sudo nginx -t
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful

Finally, start the web server.

    sudo service nginx start

Now point your browser at your robot and you should see the _Round Table_ app served on the default HTTP port (80).

---

# Install and build Robotis tools

Robotis provides a set of tools which are useful for various tasks such as assigning IDs to [MX28 servos](MX28), editing the binary motion scripts and running their demos.

Compiling them requires installing several additional packages which take up a fair amount of disk space on the space-constrained bot.

So instead a tar file containing the source and compiled versions of the tools is available in the [downloads page](https://bitbucket.org/boldhearts/bold-humanoid/downloads).

If you need to compile them, the original source is available via SVN on [SourceForge](http://sourceforge.net/projects/darwinop/).

Some extra packages are required in order to build them:

    sudo apt-get install build-essential libjpeg-dev libncurses5-dev

---

# Packages and resource monitoring

See the page on [packages](Packages) for an explanation of how we monitor the installed packages, disk usage and other metrics across our [inventory of robots](RobotInventory).

---

# Detecting IP address conflicts

If the robot's IP address is in conflict, it will be hard/impossible to connect to the robot. We can configure the robots to detect such conflicts and make an audible, verbal announcement.

    sudo apt-get install ipwatchd

Once installed, modify the script that runs when a conflict is detected:

    sudo vim /usr/sbin/ipwatchd-script

Append the following content at the end of the file (but before the `exit 0` line):

    #!bash
    # Make audible verbal announcement when a conflict is detected
    espeak -p 0 -s 90 -v english-mb-en1 "IP address conflict detected"

This daemon may also be useful on your development system.