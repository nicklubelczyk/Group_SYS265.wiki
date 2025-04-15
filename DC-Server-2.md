### Description
This our second Windows Server, running Server 2019 Core. The main purpose of this machine is to work as redundancy for DC1 in the event that it goes offline.

### Network Info
```
Hostname: dc2-weaklink

LAN IP: 172.16.1.13

Subnet: 255.255.255.0

Gateway: 172.16.1.2

OS: Windows Server 2019 Core
```
## Installing Windows Services
Here is the command we ran to install the windows server onto this machine. The rest of the configuration that pertains to the domain was done through the GUI on [mgmt1](https://github.com/nicklubelczyk/Group_SYS265/wiki/Management-Server-1), and you should refer to that wiki page for information about that process.
![](https://i.imgur.com/ygZLp9i.png)