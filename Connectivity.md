# Connecting to Robots

In Hatfield, the robots are configured to automatically connect to the Bold Hearts (hidden) wifi network. If you connect to this network, you can then work directly with the robots over wifi. The following details configuration you will probably need.

## Resolving host names

Edit your `/etc/hosts` to include the following:
    
    192.168.176.1 darwin1 nimue
    192.168.176.2 darwin2 gareth
    192.168.176.3 darwin3 oberon
    192.168.176.4 darwin4 bors
    192.168.176.5 darwin5 dagonet
    192.168.176.6 darwin6 ywain
    192.168.176.7 darwin7 tor
    192.168.123.1 darwin1 nimue
    192.168.123.2 darwin2 gareth
    192.168.123.3 darwin3 oberon
    192.168.123.4 darwin4 bors
    192.168.123.5 darwin5 dagonet
    192.168.123.6 darwin6 ywain
    192.168.123.7 darwin7 tor

## Always connecting as the `darwin` user

Create (or edit) `~/.ssh/config` containing to include the following:

    Host darwin1 nimue
      HostName darwin1
      User darwin

    Host darwin2 gareth
      HostName darwin2
      User darwin

    Host darwin3 oberon
      HostName darwin3
      User darwin

    Host darwin4 bors
      HostName darwin4
      User darwin

    Host darwin5 dagonet
      HostName darwin5
      User darwin

    Host darwin6 ywain
      HostName darwin6
      User darwin

    Host darwin7 tor
      HostName darwin7
      User darwin

## Avoiding passwords when using SSH

You can copy your public key onto the robots so that they don't require you to enter the password each time you connect.

    ssh-copy-id <darwin-name>

You'll have to enter your password during the ID copy, but once this is done you can then connect directly using:

    ssh <darwin-name>

## Disconnecting from a hung SSH session

If the SSH session hangs, you can close the connection from the client by pressing `Enter`, `~`, `.`.

## Using `sudo` without a password

You can specify that the user `darwin` does not have to enter a password when using `sudo`. Be careful with this.

    sudo visudo

At the *end* of the file, include the line:

    darwin ALL = NOPASSWD: ALL

If, after saving the file and exiting, you're asked _What now?_ then there was a problem with your edit. Do NOT save the file or you may lock yourself out of the machine.

## Detailed explanation

To configure your SSH so that you don't need to worry about the IP address and who you are logging as do the following:

    ls -la .ssh

If a config file doesn't exist you'll need to make one.

If you don't have Vim, install with 'sudo apt-get install vim' otherwise type the following.

    vim .ssh/config

In Vim, go into edit mode with 'a' and then enter the above  the following on a new line:


Then on your keyboard press the colon to put you into command mode, and then type 'wq' to write then quit.

From the prompt we now need to link an IP address to the name 'darwin_name'. To do this, type 'sudo nano /etc/hosts'.

At the bottom of the file on a new line simply type the IP address followed by 'darwin_name'. Be sure to ping the darwin before setting it's IP address to make sure you have the right one!

For example:

    192.168.123.x darwin_name

Control x to exit and save changes.

Tada - now you should be able to SSH into the darwin by simply typing 'ssh darwin_name'.