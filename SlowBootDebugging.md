Slow boots are a problem:

* During competitions we need robots to start quickly to either get them into the game, or have them recover if they accidentally reboot during play
* As we run headless, a slow boot leaves us wondering whether there's a more serious problem with the robot or not

The robot may be booting slowly for a variety of reasons. Here are some tips to debug the situation.

# Tools

### syslog

When a Linux machine boots, it writes a lot of detail to the syslog.

You can view the kernel's messages using `dmsg`, but a better solution is to view the entire syslog in order to see messages from non-kernel applications.

    vim /var/log/syslog

The file may be long. Scroll down to see the most recent boot.

    Oct 28 10:43:41 darwin6 kernel: [    0.415331] Trying to unpack rootfs image as initramfs...
    Oct 28 10:43:41 darwin6 kernel: [    1.235837] Freeing initrd memory: 17408K (f5df0000 - f6ef0000)

Notice the numbers in `[]` brackets. These are the number of seconds since boot. From these consecutive lines we can surmise that the kernel took about 0.8 seconds to unpack the rootfs image into RAM. This is an unavoidable delay, however other cases may be more significant and avoidable.

### Services

#### sysvinit

Check which `sysvinit` services are installed and what their status is:

    service --status-all

For example, ran on `darwin6` (but should be the same on all bots):

     [ + ]  acpid
     [ - ]  apparmor
     [ ? ]  apport
     [ + ]  atd
     [ + ]  avahi-daemon
     [ ? ]  binfmt-support
     [ + ]  console-font
     [ + ]  console-setup
     [ + ]  cron
     [ - ]  dbus
     [ ? ]  dns-clean
     [ + ]  friendly-recovery
     [ - ]  grub-common
     [ + ]  ipwatchd
     [ ? ]  irqbalance
     [ ? ]  killprocs
     [ + ]  kmod
     [ ? ]  networking
     [ + ]  nginx
     [ ? ]  ondemand
     [ ? ]  pppd-dns
     [ - ]  procps
     [ ? ]  rc.local
     [ + ]  resolvconf
     [ + ]  rfkill-restore
     [ + ]  rfkill-store
     [ - ]  rsync
     [ + ]  rsyslog
     [ ? ]  sendsigs
     [ + ]  setvtrgb
     [ - ]  ssh
     [ - ]  sudo
     [ - ]  udev
     [ ? ]  umountfs
     [ ? ]  umountnfs.sh
     [ ? ]  umountroot
     [ - ]  unattended-upgrades
     [ - ]  urandom
     [ + ]  wicd
     [ - ]  x11-common

#### Upstart

You can interact with the Upstart `init` daemon using the `initctl` tool.

To see the status of all upstart services:

    initctl list

For example, ran on `darwin6` (but should be the same on all bots):

    $ initctl list
    avahi-cups-reload stop/waiting
    avahi-daemon start/running, process 833
    mountall-net stop/waiting
    mountnfs-bootclean.sh start/running
    passwd stop/waiting
    rc stop/waiting
    rsyslog start/running, process 777
    screen-cleanup stop/waiting
    ...

There were 98 items listed, the first eight of which are shown here.

---

# Observed problems

### DHCP

We run the server edition of Ubuntu on the robots which is configured for reliability over speed, and as such it waits for all services (such as the network) to come online properly before running certain systems.

For this reason, using DHCP on `eth1` is a bad idea. The system will wait around two minutes for a DHCP server to assign an IP address. When the bot is in a competition there won't be a LAN cable connected, and certainly not a DHCP server. This is the reason we use static IP address assignment in the [interfaces file](NetworkConfiguration#markdown-header-interfaces-file).

`/var/log/syslog` file showed:

    Oct 25 13:11:36 darwin6 kernel: [   12.720146] kvm: disabled by bios
    Oct 25 13:11:37 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 3 (xid=0x4072b239)
    Oct 25 13:11:38 darwin6 ntpdate[746]: Can't find host ntp.ubuntu.com: Name or service not known (-2)
    Oct 25 13:11:38 darwin6 ntpdate[746]: no servers can be used, exiting
    Oct 25 13:11:40 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 4 (xid=0x4072b239)
    Oct 25 13:11:44 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 7 (xid=0x4072b239)
    Oct 25 13:11:51 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 9 (xid=0x4072b239)
    Oct 25 13:12:01 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 14 (xid=0x4072b239)
    Oct 25 13:12:15 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 14 (xid=0x4072b239)
    Oct 25 13:12:29 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 13 (xid=0x4072b239)
    Oct 25 13:12:42 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 19 (xid=0x4072b239)
    Oct 25 13:13:01 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 10 (xid=0x4072b239)
    Oct 25 13:13:11 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 14 (xid=0x4072b239)
    Oct 25 13:13:25 darwin6 dhclient: DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 19 (xid=0x4072b239)
    Oct 25 13:13:35 darwin6 kernel: [  131.787286] type=1400 audit(1414239215.849:8): apparmor="STATUS" operation="profile_replace" parent=811 profile="unconfined" name="/sbin/dhclient" pid=816 comm="apparmor_parser"

### DNS

Ensure that the network has [the documented configuration](NetworkConfiguration#markdown-header-interfaces-file) to ensure that no DNS settings can cause a slow boot.

---

# Timeline

Here's a breakdown of what happened during a boot of `darwin6` on 4 Nov 2014.

`boldhumanoid` starts at around 12.5 seconds, running in the bar titled 'Think Loop' towards the bottom (with lots of blue vertical stripes).

Boot is primarily CPU constrained. The highest sustained disk throughput seems to occur when we start up boldhumanoid (this was binary was not stripped, weight 126MB) 

![bootchart image of darwin6](bootchart-darwin6-saucy-20141104-1.png)
