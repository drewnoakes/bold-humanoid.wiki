# Packages

We maintain lists of the packages installed on each robot as text files in this repository.

## Details

* [darwin1](robot-details/darwin1.txt) TODO
* [darwin2](robot-details/darwin2.txt) TODO
* [darwin3](robot-details/darwin3.txt) TODO
* [darwin4](robot-details/darwin4.txt) TODO
* [darwin5](robot-details/darwin5.txt) TODO
* [darwin6](robot-details/darwin6.txt)
* [darwin7](robot-details/darwin7.txt) (has a minimal set of packages that may be used for comparison with other bots)

## Updating these files

There's a [script in the wiki repo](robot-details/update) that will update these files via SSH. Ensure you have the name `darwinN` (where `N` is the corresponding number) mapped in your hosts file correctly.

Then run, for example:

    ./update 1 2 3

Specify as many IDs as required. Look for error messages stating that a connection could not be made.

After updating these files, commit them to the wiki's Git repo manually.

You may use these files to compare package lists over time, and packages on different bots.
