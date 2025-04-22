## Test 1
This test proves redundancy between the servers DC1 and DC2, as when we turn off DC1 in vcenter, the machine is still able to resolve dns. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![Test 1](https://i.imgur.com/Yq6U90D.png)

## Test 2
This test proves network connectivity for the machines wks1, wks2, dc1, dc2, and fw1. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![2](https://i.imgur.com/sKqidxO.png)

## Test 3
This test proves that the machines wks1 and wks2 are domain joined, because if they were local accounts it would stay DESKTOP instead of weaklink. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![3](https://i.imgur.com/44jvM9X.png)
![3.1](https://i.imgur.com/tka1Bd9.png)

## Test 4
This test proves that the workstation machines can get IPs dynamically from DHCP1 and DHCP2, as you can see from the DHCP Server ip address. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/i84m4Ty.png)

## Test 5
This test proves that when DHCP1 server is offline, DHCP2 is able to provide an IP to a workstation. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/gYmxVVi.png)![](https://i.imgur.com/TusGCCJ.png)

## Test 6
This test proves that the ansible controller (mgmt2) is configured and can connect to the machines dhcp2 and dhcp1 through SSH. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/4vHPj3G.png)

## Test 7
This test proves that Util has been successfully added to the domain and can be managed by mgmt1.If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/F70P9Gt.png)

## Test 8
The test proves that MGMT2 is an Ansible controller system that controls our entire domain, with the exception of Windows workstations and the firewall. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/cGkDN31.png)

## Test 9
This test shows the install of nginx on util using an ansible playbook. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![image](https://github.com/user-attachments/assets/510c0f22-7efa-4e13-ba51-77f29f3709a2)

## Test 10
The test below shows MGMT1, DC1, DC2, DFS1, DFS2 and our workstations represented in the Active Directory Infrastructure. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![image](https://github.com/user-attachments/assets/f658d60a-438b-433e-bf18-4a6d75f9068f)

## Test 11
The test below shows our created AD security group called linux-admins. We also show here that members of this group are able to sudo to root on linux systems. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![image](https://github.com/user-attachments/assets/19682faa-bbd1-44f6-a149-062b5ec822bd)
![image](https://github.com/user-attachments/assets/ea0bbef2-7114-436d-ac2e-dbd3495c219b)

## Test 12
The test below shows our Plex media server as a docker image, which hosts a copy of our milestone 1 video for playback. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/9IsSO5q.png)
![](https://i.imgur.com/3WYhwIi.png)

## Test 13
The test below shows our created Domain Group Policy that allows W1 + W2 to remote desktop between one another. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/AXb5cnO.png)

## Test 14
The test below shows our created Domain Group Policy that applies our corporate wallpaper to W1 + W2 + MGMT1. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/bet4iVJ.png)

## Test 15
The test below shows our created a Domain group policy that moved W1 and W2 user profiles and home directories to the DFS share. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/L83AKOm.png)

## Test 16
The test below shows the ansible playbook we used to install an apt-package, in our case we installed nmap. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/YpYXpXJ.png)

## Test 17
The test below shows the ansible playbook we used to install the a yum package, in our case we installed wget. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/LwUDw5g.png)

## Test 18
Test below shows the ansible playbook we used to add a new Linux local user. We chose the method to use a password. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![image](https://github.com/user-attachments/assets/6802e92e-7c4e-404b-9816-8726e1c2d2c5)
![image](https://github.com/user-attachments/assets/fa06b561-3873-49fd-b744-ce50faf3e17d)

## Test 19
The test below shows the ansible playbook we used to add a new Windows domain user remotely through ansible. If you want to see the test in action, watch our video [here](https://github.com/nicklubelczyk/Group_SYS265/wiki/Milestone-Videos)
![](https://i.imgur.com/KSCD40y.png)
![](https://i.imgur.com/MWD96yP.png)