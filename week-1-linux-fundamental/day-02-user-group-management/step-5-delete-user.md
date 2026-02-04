# TITLE: **Deleting Users**

We can delete an existing users with the `userdel` commad.
> syntax: **userdel** **username**
> 
### ***How to Execute***

**sudo userdel alexa**
![userdel](images/userdel-alexa.png)

    Options:
    -r --> removes the home directory
    -f --> forces the removal of the user, even if they are logged in.

**NOTEs:**

    In other to remove the home directory of the user,
    cd /home
    sudo rm -r /alexa --> deletes the home directory of the user
![remove-directory](images/remove-directory.png)


## **Modify User:**

we can modify users with the `usermod` command.
>syntax: **usermod** [option] **username**

### ***How to Execute***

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
