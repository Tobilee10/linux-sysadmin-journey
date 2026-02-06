# TITLE: Modify File Permissions

> syntax: `chmod` option `filename`

    NOTE: chmod `-r` filename
    This command is incorrect because -r is not a valid flagoption for chmod. Use of invalid flags leads to errors; chmod expects permissions, not options like `-r` (which is recursive in other command).

**Required Steps:**

> sudo `chmod` **g-r** `account.txt`

- [x] Removes read permission from the group for account.txt.
- [x] Restrict group members from reading the file by adjusting group permissions.

![remove](images/g-remove-read)

> sudo `chmod` **g+rx** `account.txt`

- [x] Adds read and execute permissios to the group for account.txt.
- [x] Allows group members to read and execute the file, useful for scripts or executables.

![add](images/g-add-rx)

> mv account.txt script.sh

- [x] Rename the file account.txt to script.sh.
- [x] Changes the file name to reflect the file's purpose improves clarity and organization.

![rename](images/rename)

> sudo `chmod` **u+x** `script.sh`


- [x] Adds executable permission to the file owner (user) for script.sh.
- [x] Allows the owner to run the file as a program or script.

![user](images/user-x)

> sudo `chmod` **a-x** `script.sh`

- [x] Removes executable peermissions from all users (owner, group, others) on script.sh.
- [x] Revokes execute right from everyone, preventingthe filerom being run as a script.

![all](images/all-x)

> sudo `chmod` **g=wx** `script.sh`

- [x] Sets group permissions of script.sh exactly to execute (=), and write (w) - note: order of permissions doesn't matter, but '='replaces existing permissions.
- [x] Explicitly defines group permissions, which can overwrite previous settings precisely control access.

![group](images/g-add=wx)

> ls -l
- [x] verifies that permission changes and renaming command took effect as exepected.

**NOTES:**

- [x] chmod with `=` replaces the exact permission bits for the specified class (user, group, nd others).
- [x] Use `+` to add and `-` to remove specific permissions without affecting others
- [x] Order of permission letters (r, w, x) does not matter.
- [x] `chmod -r` is invalid; recursive mode is `chmod -R` but only applies to directories. 
- [x] Always check permissions after changing with `ls -l`.