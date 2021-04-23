1. Added Group Policy Manager to MGMT01 (Add Roles and Features button in Server Manager)
2. Created new OU for Windows Computers (W1, W2, and MGMT01) and an internal OU for the Workstations specifically (W1 and W2)
3. Added Domain Users group2 and group2-adm to Remote Users group
4. Added Remote Users to security group of new policy (Remote Desktop)
5. Added Restricted users Remote Users and group2 (normal Domain user)
6. Added users to allow Remote Desktop to other computers.
7. Successful Remote Access from W1 to W2 as the normal domain user.
8. Created a Shared folder for use as Wallpaper storage (and access) between MGMT01 and the Workstations.
9. After adding an image to shared folder, created a group policy in Windows Computers OU to apply wallpaper to MGMT01 and Workstations.
10. Configurations are as follows: User Config -> Admin Template -> Desktop -> Desktop -> Desktop Wallpaper and Computer Config -> Admin Template -> System -> Group Policy -> enable Loopback.
11. Successfully applied Wallpaper to MGMT01 and Workstations.