# **TITLE: View System User Account**

To view system User Account info, key file are involved:
- `/etc/passwd` – Stores user account information such as User ID (UID),Group ID (GID), user description, home directory and default shell readable by users.
- `/etc/shadow` – Stores encrypted user passwords, readble by only the root user.
- `/etc/group` – Stores group information and their members, readable by all users.
- `/etc/gshadow` – Stores secure group details.


### ***How to Execute***

`cat /etc/passwd `

![etc-user](images/etc-user.png) 

**NOTES:** 

- [x] Reads and output the entire user account list to the terminal
- [x] Useful for checking which users exist or inspecting system user details
- [x] Readable by all users but only editable by root or sudo users. 
- [x] Use command like `grep` to filter the output 

`cat /etc/passwd | grep /home`

![user-grep](images/user-grep.png) 
