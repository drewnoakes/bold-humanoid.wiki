If a robot's disk is full, then you can try some of the following to free up some space.

1. Check for large files in other user accounts. We now only use the `darwin` account on each bot.
2. Check for older versions of the kernel (`ls /boot`)

The following command can be executed to show which packages are taking the most space:

    dpkg-query -W -f='${Installed-Size;8}\t${Status;1}\t${Package}\n' | grep -v "\sd\s" | sort -n | cut -f1,3-