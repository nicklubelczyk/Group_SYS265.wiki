## Description
This is 1 of our windows Server Machines, running our Distributed File System service (secondary to DFS1). This works a redundant service of DFS1, so that group policy and the file server will persist even if one of the DFS machines were down.

## Network Info
```
Hostname: DFS2-weaklink

LAN IP: 172.16.1.17

Subnet: 255.255.255.0

Gateway: 172.16.1.2

OS: Windows Server Core 2019
```

## Replication
This shows that we have replication for Distributed File System service between the 2 redundant machines.
![](https://i.imgur.com/8JjdwRY.png)
![](https://i.imgur.com/la6BXvJ.png)