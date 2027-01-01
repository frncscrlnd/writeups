---
layout: default
title: Level 18 → Level 19
order: 19
---

# [Level 18 → Level 19](https://overthewire.org/wargames/bandit/bandit19.html)
After logging in with 

`ssh bandit18@bandit.labs.overthewire.org -p 2220`

Password: `OQxXZjELndr90zuhOTDYBEomI0SZITXI`

...no, wait. Something's wrong, the ssh login doesn't work: as the game tells us, someone has modified `.bashrc` to log you out when you log in with SSH. Since we can't login with SSH, we'll try using the `-T` flag, which disables the shell:

`ssh -T -p 2220 bandit@bandit.labs.overthewire.org`

This returns a blinking cursor:

Let's read `home/bandit18/readme`:

`cat readme`

> `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

[Previous]({{ site.baseurl }}/bandit/Level-17_to_Level-18) [Next]({{ site.baseurl }}/bandit/Level-19_to_Level-20)


