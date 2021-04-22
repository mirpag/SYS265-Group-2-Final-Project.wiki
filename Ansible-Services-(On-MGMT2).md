1. Make sure you are logged in as the deployer user then, pull the node exporter image from ansible galaxy: `ansible-galaxy install cloudalchemy.node_exporter -p roles/`
2. Then pull my github repo with the playbooks: `git clone https://github.com/fearherbs1/ansible-playbooks.git`
3. edit the `ansible-playbooks/linux/node_exporter.yml` file and change the hosts to our util group in our linux inventory file, the file should look like this:
```   
---
- name: node exporter sys265
  hosts: linux_util
  roles:
  - cloudalchemy.node_exporter
```
4. run the playbook on our hosts to install node exporter: `ansible-playbook -i linux-inventory.txt ansible-playbooks/linux/node_exporter.yml`
5. once our playbook finishes we should be able to see node exporter exporting system logs to `http://util-group2:9100`

![Node Exporter Playbook Success](https://trello-attachments.s3.amazonaws.com/606f1bbf3d51ee88a82b8618/606f1dcc63f4bc758da55131/b5ed68da2d39b055e856356195441d71/image.png)
![Node Exporter Working](https://trello-attachments.s3.amazonaws.com/606f1dcc63f4bc758da55131/907x656/8a9db15f7659c27889029df4f15a3656/image.png)
