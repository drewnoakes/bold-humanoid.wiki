Slow boots are a problem:

* During competitions we need robots to start quickly to either get them into the game, or have them recover if they accidentally reboot during play
* As we run headless, a slow boot leaves us wondering whether there's a more serious problem with the robot or not

The robot may be booting slowly for a variety of reasons. Here are some tips to debug the situation.

# syslog

When a Linux machine boots, it writes a lot of detail to the syslog.

You can view the kernel's messages using `dmsg`, but a better solution is to view the entire syslog in order to see messages from non-kernel applications.

    vim /var/log/syslog

The file may be long. Scroll down to see the most recent boot.

    Oct 28 10:43:41 darwin6 kernel: [    0.415331] Trying to unpack rootfs image as initramfs...
    Oct 28 10:43:41 darwin6 kernel: [    1.235837] Freeing initrd memory: 17408K (f5df0000 - f6ef0000)

Notice the numbers in `[]` brackets. These are the number of seconds since boot. From these consecutive lines we can surmise that the kernel took about 0.8 seconds to unpack the rootfs image into RAM. This is an unavoidable delay, however other cases may be more significant and avoidable.

# DHCP

We run the server edition of Ubuntu on the robots which is configured to come up slowly, waiting for all services (such as network) to come online properly before running any applications.

For this reason, using DHCP on `eth1` is a bad idea. The system will wait around two minutes for a DHCP server to assign an IP address. When the bot is in a competition there won't be a LAN cable connected, and certainly not a DHCP server. This is the reason we use static IP address assignment in the [interfaces file](NetworkConfiguration#markdown-header-interfaces-file).