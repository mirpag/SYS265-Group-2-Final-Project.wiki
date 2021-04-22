## Ansible Controller and Nodes (On MGMT2)
1. On every linux machine, including controller, added a user named deployer and allowed it to sudo without a password
2. Installed ansible on our controller: `sudo apt install ansible sshpass python3-paramiko`
3. Generated a ssh key: `ssh-keygen -t rsa -C "ansible deployer ssh key"`
4. Copied key to all of our linux systems using this command: `sudo ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@{IP OR HOSTNAME HERE}`
5. Created a inventory file with all of our linux nodes: `vim linux-inventory.txt`
6. Tested that we can ping all of our linux nodes: `ansible all -m ping -i linux-inventory.txt`
7. Added this file to our path with our inventory files to allow us to ssh to our windows boxes: `vim windows-inventory.txt`
8. Install openssh via an admin powershell prompt: `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`, `Start-Service sshd`, `Set-Service -Name sshd -StartupType 'Automatic'`
9. Set it so powershell is our default prompt when we ssh in with these 2 commands:
```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
10. Set up our windows ansible inventory file: `vim windows-inventory`
11. Tested our connection: `ansible windows -i windows-inventory.txt -m win_ping -u group2-adm@group2.local --ask-pass`

![Ansible Linux Success](https://trello-attachments.s3.amazonaws.com/606f1d8af0bcd2547e876e0b/676x664/5329fc03f1c8005c368ad82ddffd574b/image.png)
![Ansible Windows Success](https://trello-attachments.s3.amazonaws.com/606f1d8af0bcd2547e876e0b/943x440/00933c1156f60623d928d353b0ef6db7/image.png)