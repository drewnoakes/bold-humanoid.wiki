The easiest way to get started with the boldhumanoid code is to download and run our prepared virtual machine (VM). It runs the correct version of Ubuntu that matches what runs on the robots (actually it runs Xubuntu, which has a lighter desktop manager than regular Ubuntu), has all the needed packages pre-installed, and comes with KDevelop and Emacs.

[TOC]

## Installation ##
To get working with it follow these steps:

* The VM runs on VirtualBox, which you need to install. If you are on Ubuntu:

        sudo apt-get install virtualbox
  For different platforms check the downloads on the [VirtualBox website](https://www.virtualbox.org/).

* If you have a modern machine, you want to enable your processor's/chipset's virtualization options. To do so, reboot your machine and enter the BIOS configuration (usually by bashing F2 or F10 at the beginning of booting). Now look for the correct setting and enable it. Some used names include VT, Vanderpool Technology, Virtualization Technology, VMX, or Virtual Machine Extensions. Often, you find this setting under a Security screen in the BIOS. The location of this setting varies depending on the system vendor. After enabling, save and exit and reboot.

* Now download the [virtual hard drive](https://www.dropbox.com/s/s5rp4zf38sk88yd/boldheartsvm.tar.gz), and unpack it. This will give you a file called `Bold Hearts.vdi`. Move it to whatever directory you want it in.

* Start Virtual Box, and click 'New' in the toolbar. First, choose 'Linux' and 'Ubuntu (32 bit)' as OS type and version for the VM

  ![Screen Shot 2014-10-14 at 20.04.22.png](https://bitbucket.org/repo/ReKxga/images/40702159-Screen%20Shot%202014-10-14%20at%2020.04.22.png)

Follow the instructions to setup a new VM. Select 'Linux' and 'Ubuntu' in the operating system screen, select recommended RAM size (this can be changed later on). At the final screen, select 'Use an existing virtual hard drive', and click the little folder icon to browse to and select the unpacked virtual hard drive. Press 'Create'.

## Booting Up and Quick Usage ##
The VM is now ready and it should be listed in the main Virtual Box window. Select it and press 'Start' in the toolbar. A new window should open and the VM should be starting in it, resulting in a blue desktop being presented with some icons. A quick tour:

* The 'Host key' is the key on your keyboard to give commands to your host machine, or in other words: to control the virtual machine. You can see which key it is at the bottom right of the VM window. By default it is right Ctrl. Here we will denote it with <Host>.

* Press <Host>+f to make the virtual machine go full screen, press it again to go back to being windowed. The resolution of the VM should adapt to this, as well as when you resize the window. Press <Host>+c to go into scaled mode, which means that resizing the window scales the desktop, without changing the resolution.

* Clicking on the little mouse icon on the top left opens an application menu. Moving your mouse to the bottom of the screen makes a toolbar appear with buttons for some commonly used applications.

* If your host machine is connected to the internet, the VM should have access too.

* Copy-paste should work from host to VM and vise versa.

## Set-Up Git ##
There is a git clone of the bold-humanoid repository in `~/bold-humanoid`. First do these things before starting to work with it:

* Tell git who you are. This is important, because everybody working in the VM will push to BitBucket under the 'boldie' account, so we need extra details to see who did what. And also git won't let you do some things without giving details anyway. To give your info, give the following commands in a terminal inside the repositiory directory:

        git config --global user.email "you@example.com"
        git config --global user.name "Your Name"

* Make sure your repository is up to date:

        git pull && git submodule init && submodule update
 
## Common Issues ##

Below are some common issues and solutions as they are discovered:

* Problems with installing the operating system can sometimes be attributed to video memory available. The current recommended amount is about 128Mb or more. Try increasing video memory to maximum initially to find out whether this is attributing to the issue. It may also be useful to enable all virtualization technologies to better the performance of the VM. These can often be enabled in the BIOS of the system and can help with virtualization layers. There appears to be great benefit with AMD architectures in particular.

Related article: https://wiki.ubuntu.com/DemystifyingUnityGraphicsHardwareRequirements

* Other issues? Feel free to add them and the solutions!