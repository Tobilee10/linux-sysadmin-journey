# TITLE: **Set Users Password:** 

To set or change a user’s password:

>syntax: `sudo` `passwd` [option] **username**

### ***How to Execute***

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

**NOTES** 
- [x] Requires sudo or root privileges because it modifies system authentication date.
- [x] Password input is hidden for security (no characters shown as you type).
- [x] Use strong password tp prevent unauthorised access.