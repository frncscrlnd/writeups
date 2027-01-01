---
layout: default
title: Level 10 → Level 11
order: 11
---

# [Level 10 → Level 11](https://overthewire.org/wargames/bandit/bandit11.html)
After logging in with 

`ssh bandit10@bandit.labs.overthewire.org -p 2220`

Password: `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

and running `ls` we can see that there is a data.txt file inside the /home/bandit10 directory. as the game tells us, the data inside this file is base 64 encoded. 

To decode from base64, simply use `base64 -d data.txt` (`-d` stands for decode). This will give us our password:

> `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

[Previous]({{ site.baseurl }}/bandit/Level-9_to_Level-10) [Next]({{ site.baseurl }}/bandit/Level-11_to_Level-12)