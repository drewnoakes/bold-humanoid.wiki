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

# Competition settings

During a competition, it is important to have the bots configured on the team's assigned subnet, and to automatically connect to the correct wifi network.

To configure:

    wicd-curses

![Robot's WICD configuration](robot-wicd-config.png)

Ensure the IP address contains the correct subnet in the third position, and the robot's number (`darwinN` number, not uniform number) in the fourth (final) position.

The netmask must also be `255.255.0.0`.

Do not enable `Use these settings for all networks sharing this essid` to avoid hopping between network devices, but to enable `Automatically connect to this network` so that if a robot reboots, it will connect correctly.

During competitions, it is important to turn off the `Bold Hearts` wifi so that bots do not automatically connect to that network instead.

# Hatfield Router Settings

These settings permit a router in Hatfield internet access.

    Mac 00:16:01:AF:4A:CE
    IP 147.197.232.7
    Mask 255.255.248.0
    Gateway 147.197.232.1
    DNS1 147.197.200.44
    DNS2 147.197.200.2

# Reserved IPs

These assignments avoid conflicts with the robots.

* Drew's laptop - 36 wireless, 37 wired
* Dan's laptop - 62 wireless, 99 wired
* 77 - Ismael's laptop
* 93 - Ollie's laptop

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
