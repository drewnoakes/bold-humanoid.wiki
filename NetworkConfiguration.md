# Robot IPs

Over wifi and on the `Bold Hearts` SSID, the following addresses hold:

    192.168.176.1 darwin1 nimue
    192.168.176.2 darwin2 gareth
    192.168.176.3 darwin3 oberon
    192.168.176.4 darwin4 bors
    192.168.176.5 darwin5 dagonet
    192.168.176.6 darwin6 ywain
    192.168.176.7 darwin7 tor

For wired connections, the bots use the `192.168.123.*` subnet instead.

---

# Competition settings

During a competition, it is important to have the bots configured on the team's assigned subnet, and to automatically connect to the correct wifi network.

To configure:

    wicd-curses

![Robot's WICD configuration](robot-wicd-config.png)

Ensure the IP address contains the correct subnet in the third position, and the robot's number (`darwinN` number, not uniform number) in the fourth (final) position.

The netmask must also be `255.255.0.0`.

Do not enable `Use these settings for all networks sharing this essid` to avoid hopping between network devices, but to enable `Automatically connect to this network` so that if a robot reboots, it will connect correctly.

During competitions, it is important to turn off the `Bold Hearts` wifi so that bots do not automatically connect to that network instead.

---

# Interfaces File

The contents of `/etc/network/interfaces` should equal:

    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet static
        address 192.168.123.x
        netmask 255.255.0.0

Correct the `x` IP address suffix according to the table above.

If the robot is unable to connect to the internet via this means, it may be necessary to use `netmask 255.255.255.0`, however this can cause other problems. **TODO** Need more detail here

After changing this file you must restart the `networking` service for changes to take effect:

    sudo service networking restart

---

# MACs

|Robot   |Ethernet         |Wireless         |
|--------|-----------------|-----------------|
|Nimue   |00:01:c0:0c:41:ec|00:0d:f0:95:0f:7b|
|Gareth  |00:01:c0:0c:41:87|00:0d:f0:8d:90:6b|
|Oberon  |00:01:c0:0c:41:82|00:0d:f0:95:16:69|
|Bors    |00:01:c0:0c:41:9b|00:0d:f0:95:18:c5|
|Dagonet |00:01:c0:0c:43:da|00:0d:f0:95:15:49|
|Ywain   |00:01:c0:0c:43:d8|00:0d:f0:95:0d:4d|
|Tor     |00:01:c0:0c:44:be|00:0d:f0:95:0e:eb|

---

# Network Scanning

Avahi takes care of host discovery in most cases. However sometimes it's useful to scan the network to see what hosts are online and with what IP addresses.

From the `bold-humanoid` repository root directory:

    $ bh scan wlan1
    Interface: wlan1, datalink type: EN10MB (Ethernet)
    Starting arp-scan 1.8.1 with 256 hosts (http://www.nta-monitor.com/tools/arp-scan/)
    192.168.0.1	 a0:21:b7:1f:22:bb	NETGEAR
    192.168.0.3	 88:30:8a:e3:de:19	Drew's Nexus 7
    192.168.0.5	 10:bf:48:f4:d0:0d	Drew's Phone
    192.168.0.20 00:0d:f0:95:0f:7b	Nimue (WLAN)

    5 packets received by filter, 0 packets dropped by kernel
    Ending arp-scan 1.8.1: 256 hosts scanned in 1.294 seconds (197.84 hosts/sec). 5 responded

This scans all hosts on the subnet of the provided adapter and lists those that respond within a short period of time. Depending upon the network, it may be worth increasing the timeout (see `man arp-scan` for details.)

This requires you to have installed the package `arp-scan`.

Note the decoded host names (eg `Nimue (WLAN)`). This occurs via the file [`mac-addresses.txt`](https://bitbucket.org/boldhearts/bold-humanoid/src/0e31b6fcfd9b4b066c06fb394e35f43f10cd4f04/mac-addresses.txt?at=master) in our repo.

---

# Bold Hearts Wifi

## Robot WLAN Configuration

The robot's wireless settings are stored in `/etc/wicd/wireless-settings.conf`.

In order to connect to our wifi network, the file should resemble:

	[00:16:01:AF:4A:CF]
	afterscript = None
	dhcphostname = darwin2
	bssid = 00:16:01:AF:4A:CF
	postdisconnectscript = None
	dns_domain = None
	gateway = None
	use_global_dns = 0
	encryption = True
	ip = None
	beforescript = None
	hidden = True
	channel = 11
	mode = Master
	psk = *********                      <-- removed
	netmask = None
	key = *********                      <-- removed
	usedhcphostname = 1
	predisconnectscript = None
	enctype = wpa
	dns3 = None
	dns2 = None
	dns1 = None
	use_settings_globally = 0
	use_static_dns = 0
	encryption_method = WPA
	essid = Bold Hearts
	automatic = 1
	search_domain = None

The `ip` value should be set to `None`. The router issues IP addresses using DHCP according to MAC addresses.

There may be many sections in the file, but only this one should be used for our router's network.

For competition networks, the configuration should resemble:

	[essid:HL_KID_A]
	afterscript = None
	dhcphostname = darwin2
	bssid = 70:10:5C:A0:65:10
	postdisconnectscript = None
	dns_domain = None
	gateway = None
	use_global_dns = False
	encryption = False
	ip = 192.168.103.2
	beforescript = None
	hidden = False
	channel = 6
	mode = Master
	netmask = 255.255.0.0
	usedhcphostname = 0
	predisconnectscript = None
	enctype = None
	dns3 = None
	dns2 = None
	search_domain = None
	use_settings_globally = True
	use_static_dns = True
	essid = HL_KID_A
	automatic = 1
	dns1 = None

Note the subnet. The IP address is assigned by the organising committee at the venue.
