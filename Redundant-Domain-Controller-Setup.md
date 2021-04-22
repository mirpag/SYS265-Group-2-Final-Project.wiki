## Redundant Domain Controller Setup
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