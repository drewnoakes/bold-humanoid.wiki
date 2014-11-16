This document covers setting up your development environment.

For information about configuring Linux on a robot, see [Robot Linux Configuration](RobotLinuxConfiguration) page.

You will have the least amount of trouble if you use a modern Ubuntu distribution such as Ubuntu 13.10.

Your build environment should ideally be a 32-bit Ubuntu system running 13.10. You may find it easiest to run a virtual machine such as VirtualBox, especially if on a 64 bit platform. See below for notes about cross-compiling.

The notes in this document refer to your build environment.

---

# Packages

You will need the following packages in order to compile:

    sudo apt-get install \
        build-essential cmake cmake-curses-gui gdb valgrind parallel git gitk \
        avahi-daemon mbrola mbrola-en1 swig python3-scipy python-numpy \
        libeigen3-dev libopencv-dev libsigc++-2.0-dev libssl-dev \
        libpython3-dev libespeak-dev libasound2-dev libfftw3-dev

If you wish to build the Robotis `action_editor` tool, you will also need `libncurses-dev`.

In `Lubuntu` the package named `libpython3-dev` is `libpython3.3-dev`.

Please update this list if you discover more.

If you're on Ubuntu 14.04 (which is what the Bold Hearts VM uses), only binaries compiled with Clang work correctly on the robots; see further down for instructions on how to set it up (the VM is already set up like this). On older versions such as 13.10, you can use g++ with minimum version of 4.8.1. You can verify this version is installed via: `g++ --version`. If this fails, please refer to [this](http://ubuntuhandbook.org/index.php/2013/08/install-gcc-4-8-via-ppa-in-ubuntu-12-04-13-04/) site for information on how to install 4.8.1.

In order to build the [Round Table](RoundTable), you must install [Node.js](http://nodejs.org/) and several Node packages. Do this as follows:

    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install nodejs

Now do the following to be able to install 'global' packages without needing root access:

    npm config set prefix ~/npm
    echo 'export PATH=$HOME/npm/bin:$PATH' >> ~/.bashrc
    . ~/.bashrc

Finally, install relevant node modules:

    npm install -g npm@latest typescript karma-cli gulp

If you still get error messages trying to run this command, run the following and try again:

    sudo npm update -gf
    sudo chown `whoami`:`whoami` ~/.npm -R
    sudo chown `whoami`:`whoami` ~/npm -R
    
---

# Accessing the code

## Configure Git

In order to have your commits be correctly attributed:

    git config --global user.name "Your name"
    git config --global user.email "your@email.com"

Set up git to always rebase when pulling:

    git config --global branch.autosetuprebase always

If you want coloured output from Git in your console:

    git config --global color.ui auto

## Configure SSH

You will need a public key in order to pull/push code between your PC and Bitbucket. If you don't already have one (in `~/.ssh/id_rsa.pub`) then you can create one:

    $ ssh-keygen
    $ cat ~/.ssh/id_rsa.pub

Copy the public key to the clipboard and paste it into your Bitbucket account's keys.

## Clone the respository

Then clone the source code to your local disk, and init/update all submodules:

    $ git clone git@bitbucket.org:boldhearts/bold-humanoid.git --recurse-submodules
    $ cd bold-humanoid

You should now have all the source code within your `bold-humanoid` folder.

---

# Compiling the `boldhumanoid` executable

Use `ccmake` to configure the build:

    $ ccmake .

Press `c` to perform initial configuration. You may get a warning that some settings have not be set, you can ignore them by pressing `e`. Now, there's a UI that lets you set some options such as whether to precompile headers, and what kind of build to perform (such as `Debug`, `Release`, `RelWithDebInfo`, ...). If you make any changes, press `c` again to update the configuration. Finally, press `g` to generate your `Makefile`.

Finally, perform the build:

    $ make

From now on you can just use `make` to run a build.

If you add a `.cc` file, you will need to add it to the `CMakeLists.txt` file as well.

## Out-of-source builds

It can be useful to build in a directory other than the source root directory. This for instance keeps generated files out of your source tree, and allows you to have a separate build directory for different build targets so you possibly save rebuilding everything if you switch from one to the other. To do this, simply do the following, where we assume you want to build in a directory called `build`:

    mkdir build
    cd build
    ccmake ..
    make

That's it! Make sure however there is no `CMakeFiles` directory and no `CMakeCache.txt` file in your root directory when running `ccmake`.

## Parallel builds

The `make` program can perform compilation on multiple files in parallel, using th `-j` flag. If used as-is, it will eat up as many cores as your machine has. It may be safer to use less cores though, to prevent grinding down your machine. You can add the number of cores you want to add to the flag:

    make -j2

If you always want to use this amount, you can set the default via:

    export MAKEFLAGS='-j2'

Add this line to `~/.bashrc` to make it persistent.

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

## Cross-compiling 64 to 32 bit

Setting the flags in `ccmake` (`CMAKE_CXX_FLAGS` and `CMAKE_C_FLAGS`) to include `-m32` appears to reliably compile 32 bit code on a 64 bit machine. (See link to MultiArch for issues with binary target dependencies https://help.ubuntu.com/community/MultiArch).

There is some [discussion on Stack Overflow](http://stackoverflow.com/questions/1272357/how-to-compile-a-32-bit-binary-on-a-64-bit-linux-machine-with-gcc-cmake).

## Compile with Clang

Clang is an alternative compiler with several benefits:

- Faster compilation and linking, with less memory and HD demand (on our code base; results may vary)
- Modern and possibly more efficient implementation of standard algorithms (in combination with libc++)
- Better and more verbose errors and messages

To install:

    sudo apt-get install clang-3.4 libc++-dev

To use, remove cmake configuration:

    find . -name CMakeCache.txt | xargs rm
    find . -name CMakeFiles | xargs rm -r

and do an initial configuration as follows:

    cmake . -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++

You should now be able to `make` as usual, in which Clang is now used.

---

# Compiling Round Table

Round Table is written in languages ([TypeScript](http://www.typescriptlang.org/), [SASS](http://sass-lang.com/)) that require compiling (or more correcly, transpiling) into code that the browser can execute.

The build is performed using a [gulp.js](http://gulpjs.com/) script that transpiles to JavaScript and CSS, and produces a `dist` folder for deployment containing minified, bundled resources.

As a first step, you must download the required packages using `npm` (Node Package Manager):

    cd www

If on a 32-bit machine:

    npm install --arch=ia32

...otherwise

    npm install

Once the packages are installed, you can run a gulp build:

    gulp <target>

Where `<target>` is one of:

* `compile` builds `.ts` and `.scss` in-place for local development
* `watch` looks for changes in `.ts` and `.scss` files and builds them immediately in-place, useful during local development
* `dist` runs `compile` and then bundles all resources into the `dist` folder, ready for deployment to robots

## Troubleshooting

Ensure you have the latest version of `tsc` (1.1.0.1 at time of writing, via `tsc -v`):

    npm update -g typescript

Make sure you have the latest version of `nodejs` (v0.10.32 at time of writing, via `node -v`). See above for instructions on installing via a PPA, then use `apt-get update` / `upgrade` to get the latest version.

Make sure you have the latest version of `npm` (2.1.2 at time of writing, via `npm -v`):

    npm update -g npm@latest

If you get warnings about some dependencies, try removing the local modules and run `gulp install` again (again with `--arch=ia32` if needed):

    cd www
    rm -r node_modules
    gulp install

---

# Ubuntu Release Upgrades

To update to a non-LTS version, you need to edit `/etc/update-manager/release-upgrades` and ensure `Prompt=normal`. By default is is set to `lts`.

Perform a release upgrade in `screen` in case you need to reconnect. The command to initiate it is `do-release-upgrade`.

If a bot keeps claiming that an upgrade exists even though it doesn't, you can delete the file `/var/lib/ubuntu-release-upgrader/release-upgrade-available`.

---

# Command line configuration

If you want to use `vim` and have a dark background in your terminal, make sure you edit your `~/.vimrc` file to include:

    set background=dark

To have a coloured prompt, edit your `~/.bashrc` file, and uncomment the following line:

    force_color_prompt=yes

To show the current git branch and status on your command line prompt, edit your `~/.bashrc` file and replace the setting of variable `PS1` with:

    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[0;31m\]$(__git_ps1)\[\033[00m\]\$ '

---

# The `bh` script

If you want to use the `bh` script from the command line, you can configure it to run from any location and with tab key completion by adding the following to your `.bashrc` file.

Change the first line to match your checkout path.

    #!bash
    export BOLD_HUMANOID_DIR=~/bold-humanoid
    alias bh='$BOLD_HUMANOID_DIR/bh'
    . $BOLD_HUMANOID_DIR/bh_completion
