## MGMT2 Setup
1. Configure the static IP address: `cd /etc/netplan`. Edit the file `sudo vi 00-installer-config.yaml`. Add your IP address, default gateway, and dns server(s).
2. Change the hostname: Run the command `sudo vi /etc/hostname` and change the file to reflect the new hostname (ours was mgmt2-group2)
3. Add a sudo user: Use the command `adduser`. This will create the /home directory for the user, while using `useradd` will not. Configure the password, and then add the user to the sudo group using the `usermod` command.
4. `cd /etc`. Created realmd.conf file in /etc to specify no automatic install `sudo vi /etc/realmd.conf`. The file will look like this:
```   
    [service]
    automatic-install = no
```
5. Installed packages `samba-common-bin samba-libs, ssd-tools, krb5-user adcli` box for Kerberos will pop up, specify domain
6. Ran `sudo realm --verbose join GROUP2.LOCAL -user=group2-adm@GROUP2.LOCAL`
7. Confirm that you have joined the domain with `realm list`.

_Note: Ubuntu 20 needs you to specify your domain in all caps when running the domain join command. Otherwise, this will not work_
