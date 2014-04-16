For convenience, we wish the `boldhumanoid` executable to run automatically when the robot is turned on.

In Ubuntu, system services are run using Upstart.

# Installing the service

See [Robot Linux Configuration](RobotLinuxConfiguration) for how to install the service.

# Controlling the service

The `bh` script offers the most convenient way to start and stop the service both remotely and locally. For example:

    bh stop
    bh stop 4
    bh start
    bh start 1 2 3 4

Alternatively you may use the following commands to stop, restart, start and query the agent daemon, respectively:

    sudo stop boldhumanoid
    sudo restart boldhumanoid
    sudo start boldhumanoid
    status boldhumanoid

# Configuration

By default, the `boldhumanoid` process attempts to load the `configuration-agent.json` file located in the same directory.

When running the process manually, a different configuration file may be provided using the `-c` option.

# Logs

The `boldhumanoid` service appends both stdout and stderr to the file `/home/darwin/log`. This may be tracked in real time by running `tail -f log` in the home directory on the robot.

Log files do not automatically roll, so may need to be deleted from time to time.

# Read more

* The [Upstart Cookbook](http://upstart.ubuntu.com/cookbook/) is very thorough