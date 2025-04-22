| # | Requirement | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. |[1](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-1), [3](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-3)|
| 1.1 | Connectivity test for Milestone 1. WKS1, WKS2, and MGMT1 should be able to get to internet resources via firewall. |[2](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-2)|
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. |[4](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-4), [5](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-5)|
| 2.1 | Prove redundancy of DHCP services to your LAN. |[4](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-4), [5](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-5)|
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |[8](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-8)|
| 3.1 | The ansible controller and nodes are configured, which includes mgmt2, dhcp1, and dhcp2. |[6](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-6) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook. |[9](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-9)|
| 4.1 | Prove Util is domain joined using realm. |[7](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-7) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all Windows systems to the domain and at least one of your Linux systems. |[10](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-10)|
| 6 | Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). |[11](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-11)|
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) |[12](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-12)|
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. |[13](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-13)|
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |[14](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-14)|
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. |[15](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-15)|
| 11 | Use Ansible to install an apt-package. |[16](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-16)|
| 12 | Use Ansible to install a yum package. |[17](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-17)|
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. |[18](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-18)|
| 14 | Use Ansible to add a new Windows domain user. |[19](https://github.com/nicklubelczyk/Group_SYS265/wiki/RVTM-Tests#test-19)|