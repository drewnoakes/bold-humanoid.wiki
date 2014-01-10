If a robot's disk is full, then you can try some of the following to free up some space.

1. Check for large files in other user accounts. We now only use the `darwin` account on each bot.
2. Check for older versions of the kernel (`ls /boot`)
3. Clean up apt package cache and unneeded packages if any:

        sudo apt-get clean
        sudo apt-get autoremove

The following command can be executed to show which packages are taking the most space:

    dpigs -n 20

The number after `-n` is the number of packages listed. If dpigs is not installed, it tells you to do the following:

    sudo apt-get install debian-goodies