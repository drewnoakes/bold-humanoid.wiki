For convenience, we wish the `boldhumanoid` executable to run automatically when the robot is turned on.

In Ubuntu, system services are run using Upstart.

# Installing the service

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

You can use the following commands to stop, restart, start and query the agent daemon, respectively:

    sudo stop boldhumanoid
    sudo restart boldhumanoid
    sudo start boldhumanoid
    status boldhumanoid

# Configuration

**TODO** Add `BOLDHUMANOID_CONFIG` environment variable to specify the configuration file and move uniform number/team number into a layered config file system

The `boldhumanoid` uses this variable unless the `-c` command line option is provided. If neither the command line switch nor the environment variable are set, an error code will be returned.

# Logs

The `boldhumanoid` service appends both stdout and stderr to the file `/home/darwin/log`. This may be tracked in realtime by running `tail -f log` in the home directory on the robot.

Log files do not automatically roll, so may need to be deleted from time to time.

# Read more

* The [Upstart Cookbook](http://upstart.ubuntu.com/cookbook/) is very thorough