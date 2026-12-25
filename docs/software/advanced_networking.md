---
title: Advanced Networking Software Options
description: Description of DietPi software options related to networking
---

# Advanced Networking

## Overview

- [**WiFi HotSpot - Turn your device into a wireless hotspot/access point**](#wifi-hotspot)
- [**Tor HotSpot - Optional: Routes all WiFi HotSpot traffic through the Tor network**](#tor-hotspot)
- [**HAProxy - High performance TCP/HTTP load balancer**](#haproxy)
- [**Avahi-Daemon - Zero configuration DNS service for the local network**](#avahi-daemon)
- [**frp - Reverse Proxy**](#frp)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## WiFi HotSpot

The WiFi HotSpot package turns your device into a wireless hotspot/access point. This allows other wireless devices to connect and share the Internet connection.

![DietPi WiFi hotspot WiFi](../assets/images/dietpi-software-advanced-networking-wifihotspot.png){: width="550" height="345" loading="lazy"}

Since DietPi v10.10, the hotspot is set up and managed by [`dietpi-network`](../dietpi_tools/system_configuration.md#dietpi-network). Installing the WiFi HotSpot via `dietpi-software` turns your WiFi interface into a hotspot, with `hostapd` as access point, the lightweight BusyBox `udhcpd` as DHCP server, and firewall rules to forward the traffic of hotspot clients to your other networks.

=== "Requirements"

    The requirements are:

    - 1x network connection with Internet access, usually Ethernet (LAN)
    - 1x supported USB WiFi adapter or onboard WiFi, which supports the access point (AP) mode. This depends on the WiFi chip and its driver.

    To check whether your WiFi adapter supports the AP mode, install the `iw` package and look for `AP` in the list of supported interface modes:

    ```sh
    apt install iw
    iw list | grep -A10 'Supported interface modes'
    ```

    If `hostapd` fails to start with the error `nl80211: Could not configure driver mode`, the driver does not support the AP mode. This is e.g. the case for `RTL8188EUS` adapters with the `rtl8xxxu` driver of current Linux kernels.

=== "Initial connection credentials"

    Use the following credentials to initially connect devices to your hotspot:

    - SSID = `DietPi-HotSpot`
    - Access Key = `dietpihotspot`

    When the WiFi HotSpot is installed via `dietpi-software` in an interactive console, you are asked for SSID and key, with the above as defaults. For automated installs, they can be set via `SOFTWARE_WIFI_HOTSPOT_SSID` and `SOFTWARE_WIFI_HOTSPOT_KEY` in `/boot/dietpi.txt`.

    These settings are used for the initial setup only. Once applied, the key is removed from `/boot/dietpi.txt`, as it is stored in `/etc/hostapd/hostapd.conf`, which is accessible by root only. Use `dietpi-network` to change the settings later.

=== "Change hotspot settings"

    <h3>Change WiFi settings (SSID/Key/Channel)</h3>

    Once installed, you can change the WiFi HotSpot settings at any time:

    1. Run `dietpi-network`
    2. Select the WiFi interface of your hotspot, e.g. `wlan0`
    3. Change **SSID**, **Key** (8 to 63 characters), **Frequency** (2.4 or 5 GHz), **Channel** and the WiFi standards **802.11n/ac/ax** (WiFi 4/5/6). With **State**, you can turn the hotspot on or off.
    4. Select **Apply** to apply the changes.

    It is highly recommended to set the WiFi country code to your country, via **Country** in the same menu. Depending on your country regulations, this could allow for further channels and increased power output (range) for the hotspot.

    The same can be done on the command line, e.g.:

    ```sh
    dietpi-network apply wlan0 --ssid 'My-HotSpot' --key 'my-secret-key' --channel 6
    ```

    <h3>Change hotspot subnet address</h3>

    The WiFi hotspot offers the WiFi clients IP settings within a certain IP subnet (see lower part of graphics):

    ![DietPi WiFi hotspot structure](../assets/images/dietpi-software-advanced-networking-wifihotspot-address-setting.png){: width="550" height="345" loading="lazy"}

    The default values for these subnet settings are:

    - IP address of WiFi hotspot: 192.168.**42.1**
    - Subnet mask: 255.255.255.0 (`/24`)
    - DHCP range: 192.168.**42.2** .. 192.168.**42.254**

    To change the subnet, change the static IP address of the WiFi interface in `dietpi-network`, or via command line, e.g.:

    ```sh
    dietpi-network apply wlan0 --ip 192.168.43.1/24
    ```

    The DHCP address range, the router address announced to clients, and the firewall rules are adjusted automatically. The DHCP range covers the larger part of the subnet below or above the hotspot IP address, up to 254 addresses.

    !!! warning "Tor HotSpot"
        If you use the [Tor HotSpot](#tor-hotspot), adjust the IP address `192.168.42.1` in `/etc/tor/torrc` as well, and restart Tor via `systemctl restart tor`.

=== "DHCP server settings"

    The DHCP server settings are stored in `/etc/udhcpd.conf`. Interface, address range, subnet and router address are updated by `dietpi-network` when applying hotspot settings. All other changes are preserved. All available options are described in the man page: <https://manpages.debian.org/udhcpd.conf>

    After editing the file, restart the DHCP server to apply the changes:

    ```sh
    systemctl restart udhcpd
    ```

    <h3>Change DHCP lease time settings</h3>

    The DHCP lease time denotes the time how long an IP address is bound to a DHCP client: DHCP-assigned IP addresses are typically not permanent and expire after a certain time. This time is called *DHCP lease time*.  
    This lease time can be set, so that an IP address is not dedicated to a device forever and is available for other devices too, when needed.

    The lease time is set in seconds via the entry `opt lease` in `/etc/udhcpd.conf`. The default is 43200 seconds (12 hours). Depending on the usage situation of the WiFi hotspot, a different setting might fit better.  
    Typical good practice values are:

    - Internet cafe: 1 hour resp. 3600 seconds
    - Guest networks in an office: 8 hours resp. 28800 seconds
    - Wireless devices at trusted networks / at home: 24 hours .. 1 week resp. 86400 .. 604800 seconds
    - (Cable connected devices / LAN: 8 days resp. 691200 seconds)

=== "Firewall and forwarding"

    The traffic of hotspot clients is forwarded to all other networks of your device, e.g. Ethernet, a second WiFi interface or a VPN, with network address translation (NAT). The needed `iptables` rules are stored in `/etc/iptables.ipv4.nat` and `/etc/iptables.ipv6.nat`, and applied when the WiFi interface is brought up.

    These files are regenerated whenever hotspot settings are applied via `dietpi-network`, hence manual changes are lost then. Add own firewall rules in a separate place instead.

=== "Diagnosis"

    The status of the WiFi hotspot can be evaluated with these commands:

    ```sh
    systemctl status hostapd udhcpd
    ```

    ```sh
    journalctl -u hostapd -u udhcpd -u ifup@wlan0
    ```

    The DHCP leases, i.e. the connected clients and their IP addresses, can be shown with the commands below. The first one makes `udhcpd` write its current leases to the lease file, which it otherwise does every 2 hours only.

    ```sh
    systemctl kill -s USR1 udhcpd
    dumpleases -r
    ```

=== "Combine with AdGuard Home resp. Pi-hole"

    The WiFi HotSpot can be combined with AdGuard Home resp. Pi-hole. To do this, the DHCP server needs to know the IP address of the Ad-Blocker system and announces it as the DNS server for the WiFi clients.

    The corresponding file is `/etc/udhcpd.conf`, the entry `opt dns` has to be set to your Ad-Blocker IP address. By default, it contains the Quad9 DNS servers:

    ```
    opt dns 9.9.9.9 149.112.112.112
    ```

    Examples:

    1. AdGuard Home or Pi-hole runs on the same DietPi system as the WiFi HotSpot. Use the hotspot IP address:

        ```
        opt dns 192.168.42.1
        ```

    1. Pi-hole runs in the subnet the (superimposed) LAN connection belongs to, e.g. with IP address 192.168.178.2:

        ```
        opt dns 192.168.178.2
        ```

    1. Pi-hole runs on another device in the subnet of the WiFi hotspot, e.g. with IP address 192.168.42.250. Assure that it always gets this address, via a static lease with its MAC address, e.g. `static_lease 00:11:22:33:44:55 192.168.42.250`:

        ```
        opt dns 192.168.42.250
        ```

    Restart the DHCP server afterwards via `systemctl restart udhcpd`. Connected clients use the new DNS server once they renewed their DHCP lease, e.g. after reconnecting to the hotspot.

=== "Update from older DietPi versions"

    Before DietPi v10.10, the WiFi HotSpot used the ISC DHCP Server, which has been removed from Debian Forky. Existing hotspots are migrated to `udhcpd` the next time hotspot settings are applied via `dietpi-network`. To do this right away, run:

    ```sh
    dietpi-network apply wlan0
    ```

    The previous DHCP server config `/etc/dhcp/dhcpd.conf` is not migrated. If you changed settings there, like the DNS servers or the lease time, apply them to `/etc/udhcpd.conf` afterwards.

***

YouTube video tutorial (German language): [Raspberry Hotspot: Internet Sperren umgehen mit eigenen WiFi Hotspot unter DietPi (für alle Geräte)](https://www.youtube.com/watch?v=3ZROq90tM_s){:class="nospellcheck"}

## Tor HotSpot

The Tor HotSpot package turns your device into a WiFi HotSpot/Access Point with Tor routing. All WiFi HotSpot traffic for all connected WiFi devices will be routed through the Tor network.  
This is perfect for users requiring anonymity and privacy.

It also Installs:

- [WiFi HotSpot](#wifi-hotspot)

![DietPi WiFi hotspot tor](../assets/images/dietpi-software-advanced-networking-torhotspot.png){: width="550" height="308" loading="lazy"}

=== "Requirements"

    The requirements are:

    - 1x Ethernet connection
    - 1x Supported USB WiFi adapter or onboard WiFi. This may vary depending on device and available WiFi drivers/modules. However, common adapters (e.g.: Atheros) should be fine.

=== "Connection credentials"

    These are identical to the [WiFi HotSpot credentials](#wifi-hotspot).

=== "Verification"

    To verify that the traffic is being routed through Tor you can check the following:  
    On the connected WiFi device, go to the following URL: <https://check.torproject.org>

=== "View logs"

    Tor service logs can be viewed with the following command:

    ```sh
    journalctl -t tor
    ```

***

Wikipedia: <https://wikipedia.org/wiki/Tor_(anonymity_network)>  
YouTube video tutorial: [DietPi Tor Hotspot Setup on Raspberry Pi 3 B Plus](https://www.youtube.com/watch?v=rik-ABzSoHM)

## HAProxy

HAProxy, which stands for High Availability Proxy, is a popular open source software TCP/HTTP Load Balancer and proxy solution. Its most common use is to improve the performance and reliability of a server environment by distributing the workload across multiple servers (e.g. web, application, database).

It is best suited for high traffic web sites and powers quite a number of the world's most visited ones: GitHub, Imgur, Instagram, and Twitter. It has become the de-facto standard open-source load balancer, and it is often deployed by default in cloud platforms.

![HAProxy statistics web page](../assets/images/dietpi-software-advanced-networking-haproxy2.jpg "HAProxy statistics web page"){: width="1898" height="650" loading="lazy"}

!!! warning "This software title is recommended ONLY for advanced users!"

=== "Quick start"

    After installation, you need to manually modify the `haproxy.cfg` to best fit your network requirements. Check the configuration manual [here](https://docs.haproxy.org/).

    ```sh
    systemctl stop haproxy
    nano /etc/haproxy/haproxy.cfg
    systemctl start haproxy    
    ```

=== "Access to the web interface"

    The stats web interface is accessible via port **1338**:

    - URL = `http://<your.IP>:1338`
    - Prometheus metrics = `http://<your.IP>:1338/metrics`
    - Username = `admin`
    - Password = `<yourGlobalSoftwarePassword>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

    !!! hint "This installation was made possible by Jerome Queneuder, who provided the methods for compiling and installation."

=== "Load balancing"

    The simplest way to load balance network traffic to multiple servers is to use layer 4 (transport layer) load balancing. Load balancing this way will forward user traffic based on IP range and port.

    ![Layer 4 load balancing pictogram](../assets/images/dietpi-software-advanced-networking-layer4.jpg "HAProxy load balancing"){: width="690" height="248" loading="lazy"}

    The user accesses the load balancer, which forwards the user’s request to the web-backend group of backend servers. Whichever backend server is selected will respond directly to the user’s request.

    Help text extracted from the tutorial: [An Introduction to HAProxy and Load Balancing Concepts](https://www.digitalocean.com/community/tutorials/an-introduction-to-haproxy-and-load-balancing-concepts)

=== "High availability"

    A high availability (HA) setup is an infrastructure without a single point of failure. It prevents a single server failure from being a downtime event by adding redundancy to every layer of your architecture. A load balancer facilitates redundancy for the backend layer (web/app servers), but for a true high availability setup, you need to have redundant load balancers as well.

    Here is a diagram of a basic high availability setup:
    ![Animated high availability setup diagram](../assets/images/dietpi-software-advanced-networking-high-availability.gif "HAProxy high availability"){: width="1200" height="577" loading="lazy"}

    Help text extracted from the tutorial: [An Introduction to HAProxy and Load Balancing Concepts](https://www.digitalocean.com/community/tutorials/an-introduction-to-haproxy-and-load-balancing-concepts)

***

Website: <https://www.haproxy.org/>  
Official documentation: <https://docs.haproxy.org/>

## Avahi-Daemon

Avahi is a Zeroconf networking implementation, offering DNS Service Discovery for a local network.  
It is an open source implementation of DNS Service Discovery (DNS-SD) over Multicast DNS (mDNS), commonly known as and compatible with **Apple Bonjour**.

Avahi is often used for a simple name resolution of a host on a local network (e.g. accessing a host via `<hostname>.local`).  
More generally it enables programs to publish and discover services and hosts running on a local network.

![Avahi logo](../assets/images/dietpi-software-advanced-networking-avahi-logo.png){: width="200" height="150" loading="lazy"}

=== "Client access"

    To listen and resolve hostnames distributed via mDNS, Linux systems need to have a package installed (`libnss-mdns`). This can be achieved via

    ```sh
    apt install libnss-mdns
    ```

    **Access example:**  
    A DietPi server running the installed Avahi daemon has the hostname `dietpi-srv`. On a client system (where the mDNS tools are installed), the server can then be accessed via the address `dietpi-srv.local`.

=== "Configuration Files"

    The main configuration is defined by the configuration file `avahi-daemon.conf`, see the [`avahi-daemon.conf` man page](https://manpages.debian.org/bookworm/avahi-daemon/avahi-daemon.conf.5.en.html) for further details.

    - Config directory: `/etc/avahi`
    - Config file: `/etc/avahi/avahi-daemon.conf`

=== "View logs"

    Avahi daemon service logs can be viewed with the following command:

    ```sh
    journalctl -u avahi-daemon
    ```

    There are also some tools available to monitor resp. diagnose Avahi. See [Avahi utilities](https://wiki.debian.org/Avahi#Avahi_Utilities) for more details.

***

Official website: <https://avahi.org/>  
Avahi daemon man page: <https://manpages.debian.org/avahi-daemon>  
Configuration file man page: <https://manpages.debian.org/avahi-daemon.conf>  
Avahi tools: <https://wiki.debian.org/Avahi#Avahi_Utilities>  
Source code: <https://github.com/avahi/avahi>

## frp

A fast reverse proxy, helping you to expose a local server behind a NAT or firewall to the Internet. It supports more protocols, naming a few: TCP, UDP, HTTP(S), and also P2P connect mode.

=== "Access to web services"

    Aside from proxies, frp also has a few dashboards that you can use to monitor it.

    - Admin UI (Client): `http://<your.IP>:7400`
    - Dashboard (Server): `http://<your.IP>:7500`
        - User name: `admin`
        - Password: `<yourGlobalSoftwarePassword>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration Files"

    Depending on whether you have installed as client, server, or both, there will be only the configuration files for that component.

    - Client: `/etc/frp/frpc.toml`
    - Server: `/etc/frp/frps.toml`

    Note: You will need `root` access to edit these files. You can also edit the _client_ configuration file using Admin UI.

    The configuration files structure can be read beginning this page: <https://gofrp.org/en/docs/features/common/configure/>  
    The configuration file can be validated in advance by executing `frpc verify -c /etc/frp/frpc.toml` or `frps verify -c /etc/frp/frps.toml`.

***

Official website: <https://gofrp.org/>  
Official documentation: <https://gofrp.org/en/docs/>  
Source code: <https://github.com/fatedier/frp>

[Return to the **Optimised Software list**](../software.md)
