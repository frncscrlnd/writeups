---
layout: default
title: Level 7 → Level 8
order: 8
---

# [Level 7 → Level 8](https://overthewire.org/wargames/bandit/bandit8.html)
After logging in with 

`ssh bandit7@bandit.labs.overthewire.org -p 2220`

Password: `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

and using `ls` we can see that in the `/bandit7` directory there's a `data.txt` file. Running `cat` on this file returns a wall of text. We can use grep to navigate through this text as we know e have to search for the word "millionth":

`grep millionth data.txt`

This will print out the password:

> `VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

[Previous]({{ site.baseurl }}/bandit/Level-6_to_Level-7) [Next]({{ site.baseurl }}/bandit/Level-8_to_Level-9)