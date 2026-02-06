# **TITLE: Create and Change Ownership of a File**

> `syntax:` **chown** `username:groupname` `filename`


**Required Steps:**

> `touch` account.txt

- [x] Creates an empty file named account

![touch-file](images/create.png)


> `ls -l` account.txt

- [x] List detailed information about account.txt, showing ownership and permission
- [x] Lets you verify file creation and check current ownership

![long-list](images/lis-long.png)

> sudo `chown` james:admin account.txt

- [x] changes the owner of account.txt to user `james` and the group to `admin`
- [x] Ownership controls who can access and modify the file, essential for security and collaboration.

![user-group-change](images/chown.png)

> sudo `chown` admin account.txt

- [x] Change the owner of `account.txt` to user `admin` (group remains unchanged).
- [x] Demonstrates only changing the file owner without affecting the group.
![user-change](images/change-user.png)

> sudo `chgrp` devops accont.txt

- [x] Changes the group ownership of account.txt to the group `devops`
- [x] Allows controlling access to the file for all users in the devops group
![group-change](images/chgrp.png)

> ls -l

- [x] Displays final ownership of account.txt reflecting all changes
- [x] provides a final verification of file ownership and group setting.


**NOTES:**
- **chown** `user:group filename` changes both user and group at once.
- **chown** `user filename` changes only owner leaving group unchanged.
- **chgrp** `group filename` changes only the group
- use `ls -l` to check ownership and permissions frequently to avoid confusions.