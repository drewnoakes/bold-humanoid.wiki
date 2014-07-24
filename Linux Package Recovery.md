Fixed some packages on a bot using the [method described here](http://askubuntu.com/questions/57682/find-and-reinstall-packages-with-corrupted-files-without-breaking-anything):

Install the tool:

    sudo apt-get install debsums

Build a benchmark:

    sudo apt-get clean
    sudo debsums_init

Print out files in packages which do not have matching checksums:

    sudo debsums -cs

For example:

    /usr/sbin/ipwatchd-script
    debsums: missing file /lib/modules/3.11.0-24-generic/kernel/arch/x86/platform/scx200/scx200.ko (from linux-image-extra-3.11.0-24-generic package)
    debsums: missing file /lib/modules/3.11.0-24-generic/kernel/mm/hwpoison-inject.ko (from linux-image-extra-3.11.0-24-generic package)
    ...

Note that in this list, the `ipwatchd-script` file has been intentionally modified (as described elsewhere on this wiki) and should not be considered corrupted.

Find out which packages these files belong to:

    sudo dpkg -S $(sudo debsums -c) | cut -d : -f 1 | sort -u

You can then reinstall any packages using:

    sudo apt-get install --reinstall <package-name>
