---
layout: default
title: Level 29 → Level 30
order: 30
---

# [Level 29 → Level 30](https://overthewire.org/wargames/bandit/bandit30.html)

Just like we did in [Level 27 → Level 28]({{ site.baseurl }}/bandit/Level-27_to_Level-28) and [Level 28 → Level 29]({{ site.baseurl }}/bandit/Level-28_to_Level-29), we need to clone the level's git repo: `ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo`. We can do so like this:

```bash
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
```

Then, type the password: `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

However, running `ls` will return only `README.md` and reading its content with `cat README.md` will only return:

```
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: <no passwords in production!>
```

This means that the password is not in the current commit. Let's look into older commits like we did in [Level 28 → Level 29]({{ site.baseurl }}/bandit/Level-28_to_Level-29) with:

```bash
git log
```

This will return:

```
commit 9be4958108e5abc1e37562694a53259b1015271e (HEAD -> master, origin/master, origin/HEAD)
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:25 2026 +0000

    fix username

commit 03a5abaaf5b97f825234b2a1b3c49784b6c66138
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:25 2026 +0000

    initial commit of README.md
```

Looking into the only oter commit with git show 03a5abaaf5b97f825234b2a1b3c49784b6c66138 will return:

```
@@ -0,0 +1,8 @@
+# Bandit Notes
+Some notes for bandit30 of bandit.
+
+## credentials
+
+- username: bandit29
+- password: <no passwords in production!>
+
```

This means that the password was never put into this branch. We can look into other branches with:

```bash
git branch -a
```

This will return all branches, even remote ones:

```
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
```

This means that there are 2 other branches. Let's look into the second one with:

```bash
git switch dev
```

This will return:

```
branch 'dev' set up to track 'origin/dev'.
Switched to a new branch 'dev'
```

Let's see what's inside of this branch with `ls`:

```
code  README.md
```

Now let's read `README.md`'s content with `cat README.md`:

```
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX
```

This means that bandit30's password is:

> `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

[Previous]({{ site.baseurl }}/bandit/Level-28_to_Level-29) [Next]({{ site.baseurl }}/bandit/Level-30_to_Level-31)