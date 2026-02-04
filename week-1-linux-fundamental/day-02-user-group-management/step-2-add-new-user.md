# TITLE: Creating New Users 

To create a new user in Linux, use:
### `useradd` Command with default system shell
> syntax: `sudo` **`useradd`** [option] `username`

### ***How to Execute***

```bash
sudo useradd -m -s /bin/bash Dele 
sudo useradd -m -s /bin/bash stephen
sudo useradd -m -s /bin/bash alexa 
```
![useradd](images/useradd.png)

> **cat /etc/passwd | grep /home --> This command verify the user creation**

![verify-user](images/verify-users.png)


**NOTES**
- [x] You need administrative privileges (sudo) to create new users because it modifies system-wide configurations.
- [x] The new user will have a home directory and a shell created by default with the -m and -s parameters.

```
The most important options are:
-m --> create a home directory withthe name of the user
-d --> set custom directory path to the user
-s --> specify default shell
```

> **NB: Without the sudo command, the user cannot be created.**
![user-error](images/useradd-error.png)
