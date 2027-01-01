---
layout: default
title: Level 28 → Level 29
order: 29
---

# [Level 28 → Level 29](https://overthewire.org/wargames/bandit/bandit29.html)

Just like we did in [Level 27 → Level 28]({{ site.baseurl }}/bandit/Level-27_to_Level-28), we need to clone the level's git repo: `ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo`. We can do so like this:

```bash
git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
```

Then paste the password: `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

Once the repository has been cloned, we can list its' files with `ls`. This will return, just like in the previous level, only a `README.md` file. However, after reading its content with `cat README.md`, the password is not shown:

```
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: xxxxxxxxxx
```

This means that we need to look into previous commits with:

```bash
git log
```

This will return: 

```
commit 801b85fdfda35a72bed5cf6fad21fce92d76dcc9 (HEAD -> master, origin/master, origin/HEAD)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    fix info leak

commit df10da19c2625f7c59e071e16030bd587d8c409d
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    add missing data

commit 388bcd3bd1bd2a6d07570282372dcc4653fe9649
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    initial commit of README.md
```

To see what changed in the last commit you can use:

```bash
git show df10da19c2625f7c59e071e16030bd587d8c409d
```

This will return:

```
commit df10da19c2625f7c59e071e16030bd587d8c409d
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:24 2026 +0000

    add missing data

diff --git a/README.md b/README.md
index 7ba2d2f..42331d9 100644
--- a/README.md
+++ b/README.md
@@ -4,5 +4,5 @@ Some notes for level29 of bandit.
 ## credentials
 
 - username: bandit29
-- password: <TBD>
+- password: Em7eGtqaMySwNFjCpwzzHhLhospOcdt0
```

This meand that the password for user `bandit29` is

> `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

[Previous]({{ site.baseurl }}/bandit/Level-27_to_Level-28) [Next]({{ site.baseurl }}/bandit/Level-29_to_Level-30)