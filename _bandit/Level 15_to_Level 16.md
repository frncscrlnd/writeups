---
layout: default
title: Level 15 → Level 16
order: 16
---

# [Level 15 → Level 16](https://overthewire.org/wargames/bandit/bandit16.html)
After logging in with 

`ssh bandit15@bandit.labs.overthewire.org -p 2220`

Password: `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

we can see, by running, `ls`, that the /home/bandit15 directory is empty. this is beacause, as the game tells us, we need to submit the password for this level to port 30001 on localhost on an encrypted connection using SSL/TLS. We can do this by using openSSL's `s_client`, which makes our connection secure:

`openssl s_client -connect localhost:30001`

We can then submit our password. This will return the password fo the next level:

> `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

[Previous]({{ site.baseurl }}/bandit/Level-14_to_Level-15) [Next]({{ site.baseurl }}/bandit/Level-16_to_Level-17)