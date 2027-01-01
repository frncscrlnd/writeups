---
layout: default
title: Level 30 → Level 31
order: 31
---

# [Level 30 → Level 31](https://overthewire.org/wargames/bandit/bandit31.html)

Just like we did in [Level 27 → Level 28]({{ site.baseurl }}/bandit/Level-27_to_Level-28), [Level 28 → Level 29]({{ site.baseurl }}/bandit/Level-28_to_Level-29) and [Level 29 → Level 30]({{ site.baseurl }}/bandit/Level-29_to_Level-30), we need to clone the level's git repo: `ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo`. We can do so like this:

```bash
git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
```

Then, type the password: `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

However, running `ls` will return only `README.md` and reading its content with `cat README.md` will only return:

```
just an epmty file... muahaha
```

This means that most probably the password has never been put in this file. Let's check whether other commits show anything useful with `git log`, like we did in [Level 28 → Level 29]({{ site.baseurl }}/bandit/Level-29_to_Level-29):

```
commit 1f03ad2bfcdf01ea0e5d783980111a61d1b90393 (HEAD -> master, origin/master, origin/HEAD)
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:31 2026 +0000

    initial commit of README.md
```

This means that there was only one commit. Let's check how many branches there are with:

```bash
git branch -
```

This will return:

```
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
```

This means that there is only one branch: `/origin/master`. Knowing this, we have to take a closer look at the files. Let's move into the `.git` folder with `cd .git`.

Then let's read the content of all text files:

```bash
cat config
cat description
cat HEAD
cat index
cat packed-refs
```

It looks like there's nothing useful, except for `packed-refs`:

```
# pack-refs with: peeled fully-peeled sorted 
1f03ad2bfcdf01ea0e5d783980111a61d1b90393 refs/remotes/origin/master
6a76bc87a774031428feb5cc910568293c335545 refs/tags/secret
```

[This file](https://git-scm.com/docs/git-pack-refs) holds immutable references that point to a [git object](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) (such as a commit, [blob](https://initialcommit.com/blog/what-is-a-blob-in-git), tag or tree). We can figure out what type of git object it is by running:

```bash
git cat-file -t secret
```

This will return:

```
blob
```

This means that this git object is a blob. We can read its content with:

```bash
git cat-file secret
```

or

```bash
git cat-file -p secret
```

This will return:

> `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`

Which is user `bandit31`'s password.

[Previous]({{ site.baseurl }}/bandit/Level-29_to_Level-30) [Next]({{ site.baseurl }}/bandit/Level-31_to_Level-32)