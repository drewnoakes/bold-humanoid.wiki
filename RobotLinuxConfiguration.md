# Bash configuration

We have a login-time bash script for consistent environments on the robots. This script is the `.bash_team` file, which we keep in version control. Append the following text to `~/.bashrc`:

    # load team configuration
    if [ -f ~/.bash_team ]; then
        . ~/.bash_team
    fi

# Packages

Install some packages on the robot:

    sudo apt-get install gdb valgrind mbrola mbrola-en1 avahi-daemon wicd-curses

# The boldhumanoid executable

The [deploy script](Deployment) copies all resources (including `.bash_team`) to the agent.

# The boldhumanoid service

Create the file `/etc/init/boldhumanoid.conf` containing:

    # boldhumanoid - the bold hearts kid-size league agent
    description "Bold Hearts kid-size league agent"
    start on runlevel [2345]
    stop on runlevel [!2345]
    respawn
    chdir /home/darwin
    exec ./boldhumanoid -u 2 -c configuration.json >> log 2>&1

After creating this file, run this command to reload config (or reboot the robot):

    sudo initctl reload-configuration

# Packages and resource monitoring

See the page on [packages](Packages) for an explanation of how we monitor the installed packages, disk usage and other metrics across our [inventory of robots](RobotInventory).
