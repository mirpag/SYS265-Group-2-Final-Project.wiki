## Adding an apt Package with Ansible:

Using the `deployer` account, add a `add_apt_package.yml` file to the `/home/deployer/ansible-playbooks/linux` directory.

```
---
- hosts: linux_ubuntu
  remote_user: deployer
  become: yes
  become_method: sudo
  gather_facts: no
  connection: ssh
  tasks:
   - name: Install the latest version of cowsay
     apt:
       name: cowsay
       update_cache: yes 
```

`:wq` to save. 

Run the playbook with the following command: `ansible-playbook -i linux-inventory.txt ansible-playbooks/linux/add_apt_package.yml -u deployer -kK -v`

Specify the inventory file with `-i`, user with `-u`, connection password with `-k`, privilege escalation password with `-K` 