# Final Project

## Environment Setup


## Firewall
1. In the VM's network adapters, cable Network adapter 2 with your group LAN (Network adapter 1 should already be set to the class WAN). Power on the machine. 
1. Select `1` to reassign your Network Interfaces. `em0` will act as the WAN, while `em1` will act as the LAN. 
1. Now, select `2` to set your interface IP addresses. For your WAN interface --> Do not use DHCP. Your address will be set to `10.0.17.11`. You will be using a `/24` subnet mask. Do not worry about IPv6, or HTTP (we want to use HTTPS).
1. Select `2` again to set your interface IP addresses. For your LAN interface --> Do not use DHCP. Your address will be set to `172.16.1.2`. You will be using a `/24` subnet mask. You do not have an upstream LAN gateway. Do not worry about IPv6, or HTTP (we want to use HTTPS).
1. Move to one of your Windows 10 machines to finish the configuration. Login to the PfSense console.
1. Change the following defaults: `System Wizard: General information`. Change to the desired hostname (fw-group2), domain (group2), and primary DNS (8.8.8.8)
1. Change the following defaults: `System Wizard: Configure WAN interface`. RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
1. Change the following defaults: `System/User Manager: Set Root Password`. Set your desired password.
 
## Domain Controllers
### dc01-group2

1. Boot our Windows server and change the admin password.  
2. use `sconfig` and to set our ip address of `172.16.1.12`  
3. use `sconfig` to change the hostname to `dc01-group01  
4. Install the ADDS Role by entering powershell and entering this command:  
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`  
5. Configure our domain with this powershell command:  
`Install-ADDSForest -DomainName group2.local`
6. Restart dc01  
7. After joining mgmnt01 to the domain, add dc01 as a managed server to mgmnt01

### dc02-group2
1. Boot our Windows server and change the admin password.  
2. use `sconfig` and to set our ip address of `172.16.1.13`  
3. use `sconfig` to change the hostname to `dc02-group01  
4. use `sconfig` to set our dns server to dc01's ip of `172.16.1.12`  
5. use `sconfig` to join our domain.  
6. restart dc02  
7. After joining mgmnt01 to the domain, add dc02 as a managed server to mgmnt01  

### Redundant Domain Controller Setup  
1. Using server manager on mgmnt01, Install the Active Directory and Domain Services role on dc02   
2. Once the Install is finished, click `Promote this server to a domain controller` in the feature installation window  
3. Select `Add a domain controller to an existing domain and enter the domain `group2.local`  
4. Supply admin credentials by clicking the change box under where you enter the domain.  
5. Click next and enter the DSRM password  
6. Be sure that (DNS) and (GC) Capabilities is checked  
7. Click through the rest of the wizard and restart dc02  
8. On dc01 set the primary dns to be `127.0.0.1` and the secondary dns to be dc02's ip of `172.16.1.13`   
9. On dc02 set the primary dns to be `127.0.0.1` and the secondary dns to be dc01's ip of `172.16.1.12`  
10. Once that is done you now have redundant ADDS setup!  


## Management Servers
### MGMT1
1. Went to ethernet in the Settings to configure the static IP address.
2. Configured hostname through settings of computer.
3. In Server Manager, selected Add Features and Roles button. Added Remote Server tools, Active Directory tools, and DNS tools.
4. Created a new Domain through the Active Directory.
5. Created Domain User Accounts, one being a normal user and the other an admin user.
6. Added Domain Controllers to the Active Directory.
7. Added machines to DNS server

### MGMT2
1. Added user account
2. Created realmd.comf file in /etc to specify no automatic install
3. Installed packages samba-common-bin samba-libs, ssd-tools, krb5-user adcli box for Kerberos will pop up, specify domain
4. Ran sudo realm --verbose join GROUP2.LOCAL -user=group2-adm@GROUP2.LOCAL

## Workstations
### W1
1. Went to Ethernet in Settings to configure a static IP address.
2. Set DNS to point the correct machine (domain controller/server manager)
3. Configured hostname through settings of computer.
4. Join the network Domain through settings of computer.

### W2
1. Went to Ethernet in Settings to configure a static IP address.
2. Set DNS to point the correct machine (domain controller/server manager)
3. Configured hostname through settings of computer.
4. Join the network Domain through settings of computer.

## Linux Servers
### Redundant Linux DHCP
1. Enabled dhcp at startup and started the dhcp service: sudo systemctl enable dhcpd, sudo systemctl start dhcpd
2. Created/configured the /etc/dhcp/dhcpd.conf file for dhcp01 and dhcp02
3. Disabled selinux by going into vim /etc/selinux/config and set SELINUX=disabled, rebooted machine
4. Set firewall rules for both servers, added dhcp service and opened port 519/tcp, 519/udp, 520/tcp, 520/udp, and reloaded firewall
5. Installed bind and bind utils and dhcp: yum install bind bind-utils, yum install dhcp
6. Added those records to dns via mgmnt01
7. Set hostnames to dhcp01-group2 and dhcp02-group2
8. Set static ips 172.16.1.10 and 172.16.1.11 via nmtui
9. Set up users on both boxes with these commands: adduser group2, password group2, usermod -aG wheel group2


### Util
1. Set up IP address and hostnanme
2. Joined util to domain with realmd






