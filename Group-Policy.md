1. Added Group Policy Manager to MGMT01 (Add Roles and Features button in Server Manager)
2. Created new OU for Windows Computers (W1, W2, and MGMT01) and an internal OU for the Workstations specifically (W1 and W2)
3. Added Domain Users group2 and group2-adm to Remote Users group
4. Added Remote Users to security group of new policy (Remote Desktop)
5. Added Restricted users Remote Users and group2 (normal Domain user)
6. Added users to allow Remote Desktop to other computers.
7. Successful Remote Access from W1 to W2 as the normal domain user.
8. Created a share specifically for Wallpapers
9. Found an image to use as Wallpaper
10. Created group policy that applies Wallpaper (User Config -> Admin Template -> Desktop -> Desktop -> Desktop Wallpaper) and activates Loopback (Computer Config -> Admin Template -> System -> Group Policy -> enable Loopback).
11. Successful application of wallpaper to W1, W2, and MGMT1 computers through group policy.
------------------Folder Redirection Documentation--------------------
12. Create a new global security group called `Folder Redirection Users`
13. Add the group2 and the group2-adm users to this group
14. Open group policy management on mgmt 01 and create a new group policy under group2.local
15. Right click the gpo and unlick `linked enabled` we will re enable this when we are done
16. Select the GPO. Select Scope > Security Filtering > Authenticated Users, and then select Remove to prevent the GPO from being applied to everyone.
17. Click add and select the `Folder Redirection Users` group we created earlier
18. Click add and select the `Folder Redirection Users` group we created earlier
```
IMPORTANT!

Open file share settings on mgmt01 within server manager and do this for the `dfs1-usr-folders`, `dfs2-usr-folders`, and `dfs-usr-folders` shares

Right click the share and click properties
click permissions
Click customize permissions
On both the permissions and share tab add the `Folder Redirection Users` group and give full access
```
19. Right click to edit the gpo we just created
20. In the Group Policy Management Editor window, navigate to User Configuration > Policies > Windows Settings > Folder Redirection.
21. 
```
For the following folders Right click them click properties and select `Basic - Redirect everyone’s folder to the same location.`

Select `Create a folder for each user under the group path`

then for the root path enter `\\group2.local\dfs-usr-folders\dfs-usr-folders\users$`

Then select the Settings tab, and in the Policy Removal section, select `Redirect the folder back to the local userprofile location when the policy is removed`

Folders:
`AppData(Roaming)`
`Desktop`
`Start Menu`
`Documents`
`Pictures`
`Music`
`Videos`
`Favorites`
`Contacts`
`Downloads`
```

22. Close the group policy management editor and re enable the policy by clicking `link enabled`
23. Test folder redirection by issuing `gpupdate /force` on a workstation and signing into our group2 user
24. Now if you right click desktop for example and click properties, the location should be on the dfs share

![Proof of Folder Redirection Working](https://trello-attachments.s3.amazonaws.com/606f1bbf3d51ee88a82b8618/606f1dd96e280367e3e960a5/832ee2ef01ffa29c4c2ec43b1f7e52f0/image.png)











