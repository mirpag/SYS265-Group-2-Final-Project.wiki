## Firewall Setup
1. In the VM's network adapters, cable Network adapter 2 with your group LAN (Network adapter 1 should already be set to the class WAN). Power on the machine. 
1. Select `1` to reassign your Network Interfaces. `em0` will act as the WAN, while `em1` will act as the LAN. 
1. Now, select `2` to set your interface IP addresses. For your WAN interface --> Do not use DHCP. Your address will be set to `10.0.17.11`. You will be using a `/24` subnet mask. Do not worry about IPv6, or HTTP (we want to use HTTPS).
1. Select `2` again to set your interface IP addresses. For your LAN interface --> Do not use DHCP. Your address will be set to `172.16.1.2`. You will be using a `/24` subnet mask. You do not have an upstream LAN gateway. Do not worry about IPv6, or HTTP (we want to use HTTPS).
1. Move to one of your Windows 10 machines to finish the configuration. Login to the PfSense console.
1. Change the following defaults: `System Wizard: General information`. Change to the desired hostname (fw-group2), domain (group2), and primary DNS (8.8.8.8)
1. Change the following defaults: `System Wizard: Configure WAN interface`. RFC1918 Networks: Uncheck "Block private networks from entering via WAN"
1. Change the following defaults: `System/User Manager: Set Root Password`. Set your desired password.