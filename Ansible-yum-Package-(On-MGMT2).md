## Downloading a yum package with ansible:

Using the `deployer` account, add a `yum_deploy.yml` file to the `/home/deployer/ansible-playbooks/linux` directory.

```
---
- hosts: linux_centos
  remote_user: group2
  become: yes
  become_method: sudo
  gather_facts: no
  connection: ssh
  tasks:
   - name: Install the latest version of Apache
     yum:
       name: httpd
       state: latest
```

`:wq` to save. 

Run the playbook with the following command: `ansible-playbook -i linux-inventory.txt ansible-playbooks/linux/yum_deploy.yml -u group2-adm@group2.local -kK -v`

Specify the inventory file with `-i`, user with `-u`, connection password with `-k`, privilege escalation password with `-K` 