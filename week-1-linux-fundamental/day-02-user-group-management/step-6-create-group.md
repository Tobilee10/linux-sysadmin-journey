# TITLE: Create Group

Groups help organize users and manage permissions collectively, making it easier to control access to files and resources

> syntax: `groupadd` [options] `groupname`

### ***How to Execute***

**This will update /etc/group**

> sudo groupadd -g 5000 developer
> sudo groupadd -g 5001 DevOps
> sudo groupadd -g 5002 administrator

![create-group](images/create%20group.png)
![verify group](images/verify-group.png)

**NOTES:**
- [x] Run the groupadd command with sudo privileges to add the groups.
- [x] It is needed because creating groups modifies system files requiring admin rights.

### adding users to group

**adduser** [username] [groupname]

    sudo adduser stephen DevOps
    sudo adduser Dele administrator
    sudo adduser phoebe developer

![add-user](images/add-user.png)
![verify](images/verify-adduser.png)

### remove user from group
deluser [username] [groupname]

    deluser phoebe developer
![delete](images/deluser.png)


### modifying groups and users

**syntax: usermod -aG [groupname] [username]**

`This command add Dele to the developer and DeveOps group
sudo usermod -aG developer, DevOps Dele`
![add-dele-groups](images/dele-supplement.png)

`This command modify the developer group name to programmer
sudo groupmod -n programmer developer`
![rename group](images/rename%20group.png)

### Deleting Groups

groupdel [groupname]

sudo groupdel programmer
sudo groupdel DevOps

![delete group](images/delete%20group.png)

**NOTES:**

- [x] Run the delgroup command with sudo privileges to remove the group `programmer and DevOps` .
- [x] This command removes only the group, not any user account named `programmer or DevOps`.
- [x] Ensure no usershave the group name as their primary primary group before deleting, or you may cause permission issues.
- [x] Use `getent` `group DevOps` to verify if the group existbefore attempting deletion
 