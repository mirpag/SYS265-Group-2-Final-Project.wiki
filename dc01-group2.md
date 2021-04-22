## dc01-group2 Setup
1. Boot our Windows server and change the admin password.  
2. use `sconfig` and to set our ip address of `172.16.1.12`  
3. use `sconfig` to change the hostname to `dc01-group01`  
4. Install the ADDS Role by entering powershell and entering this command:  
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`  
5. Configure our domain with this powershell command:  
`Install-ADDSForest -DomainName group2.local`
6. Restart dc01  
7. After joining mgmnt01 to the domain, add dc01 as a managed server to mgmnt01