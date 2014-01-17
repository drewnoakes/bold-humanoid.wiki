# Bash configuration

We have a login-time bash script for consistent environments on the robots. This script is the `.bash_team` file, which we keep in version control. Append the following text to `~/.bashrc`:

    # alias bh utility
    alias bh=~/bh

    # load team configuration
    if [ -f ~/.bash_team ]; then
        . ~/.bash_team
    fi

# Add the darwin user to the sudoers file

**TODO** explain this process

# Packages

Install some packages on the robot:

    sudo apt-get install gdb valgrind nginx mbrola mbrola-en1 avahi-daemon wicd-curses

Details:

* `gdb` is useful for debugging crashes, setting breakpoints, and so on
* `valgrind` is useful for finding invalid memory usage, etc
* `nginx` is a web server used for [Round Table](RoundTable)
* `mbrola` and `mbrola-en1` is a nice synthesis package for our robots' voices
* `avahi-daemon` is a ZeroConf (Apple Bonjour-like) network discovery tool that broadcasts the robot's hostname on the local network, making it easier to find the robot
* `wicd-curses` is a command line WiFi network configuration tool

# The boldhumanoid executable

The [deploy script](Deployment) copies all resources (including `.bash_team`) to the agent.

# Agent configuration

Create the file `configuration-agent.json` in darwin's home directory. Modify the `uniform-number` and `inherits` values accordingly.

    {
      "inherits": "configuration-hatfield.json",
      "uniform-number": 2,
      "team-number": 3
    }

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

# Packages and resource monitoring

See the page on [packages](Packages) for an explanation of how we monitor the installed packages, disk usage and other metrics across our [inventory of robots](RobotInventory).
