## Description
Rocky linux machine in our environment that controls the issuing of IP addresses for the workstation machines using DHCP. The scope of IPs it issues is 172.16.1.100-150.

## Network Info
```
Hostname: dhcp1-weaklink

LAN IP: 172.16.1.10

Subnet: 255.255.255.0

Gateway: 172.16.1.2

OS: Rocky Linux 7
```
## Service Status
This screenshot shows the running service of dhcpd, confirming it's status.
![](https://i.imgur.com/SsgqJxX.png)

## Configuration File
This is the dhcp.conf file found at /etc/dhcp/dhcpd.conf, which holds all our selected settings for dhcp. As you can see, this machine is labelled as the primary dhcp server on the local network.
![](https://i.imgur.com/c1YprUj.png)