# TITLE: Switch User

We can switch the current shell session to the new created user, starting a new login shell.

**Why it matters:**
- [x] It allows us to operates as the new userwith their environment and permissions, useful for testing or performing tasks as that user.

> syntax: `su [username]` 

### ***How to Execute***

su - james

![password](images/james-pass.png)



**NOTES**
- You need to know the password of `james` to switch using su [username].
- Use `exit` or `ctrl+D` to return to the previous user shell.
- The `-` is important to simulate a full login, other wise environment variable might not load.
 
  