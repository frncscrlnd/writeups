---
layout: default
title: Level 26 → Level 27
order: 27
---

# [Level 26 → Level 27](https://overthewire.org/wargames/bandit/bandit27.html)

As we've seen in [Level 25 → Level 26]({{ site.baseurl }}/bandit/Level-25_to_Level-26) we need to reduce the size of the window we are logging in from, then enter vim from more by pressing v. Then we 

Let's login to bandit26 with:

```bash
ssh bandit26@bandit.labs.overthewire.org -p 2220
```

Password: `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ`

By using `ls` to list all files, we can see that there's a `bandi27-do` executable:

```
bandit27-do  text.txt 
```

We can check what type of file it is by running:

```bash
file bandit27-do
```

This will return:

```
bandit27-do: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=55720343cddb2e256343bc366b061e1a71764f51, for GNU/Linux 3.2.0, not stripped
```

This looks exactly like what we've seen in [Level 19 → Level 20]({{ site.baseurl }}/bandit/Level-19_to_Level-20) where `bandit26-do` allowed us to execute commands as `bandit26`. Let's go ahead and use it the same way:

```bash
.bandit27-do cat /etc/bandit_pass/bandit27
```

This will return:

> `STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

[Previous]({{ site.baseurl }}/bandit/Level-25_to_Level-26) [Next]({{ site.baseurl }}/bandit/Level-27_to_Level-28)