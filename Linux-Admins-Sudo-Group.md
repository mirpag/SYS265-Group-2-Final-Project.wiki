### # ### Creating a security group
1. In Active Directory, create a new group (Right click --> New --> Group)
2. Name the group `linux-admins`. `Universal` for Group Scope, `Security` for Group Type
3. Add your members within the `Properties` tab, remember to click `add`
4. Add users to the Security Group

5. Added a linux-adm user to Active Directory, made the user part of the linux-admins group
6.(Done while using util) Under `champuser`, run `sudo vi /etc/sudoers`. Add the following to the file under the `%wheel` line: `%linux-admins@group2.local ALL=(ALL) ALL`
7. You can now run `sudo -s` to run commands as root

![1](https://trello-attachments.s3.amazonaws.com/60818a97ea5292419f7ce989/495x59/3262ad1fdf9206e7b0882b1812702e9c/image.png)

![2](https://trello-attachments.s3.amazonaws.com/60818a97ea5292419f7ce989/488x66/81a575307276585e3453a85fb01870a2/image.png)

