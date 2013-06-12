#SSH Config#



To configure your SSH so that you don't need to worry about the IP address and who you are logging as do the following:

    ls -la .ssh

If a config file doesnt exist you'll need to make one.

If you don't have Vim, install with 'sudo apt-get install vim' otherwise type the following.

    vim .ssh/config

In Vim, got into edit mode with control a and then type the following on a new line:

    Host darwin_name
       HostName darwin_name
       User darwin

Then on your keyboard press the colon to put you into command mode, and then type 'wq' to write then quit.

From the prompt we now need to link an IP address to the name 'darwin_name'. To do this, type 'sudo nano /etc/hosts'.

At the bottom of the file on a new line simply type the IP address followed by 'darwin_name'. Be sure to ping the darwin before setting it's IP address to make sure you have the right one!

For example:

    192.168.123.x darwin_name

Control x to exit and save changes.

Next we want to SSH copy our details over to the darwin by:

    ssh-copy-id darwin_name

Tada - now you should be able to SSH into the darwin by simply typing 'ssh darwin_name'.