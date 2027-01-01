---
layout: default
title: Level 27 → Level 28
order: 28
---

# [Level 27 → Level 28](https://overthewire.org/wargames/bandit/bandit28.html)

As the game tells us, we don't have to log in via ssh, but we need to clone this level's git repository:

```
ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

We can do so by installing [git](https://git-scm.com/) on our local machine if you haven't already:

```bash
sudo apt install git
```

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
```

Once we've put the password (`STJLJBRRphMxKB392CT4iOr5CbzPU9ER`) in, we can `cd` inside of it with `cd repo` and then, after listing all files with `ls`, read the `README` file with `cat README`. This will return:

```
The password to the next level is: 
```

> `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

[Previous]({{ site.baseurl }}/bandit/Level-26_to_Level-27) [Next]({{ site.baseurl }}/bandit/Level-28_to_Level-29)