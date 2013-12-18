# Build Tools & Compilation

Your build environment should ideally be a 32-bit Ubuntu system running 13.10. You may find it easiest to run a virtual machine such as VirtualBox, especially if on a 64 bit platform. See below for notes about cross-compiling.

The notes in this document refer to your build environment. For information about configuring a robot's environment, see the [robot packages](Packages) page.

## Dependencies

You will need the following packages in order to compile:

    sudo apt-get install cmake cmake-curses-gui gdb valgrind libeigen3-dev libopencv-dev\
    libsigc++-2.0-dev libssl-dev swig git gitk libpython3-dev python3-scipy libespeak-dev\
    mbrola mbrola-en1

Please update this list if you discover more.

If you wish to build the `action_editor` tool on the robot, you will also need the package `libncurses-dev`.

## Install g++ 4.8

Check your version of g++

    g++ --version

It should display version 4.8. If not, install via:

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update && sudo apt-get install g++-4.8

Note, if you receive an error saying that `add-apt-repository` does not exist, you can install it via:

    sudo apt-get install software-properties-common

You may need to update the `g++` symbolic link:

    sudo rm /usr/bin/g++
    sudo ln -s /usr/bin/g++-4.8 /usr/bin/g++
    g++ --version

This should now show version 4.8.

After adding this new PPA, you should also do an update/upgrade to get newer packages for other libraries and versions of g++.

## Configure Git

In order to have your commits be correctly attributed:

    git config --global user.name "Your name"
    git config --global user.email "your@email.com"

If you want coloured output from Git in your console:

    git config --global color.ui auto

## Getting the code on your machine

You will need a public key in order to pull/push code between your PC and Bitbucket. If you don't already have one (in `~/.ssh/id_rsa.pub`) then you can create one:

    $ ssh-keygen
    $ cat ~/.ssh/id_rsa.pub

Copy the public key to the clipboard and paste it into your Bitbucket account's keys.

Then clone the source code to your local disk, and init/update all submodules:

    $ git clone git@bitbucket.org:boldhearts/bold-humanoid.git
    $ cd bold-humanoid
    $ git submodule init
    $ git submodule update

You should now have all the source code within your `bold-humanoid` folder.

## Compiling

Use `ccmake` to configure the build:

    $ ccmake .

Press `c` to perform initial configuration. You may get a warning that some settings have not be set, you can ignore them by pressing `e`. Now, there's a UI that lets you set some options such as whether to precompile headers, and what kind of build to perform (such as `Debug`, `Release`, `RelWithDebInfo`, ...). If you make any changes, press `c` again to update the configuration. Finally, press `g` to generate your `Makefile`.

Finally, perform the build:

    $ make

From now on you can just use `make` to run a build.

If you add a `.cc` file, you will need to add it to the `CMakeLists.txt` file as well.

## Parallel builds

When compiling on the Darwin, use `make -j 2` to use both cores. There's a mesage saying `jobserver unavailable` which you can ignore. On your own computer use a higher number if you have more than two cores.

Set the default via:

    setenv MAKEFLAGS '-j2'

## In-memory compile

This can be a faster option for compilation as it reduces disk IO.

    rm CMakeCache.txt && rm -rf CMakeFiles
    mkdir build
    sudo mount -t tmpfs -o size=800m tmpfs build
    cd build
    ccmake ..      # use this to toggle the precompilation setting
    cmake ..
    make

800MB is enough to hold precompiled headers without debug info.

If you are disabling precompilation, you may like to clean up the files from disk:

    find . -name *.gch | xargs rm -rf

## Internal header precompilation

This can be turned on and off via `ccmake .`

## Ubuntu Release Upgrades

To update to a non-LTS version, you need to edit `/etc/update-manager/release-upgrades` and ensure `Prompt=normal`. By default is is set to `lts`.

Perform a release upgrade in `screen` in case you need to reconnect. The command to initiate it is `do-release-upgrade`.

If a bot keeps claiming that an upgrade exists even though it doesn't, you can delete the file `/var/lib/ubuntu-release-upgrader/release-upgrade-available`.

## Cross-compiling 64 to 32 bit

Setting the flags in `ccmake` (`CMAKE_CXX_FLAGS` and `CMAKE_C_FLAGS`) to include `-m32` appears to reliably compile 32 bit code on a 64 bit machine.

There is some [discussion on Stack Overflow](http://stackoverflow.com/questions/1272357/how-to-compile-a-32-bit-binary-on-a-64-bit-linux-machine-with-gcc-cmake).