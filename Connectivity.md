In Hatfield, the robots are configured to automatically connect to the Bold Hearts (hidden) wifi network. If you connect to this network, you can then work directly with the robots over wifi. The following details configuration you will probably need.

# Connecting

Once your computer is properly configured, you can connect to a robot directly using SSH:

    ssh darwin4.local

You may substitute the number depending upon the robot you are connecting to.

---

# Generating an SSH key

If you don't have an SSH key on your computer, you'll need to generate one.

    ssh-keygen

Just accept the defaults. You don't need to enter a passphrase, so just leave it blank.

---

# Resolving host names

Install `avahi-daemon` on your computer as described in [DeveloperLinuxConfiguration](DeveloperLinuxConfiguration). Avahi allows discovery of the robots by their host names directly.

The robots will then be reachable via `darwin1.local`, `darwin2.local`, and so on.

---

# Always connecting as the `darwin` user

Create (or edit) `~/.ssh/config` containing to include the following:

    Host darwin1 darwin1.local nimue 
      HostName darwin1.local
      User darwin

    Host darwin2 darwin2.local gareth
      HostName darwin2.local
      User darwin

    Host darwin3 darwin3.local oberon
      HostName darwin3.local
      User darwin

    Host darwin4 darwin4.local bors
      HostName darwin4.local
      User darwin

    Host darwin5 darwin5.local dagonet
      HostName darwin5.local
      User darwin

    Host darwin6 darwin6.local ywain
      HostName darwin6.local
      User darwin

    Host darwin7 darwin7.local tor
      HostName darwin7.local
      User darwin

---

# Avoiding passwords when using SSH

You can copy your public key onto the robots so that they don't require you to enter the password each time you connect.

    ssh-copy-id <darwin-name>

You'll have to enter your password during the ID copy, but once this is done you can then connect directly using:

    ssh <darwin-name>

---

# Disconnecting from a hung SSH session

If the SSH session hangs, you can close the connection from the client by pressing `Enter`, `~`, `.`.