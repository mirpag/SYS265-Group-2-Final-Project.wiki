## Adding a local Linux User with ansible:

Using the `deployer` account, add a `linux_users.yml` file to the `/home/deployer/ansible-playbooks/linux` directory.

```
---
- hosts: linux_util
  remote_user: group2
  become: yes
  become_method: sudo
  gather_facts: no
  connection: ssh
  tasks:
   - name: Add user "sysadmin" to remote server
     user:
       name: sysadmins
       comment: "Local user"
       uid: 2001
       shell: /bin/bash
       generate_ssh_key: yes
       ssh_key_bits: 2048
       ssh_key_file: .ssh/id_rsa
```

`:wq` to save. 

Run the playbook with the following command: `ansible-playbook -i linux-inventory.txt ansible-playbooks/linux/linux_user.yml -u group2-adm@group2.local -kK -v`

Specify the inventory file with `-i`, user with `-u`, connection password with `-k`, privilege escalation password with `-K` 

![image](https://user-images.githubusercontent.com/70721251/116571308-f7479d00-a8d8-11eb-81c0-267ef088178a.png)

![image](https://user-images.githubusercontent.com/70721251/116571380-062e4f80-a8d9-11eb-84c5-e19e6085e163.png)

The user will now be added to the specified host

![image](https://user-images.githubusercontent.com/70721251/116571936-8654b500-a8d9-11eb-8bac-5f0d5530f110.png)

## Adding a Windows Domain User with Ansible:
Using the deployer account, edit the `windows-inventory.txt` file. We will be adding [windows_mgmt] for our hosts.

```
[windows]
mgmt01-group2
dfs01-group2
dfs02-group2
dc01-group2
dc02-group2
[windows_mgmt]
mgmt01-group2
[windows:vars]
ansible_shell_type=powershell
```

Now, add a windows_domain_users.yml file to the /home/deployer/ansible-playbooks/windows directory.

```
---
- hosts: [windows-mgmt]
  remote_user: group2-adm@group2.local
  become: yes
  become_method: runas
  become_user: group2-adm@group2.local
  gather_facts: no
  connection: ssh
  tasks:
   - name: Ensure user is present
      win_domain_user:
         name: DomainUser1
         password: desiredpassword
         domain_username: GROUP2\group2-adm
         domain_password: domainpassword
         state: present
         groups:
            - Domain Users

   - name: Ensure user is created and use custom credentials to create the user
      win_domain_user:
          name: DomainUser1
          password: desiredpassword
          state: present
          domain_username: GROUP2\group2-adm
          domain_password: domainpassword

   - name: Ensure user bob is present in OU ou=Users,dc=domain,dc=local
      win_domain_user:
          name: DomainUser1
          password: desiredpassword
          state: present
          path: ou=User,dc=domain,dc=local
          groups:
              - Domain User
```

`:wq` to save.

Run the playbook with the following command: `ansible-playbook -i windows-inventory.txt ansible-playbooks/windows/windows_domain_users.yml -u group2-adm@group2.local -kK`

Specify the inventory file with -i, user with -u, connection password with -k, privilege escalation password with -K

![image](https://user-images.githubusercontent.com/70721251/116571153-d2532a00-a8d8-11eb-880d-572ad38a82c3.png)

Refresh Active Directory Users and Computers. Now, the user will now be added to AD on mgmt01-group2.

![image](https://user-images.githubusercontent.com/70721251/116571048-bd769680-a8d8-11eb-9797-343980685057.png)
