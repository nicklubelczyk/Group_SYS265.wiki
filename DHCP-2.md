## Description
This rocky machine is a redundant copy of the DHCP 1 server, using the same settings and same scope of 172.16.1.100-150.

## Network Info
```
Hostname: dhcp2-weaklink

LAN IP: 172.16.1.11

Subnet: 255.255.255.0

Gateway: 172.16.1.2

OS: Rocky Linux 7
```
## Service Status
This screenshot shows the running service of dhcpd, confirming it's status.
![](https://i.imgur.com/eyv0lSn.png)
## Configuration File
This is the dhcp.conf file found at /etc/dhcp/dhcpd.conf, which holds all our selected settings for dhcp. As you can see, this machine is labelled as the secondary dhcp server on the local network.
![](https://i.imgur.com/17ubGdf.png)