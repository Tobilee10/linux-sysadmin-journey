# **TITLE: List Files with Detailed Information**

File Permission control access to files and directories. They determines who can `read`, `write`, and `execute` files.

In Linux, permissions apply to three categories namely:
| **Group**   | **Description** |
|-------------|-------------|
| Owner(User) | File Owner |
| Group       | users in the file's group |
| Others      |  All other users |


**syntax: ls -l**

### **What it does:**

- List files and directories in the current directory with detailed inforation in long format.
- It provides important information like permissions, number of links, owner, group, file, size and last modification date.
- Useful for checking file ownership and permission quickly

![long-list](images/long%20list.png)

**NOTES:**

- [x] The first column shows permissions (e.g., drwxr-xr-x), indicating read/write/execute rights for user/group/others.
- [x] The third and fourth column show owner and group, which affects access control.
- [x] Files size are shown in bytes; use `ls -lh` for human-readable format (e.g., KB, MB).
- [x] To include hidden files use `ls -la` (those starting with a dot).

![fie size](images/file%20size.png)

![hidden files](images/hidden%20files.png)

