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