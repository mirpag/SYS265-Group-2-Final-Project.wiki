## dc02-group2 Setup
1. Boot our Windows server and change the admin password.  
2. use `sconfig` and to set our ip address of `172.16.1.13`  
3. use `sconfig` to change the hostname to `dc02-group01  
4. use `sconfig` to set our dns server to dc01's ip of `172.16.1.12`  
5. use `sconfig` to join our domain.  
6. restart dc02  
7. After joining mgmnt01 to the domain, add dc02 as a managed server to mgmnt01  