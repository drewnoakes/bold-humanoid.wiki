# Un-bootable Darwin fix

If after turning on a robot it does not show any sign of life after a minute or two, there are a few things to try.

First of all, attempt to [connect to the robot](Connectivity).

## Debugging

If you are able to connect, then it's probable that the `boldhumanoid` executable is crashing at startup. 

* Determine if the service is running. If so, stop it.
* Attempt running the process manually using `sudo ./boldhumanoid` and check for any error messages.
* If an error message is provided, use it to take appropriate action.

If no error message is provided and the process exits suddenly, there is likely a segfault or some other issue that requires debugging. Use the [instructions provided here](Debugging) to debug the issue.

## Stuck on grub

If you were unable to connect via SSH, then the robot may be stuck on the grub menu. You will need to plug in a USB keyboard and press the enter key.

The most probable cause of boot failure is ungraceful shutdown, usually due to a loose power cable rapidly turning the robot's power on and off. Always run the robot with a battery connected to prevent this problem.

## Visual Look

The chances are that it will be booting into at least the BIOS (if not the problem really is serious). Simply plug a HDMI cable and USB keyboard into the bot. Some HDMI screens don't tend to work so well after getting past BIOS, but most USB keyboards and bluetooth keyboards appear to work well when using the bot.

This is likely to display the 'stuck on grub issue', but sometimes it's difficult to get the timing correct. This should give much more detailed information about whether the system needs wiping or not.

If you can log in as 'darwin', check ifconfig to see what the bot has connected to, the interfaces file for abnormal entries and the settings on wicd-curses. It's likely that one of these is wrong.

## If you are still having problems

If you are unable to connect via SSH, and pressing the enter key does not help, then you will need to boot into an OS on a USB key to further debug the problem. This will require an external monitor and keyboard.

* Create a USB bootable flash drive with the version of Ubuntu the Darwin is running.

* Boot from USB and go into Rescue mode. Follow onscreen instructions. Don't worry about connecting to a network as this shouldn't be needed. (Go through the setup as if you are using ethernet to set up the bot.) Select 'Do not configure the network at this time'.

* The hostname for the system being 'ubuntu' is okay for now.

* Just press enter for the time zone.

* The device you want to use as root is '/dev/darwin4/root'

* Mount the partition

* Execute in installer environment

* Once logged in as root, type 'chroot /target'. This should set the current root as the target.

* Safely shutdown the Darwin and test to see if you are booted into Ubuntu automatically.

If you receive any error messages and it fails to fully load, let Ubuntu fix these errors automatically.