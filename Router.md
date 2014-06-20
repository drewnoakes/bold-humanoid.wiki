The below instructions are for the Buffalo WHR-G54S router.

## Router Settings (Hatfield)

These settings permit a router in Hatfield internet access.

    Mac 00:16:01:AF:4A:CE
    IP 147.197.232.7
    Mask 255.255.248.0
    Gateway 147.197.232.1
    DNS1 147.197.200.44
    DNS2 147.197.200.2

Wireless

    SSID  Bold Hearts
    BSSID 00:16:01:AF:4A:CF
    Channel 11

The SSID is not broadcast.

## Factory Reset Router

To factory reset the router, simply hold the `INIT` button on the side of the router for 10 seconds. Lights will start flashing and you should see a red circular light appear on the front.

Let go of the button and wait for the lights to calm down. This could take a few minutes. After, remove the power and wait 10 seconds before plugging it back in.

The router's IP is now `192.168.11.1`. Username is `root` and password field is to be left blank.

Once in, you are redirected to the logged in page and you can then navigate to the advanced tab as displayed almost center, top of the window. The first page you see should look as follows:

![loggedIn.png](router-whr-g54s-home-page.png)

## Change Admin Password

To change the admin password simply go `advanced>admin` in the menu. You'll be given the option to change the name of the router (not the SSID) and the admin password. Username is a fixed field at `root`.

![adminPassword.png](router-whr-g54s-set-admin-password.png)

By default, our details are as follows:

    AirStation Name        : Bold Hearts
    Administrator Name     : root
    Administrator Password : 1111

## Wireless Security

To adjust wireless security, goto `advanced>wireless security` in the menu to the right.

The password our router has been set to is our 15 character version. See below for a pretty picture showing a typically filled out version.

![wirelessSecurity.png](router-whr-g54s-wlan-security-settings.png)

## Basic Wireless Settings

Our basic settings include:

    Wireless Radio     : Enabled
    SSID               : Bold Hearts
    Wireless Channel   : 11
    Wireless Mode      : Auto
    BSS BasicRateSet   : default
    Multicast Rate     : Auto
    FrameBursting      : 124* High Speed Mode
    802.11g Protection : Enabled
    DTIM Period        : 1
    Output Power       : 100%

Some of these settings may differ depending on scenario:

* `Wireless Radio` may be disabled if at competition where wireless networks are not supposed to exist
* `Wireless Channel` needs to be set at the University to ?11? (to be confirmed)
* `Output Power` might potentially need to be turned down at competition if we cause problems with our network

An example of typical settings:

![basicWireless.png](router-whr-g54s-wlan-settings.png)

## LAN Settings

These change from place to place. Our bots also change the same parts of their static wireless IP addresses.

Normally, the IP address of the router would be `192.168.176.100`, with Subnet Mask of `255.255.255.0` and available addresses from `192.168.176.1` for `99` addresses. DHCP should be enabled. For competition, the IP address may be expected to change and possibly the Subnet mask.

Below is an example of typical LAN settings.

![lanSettings2.png](router-whr-g54s-lan-settings.png)

## DHCP Settings

Robots use fixed IP addresses over ethernet, but use DHCP over wifi.

Configure the router with the following settings:

![Router DHCP settings](router-whr-g54s-dhcp-configuration.png)

MAC addresses may be copied from the [network configuration](NetworkConfiguration) page.
