---
layout: default
title: Level 13 → Level 14
order: 14
---

# [Level 13 → Level 14](https://overthewire.org/wargames/bandit/bandit14.html)
After logging in with 

`ssh bandit13@bandit.labs.overthewire.org -p 2220`

Password: `qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

we can see the `sshkey.private` private ssh key by running `ls` on the home directory. According to the game, we have to access the next level [Level 14 → Level 15]({{ site.baseurl }}/bandit/Level-14_to_Level-15) by logging in via ssh key to the bandit14 user on the localhost machine. Since we already have the private key, we can copy it to our machine by opening another shell and using `scp`:

`scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .`

Where -P specifies the `2220` port and `.` specifies we want to copy this file to our current directory.

the syntax for our login will be:

`ssh -p 2220 -i sshkey.private bandit14@bandit.labs.overthewire.org`

However, after doing so, our login attempt is rejected because `Permissions 0640 for 'sshkey.private' are too open.`. This means that we need to change our file's permissions with `chmod g-r sshkey.private` or `chmod 600 sshkey.private`.

Login again.

Then we just need to follow the instruction given by the game and read the content of `/etc/bandit_pass/bandit14`:

`cat /etc/bandit_pass/bandit14`

This will give us the password for the next level:

> `aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

[Previous]({{ site.baseurl }}/bandit/Level-12_to_Level-13) [Next]({{ site.baseurl }}/bandit/Level-14_to_Level-15)