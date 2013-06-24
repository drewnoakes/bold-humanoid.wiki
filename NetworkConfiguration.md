# Robot DNS/IPs

Over Wifi, the following addresses hold:

    192.168.176.1 darwin1 nimue
    192.168.176.2 darwin2 gareth
    192.168.176.3 darwin3 oberon
    192.168.176.4 darwin4 bors
    192.168.176.5 darwin5 dagonet
    192.168.176.6 darwin6 ywain
    192.168.176.7 darwin7 tor

For wired connections, the bots use the `192.168.123.*` subnet instead.

# Router WAN Settings

    IP 147.197.232.7
    Mask 255.255.248.0
    Gateway 147.197.232.1
    DNS1 147.197.200.44
    DNS2 147.197.200.2

# Reserved IPs

These assignments avoid conflicts with the robots.

* Drew's laptop - 36 wireless, 37 wired
* Dan's laptop - 62 wireless, 63 wired
* 77 - Ismael's laptop
* 93 - Ollie's laptop

= MACs

|=|=Robot|=Ethernet|=Wireless|
|oberon|00:01:c0:0c:41:82|00:0d:f0:95:16:69|
|nimue|||
|gareth|00:01:c0:0c:41:87|00:0d:f0:8d:90:6b|
|bors|00:01:c0:0c:41:9b| 00:0d:f0:95:18:c5|
|dagonet|||
|ywain|||
|tor|||

|=|=Robot|=Ethernet|=Wireless|
|Nimue|13.04|3.8.0-25|
|Gareth|13.04|3.8.0-25|
|Oberon|13.04|3.8.0-21|
|Bors|13.04|3.8.0-23|
|Dagonet|13.04|3.8.0-25|
|Ywain|13.04|3.8.0-25|
|Tor|13.04|3.8.0-25|

= Status

|=|=Ubuntu Server|=Kernel|=g++|=USB shield removed/loctite|=nginx|=valgrind|
|Nimue|13.04|3.8.0-25|4.8.1|YES|NO|NO|
|Gareth|13.04|3.8.0-25|4.8.1|YES|1.2.6|YES|
|Oberon|13.04|3.8.0-21|4.8.1|YES|NO|NO|
|Bors|13.04|3.8.0-23|4.8.1|YES|NO|NO|
|Dagonet|13.04|3.8.0-25|4.8.1|YES|NO|NO|
|Ywain|13.04|3.8.0-25|4.8.1|YES|1.2.6|?|
|Tor|13.04|3.8.0-25|4.8.1|NO|1.2.6|YES|