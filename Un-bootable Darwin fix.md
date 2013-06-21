# Un-bootable Darwin fix #

## Most probable cause ##

Power cable knocked out whilst switched on.

## Seen ##

Doesn't boot into Ubuntu Server. Appears unresponsive to the 'pressing enter' technique.

## Solution ##

* Create a USB bootable flash drive with the version of Ubuntu the Darwin is running.

* Boot from USB and go into Rescue mode. Follow onscreen instructions. Don't worry about connecting to a network as this shouldn't be needed. (Go through the setup as if you are using ethernet to set up the bot.) Select 'Do not configure the network at this time'.

* The hostname for the system being 'ubuntu' is okay for now.

* Just press enter for the time zone.

* The device you want to use as root is '/dev/darwin4/root'

* Mount the partition

* Execute in installer enviroment

* Once logged in as root, type 'chroot /target'. This should set the current root as the target.

* Safely shutdown the Darwin and test to see if you are booted into Ubuntu automatically.

## Additional Steps ##

If you recieve any error messages and it fails to fully load, let Ubuntu fix these errors automatically.