The easiest way to get started with the boldhumanoid code is to download and run our prepared virtual machine (VM). It runs the correct version of Ubuntu that matches what runs on the robots (actually it runs Xubuntu, which has a lighter desktop manager than regular Ubuntu), has all the needed packages pre-installed, and comes with KDevelop and Emacs.

[TOC]

## Installation ##
To get working with it follow these steps:

* The VM runs on VirtualBox, which you need to install. If you are on Ubuntu:

        sudo apt-get install virtualbox
  For different platforms check the downloads on the [VirtualBox website](https://www.virtualbox.org/).

* To be able to use a webcam in the VM, you will most likely need to install the VirtualBox extension pack, which you can [download here](https://www.virtualbox.org/wiki/Downloads)

* If you have a modern machine, you want to enable your processor's/chipset's virtualization options. To do so, reboot your machine and enter the BIOS configuration (usually by bashing F2 or F10 at the beginning of booting). Now look for the correct setting and enable it. Some used names include VT, Vanderpool Technology, Virtualization Technology, VMX, or Virtual Machine Extensions. Often, you find this setting under a Security screen in the BIOS. The location of this setting varies depending on the system vendor. After enabling, save and exit and reboot.

* Now download the [virtual hard drive](https://www.dropbox.com/s/72y1dyb151a5ngg/Bold%20Hearts.vdi.zip?dl=0), and unpack it. This will give you a file called `Bold Hearts.vdi`. Move it to whatever directory you want it in.

* Start Virtual Box, and click 'New' in the toolbar. First, choose 'Linux' and 'Ubuntu (32 bit)' as OS type and version for the VM

  ![Screen Shot 2014-10-14 at 20.04.22.png](https://bitbucket.org/repo/ReKxga/images/40702159-Screen%20Shot%202014-10-14%20at%2020.04.22.png)

Click continue; in the next screen select the amount of memory you want to give to the VM. More can make the VM faster, but too much will slow down your host machine. Stay within the green bounds, and you can always change it later on.

![Screen Shot 2014-10-14 at 20.08.49.png](https://bitbucket.org/repo/ReKxga/images/2882420769-Screen%20Shot%202014-10-14%20at%2020.08.49.png)

Click continue again to go to the final screen. Here, select 'Use an existing virtual hard drive file', and click the folder icon on the right to browse to the `Bold Hearts.vdi` file you unpacked earlier.

![Screen Shot 2014-10-14 at 20.09.18.png](https://bitbucket.org/repo/ReKxga/images/2609838296-Screen%20Shot%202014-10-14%20at%2020.09.18.png)

Click 'Create' and the VM will be prepared and ready to run. However, you will probably want to change some settings first to make it run more smoothly. Select the newly created VM in the left pane of the main VirtualBox window, and click the 'Settings' button at the top. Select the 'System' settings, and under the 'Motherboard' section check the box titled 'Enable I/O APIC'. This is also where you can change the amount of memory allocated to the VM.

![Screen Shot 2014-10-14 at 20.27.33.png](https://bitbucket.org/repo/ReKxga/images/1587572961-Screen%20Shot%202014-10-14%20at%2020.27.33.png)

Note that the 'Chipset' and 'Pointing Device' settings may be different for you; leave them as they are. If you have a multi-core machine, you can next open the 'Processor' section to increase the number of virtual CPUs. This will greatly enhance compilation and execution speed in the VM, but if you choose too many it may hang your host machine. Again, use the green bounds as a guide.

![Screen Shot 2014-10-14 at 20.35.29.png](https://bitbucket.org/repo/ReKxga/images/1660437833-Screen%20Shot%202014-10-14%20at%2020.35.29.png)

Next, go to the 'Display' settings, which opens in the 'Video' section. It is usually a good idea to allocate a bit more video memory here, and turn on 3d and/or 2d acceleration if available. You will get an 'Invalid settings detected' message if they are not available.

![Screen Shot 2014-10-14 at 20.37.00.png](https://bitbucket.org/repo/ReKxga/images/1958388442-Screen%20Shot%202014-10-14%20at%2020.37.00.png)

Finally, open the 'Network' settings. Here, adapter 1 should show as enabled and attached to 'NAT'. Select adapter 2 and enable it as a 'Host-only adapter'. This will make it possible to connect to Round Table from your host machine later on.

![Screen Shot 2014-10-14 at 20.40.12.png](https://bitbucket.org/repo/ReKxga/images/1170323340-Screen%20Shot%202014-10-14%20at%2020.40.12.png)

Click OK to apply all settings.

## Booting Up and Quick Usage ##
The VM is now ready and it should be listed in the main Virtual Box window. Select it and press 'Start' in the toolbar. A new window should open and the VM should be starting in it, resulting in a blue desktop being presented with some icons. A quick tour:

* The 'Host key' is the key on your keyboard to give commands to your host machine, or in other words: to control the virtual machine. You can see which key it is at the bottom right of the VM window. By default it is right Ctrl. Here we will denote it with <Host>.

* Press <Host>+f to make the virtual machine go full screen, press it again to go back to being windowed. The resolution of the VM should adapt to this, as well as when you resize the window. Press <Host>+c to go into scaled mode, which means that resizing the window scales the desktop, without changing the resolution.

* Clicking on the little mouse icon on the top left opens an application menu. Moving your mouse to the bottom of the screen makes a toolbar appear with buttons for some commonly used applications.

* If your host machine is connected to the internet, the VM should have access too.

* Copy-paste should work from host to VM and vise versa.

## Set-Up Git ##
There is a git clone of the bold-humanoid repository in `~/bold-humanoid`. First do these things before starting to work with it:

* Open a terminal: click the little mouse head in the top left to open the main menu and click on 'Terminal Emulator'. Change directory to the bold-humanoid working copy:

        cd bold-humanoid

* Tell git who you are. This is important, because everybody working in the VM will work under the 'boldie' account, so we need extra details to see who did what. And also git won't let you do some things without giving details anyway. To give your info, give the following commands in a terminal inside the repository directory:

        git config --global user.email "you@example.com"
        git config --global user.name "Your Name"

* Make sure your repository is up to date:

        git pull && git submodule init && submodule update
 
## Build and Run ##

Now you are ready to build the code and run the executable. To build run:

        make -j2

The `-j2` tells the build system to build on 2 cores at the same time. You can increase the number if you set up the VM to use more cores. Just supplying `-j` without a number will use as many cores as possible, but this may result in the UI of your VM to hang. If nothing weird happens, building should finish without errors (maybe some warnings which can be ignored for now), announcing `[100%]` and that all tests `[  PASSED  ]`. Type `ls` and press enter and you should see a file called `boldhumanoid`, which is the program that was just built.

Before running it, check to see the IP address of your VM: click the two arrows pointing up and down in the top right of the screen, and select 'Information', and the tab with 'Wired connection 2'. You will see an IP address there, most likely something like `192.168.56.102`. Write this down. Alternatively, run the following command in the terminal:

    ifconfig eth1

and you will find the address there, after `inet addr:`.

Now run the program:

    sudo ./boldhumanoid

You will be asked for the `boldie` user's password; give it and press enter (this is needed to give the program administrative access to some resources that it needs). You may get the following error:

    [Camera::open] Failed opening device /dev/video0: No such file or directory (2)

In that case, in the Virtual Box machine's menu, go to 'Devices' -> 'Webcams' and click on your webcam's name. Again, if this does not work, make sure to download and install [the VirtualBox extension pack](https://www.virtualbox.org/wiki/Downloads). If after this you still don't have one or it is not listed, unfortunately you can't run the program in the VM for now. Removing this requirement is still a work in process. If you did select a camera and run the program again, it should continue, though printing out a bunch of warnings. To hide these you can run the program with the following command instead:

    sudo ./boldhumanoid > /dev/null 2>&1

## Open Round Table ##

If the boldhumanoid program is running successfully, open the [Chrome](https://www.google.com/chrome/) browser on your machine, outside of the VM. Other browsers are currently not fully supported yet. Browse to http://192.168.56.101/ (use the IP address you found earlier), and Round Table should load. Click on the module buttons at the top to have a look around and see what all is available!

## Static Image Feed

It may be that the virtual webcam driver does not provide the proper output format, and you see a garbled image or noise in the Round Table `camera` view. You can use a static image as a fake camera feed instead by running `boldhumanoid` as:

    sudo boldhumanoid -i tools/test.png

Note that with this it still opens your camera, as it still uses it for realistic video feed timing.

## Common Issues ##

Below are some common issues and solutions as they are discovered:

* Problems with installing the operating system can sometimes be attributed to video memory available. The current recommended amount is about 128Mb or more. Try increasing video memory to maximum initially to find out whether this is attributing to the issue. It may also be useful to enable all virtualization technologies to better the performance of the VM. These can often be enabled in the BIOS of the system and can help with virtualization layers. There appears to be great benefit with AMD architectures in particular.

    Related article: https://wiki.ubuntu.com/DemystifyingUnityGraphicsHardwareRequirements

* If Round Table opens, but you get a message saying `script warning`, do the following in the VM:

        cd www
        gulp compile
        cd ..

    Now run `boldhumanoid` again and refresh Round Table

* Other issues? Feel free to add them and the solutions!