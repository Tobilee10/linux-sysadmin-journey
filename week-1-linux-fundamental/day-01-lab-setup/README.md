# **User and Group Management**

## **project Overview**
This project demonstrates linux user and group management in a multi-user server environment. It simulates real world system administration tasks such as creating users, managing groups, enforcing security policies, and auditing access.

**Objective:**
To create and manage Linux users and groups in a secure, scalable way while avoiding direct root usage.

**Background:**
In production environment,
- No one works as root
- Access is granted through users, groups, and sudo
- Root access must be tightly controlled
- Permission must scale as teams grow
**NB:**
Poor user management often leads to:
- Unauthorized access
- Security incidents
- Accidental system damage

```
System administrators must control who can access what and how.
```

Key files involved in user management:
- `/etc/passwd` – Stores user account information such as User ID (UID),Group ID (GID), user description, home directory abd default shell readable by users.
- `/etc/shadow` – Stores encrypted user passwords, readble by only the root user.
- `/etc/group` – Stores group information and their members, readable by all users.
- `/etc/gshadow` – Stores secure group details.

## Creating Users in Linux

To create a new user in Linux, use:

### `useradd` Command with default system shell
> syntax: `useradd` [option] **username**
Project task: create multiple users

```bash
sudo useradd -m Dele 
sudo useradd -m -s /bin/bash stephen
sudo useradd -m -s /bin/bash alexa 
```
![useradd](images/useradd.png)

> **cat /etc/passwd | grep /home --> This command verify the user creation**

![verify-user](images/verify-users.png)

> **NB: Without the sudo command, the user cannot be craeted.**
![user-error](images/useradd-error.png)

```
The most important options are:
-m --> create a home directory withthe name of the user
-d --> set custom directory path to the user
-s --> specify default shell
```

## **Set Users Password:** 

To set or change a user’s password:

>syntax: `sudo` `passwd` [option] **username**

    sudo passwd alexa
    sudo passwd stephen
    sudo passwd Dele

![set-user-passwd](images/set-users-passwd.png)

    sudo passwd -n 7 -x 30 alexa --> set passwd expiration date


```
The most important options are:
-s --> displays password status
-d --> delete password
-n --> set minimum password age
-x --> set maximum password age
-L --> lock user account
-U --> unlock user account
```

### **Deleting Users: userdel command**

we can delete an existing users with the `userdel` commad.
> syntax: **userdel** **username**

**sudo userdel alexa**
![userdel](images/userdel-alexa.png)

    Options:
    -r --> removes the home directory
    -f --> forces the removal of the user, even if they are logged in.

**NOTE:**

    In other to remove the home directory of the user,
    cd /home
    sudo rm -r /alexa --> deletes the home directory of the user
![remove-directory](images/remove-directory.png)

### **Changing User: usermod command**

we can modify users with the `usermod` command.
>syntax: **usermod** [option] **username**

```
The most important options
-c --> change user description
-s --> change default shell
-l --> change username
-l --> change home directory
-m --> moves the existing home directory into the new location
-g --> change primary group of the user
```


**`To modify the default shell of user stephen and it's description`**

- cat /etc/shells
![shell](images/shells.png)

- sudo usermod -s /bin/zsh -c 'phoebe' alexa
- sudo usermod -s /bin/zsh -l 'phoebe' alexa

![usermod](images/usermod.png)


## Creating group

syntax: groupadd [options] `groupname`
```
-g : option set custom GID
-G --> change secondary group
-aG --> add to secondary group
-n --> change the name of the group
```

> **NB: -a adds user to supplementary group without removing them from from the previous ones.**

**This will update /etc/group**

> groupadd -g 5000 developer
> groupadd -g 5001 DevOps
> groupadd -g 5002 administrator

![create-group](images/create%20group.png)
![verify group](images/verify-group.png)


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
