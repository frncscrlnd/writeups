---
layout: default
title: Level 19 → Level 20
order: 20
---

# [Level 19 → Level 20](https://overthewire.org/wargames/bandit/bandit20.html)
After logging in with 

`ssh bandit19@bandit.labs.overthewire.org -p 2220`

Password: `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

we can see that there's a `bandit20-do` file in the `home/bandit19` directory. We have to use this setuid binary. Running `./bandit20-do` will return how: 

```
Run a command as another user.
Example: ./bandit20-do whoami`
```

This means that this file belongs to the bandit20 user but we can use it (we're bandit 19).

Running `ls -l` (this command returns the permissions for the user, group and others) proves this:

`-rwsr-x--- 1 bandit20 bandit19 14884 Aug 15 13:16 bandit20-do`

Let's use bandit20-do to run command as if we were bandit20, this means accessing the password at `/etc/bandit_pass/bandit20`:

`./bandit20-do cat /etc/bandit_pass/bandit20`

this will return our password for the next level:

> `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

[Previous]({{ site.baseurl }}/bandit/Level-18_to_Level-19) [Next]({{ site.baseurl }}/bandit/Level-20_to_Level-21)