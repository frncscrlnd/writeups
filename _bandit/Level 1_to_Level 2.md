---
layout: default
title: Level 1 → Level 2
order: 2
---

# [Level 1 → Level 2](https://overthewire.org/wargames/bandit/bandit2.html)
After logging in with 

`ssh bandit1@bandit.labs.overthewire.org -p 2220`

Password: `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

we'll see that typing the `ls` command lists a "-" file. Since the `-` character is not accepted as an argument for cat, we'll nee dot use the whole filename: `./-`

By typing `cat ./-` we can unlock the password for the next level:

> `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

[Previous]({{ site.baseurl }}/bandit/Level-0_to_Level-1) [Next]({{ site.baseurl }}/bandit/Level-2_to_Level-3)