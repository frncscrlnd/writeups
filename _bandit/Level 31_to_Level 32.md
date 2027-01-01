---
layout: default
title: Level 31 → Level 32
order: 32
---

# [Level 31 → Level 32](https://overthewire.org/wargames/bandit/bandit32.html)

Just like we did in [Level 27 → Level 28]({{ site.baseurl }}/bandit/Level-27_to_Level-28), [Level 28 → Level 29]({{ site.baseurl }}/bandit/Level-28_to_Level-29), [Level 29 → Level 30]({{ site.baseurl }}/bandit/Level-29_to_Level-30) and [Level 30 → Level 31]({{ site.baseurl }}/bandit/Level-30_to_Level-31), we need to clone the level's git repo: `ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo`. We can do so like this:

```bash
git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
```

Then, type the password: `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`

However, running `ls` will return only `README.md` and reading its content with `cat README.md` will only return:

```
This time your task is to push a file to the remote repository.

Details:
    File name: key.txt
    Content: 'May I come in?'
    Branch: master
```

This means that we have to [push](https://git-scm.com/docs/git-push) a file named `key.txt` that has `May I come in?` as its content. In order to do so, we need to first create a file named `key.txt` and type `May I come in?` inside:

```bash
echo May I come in? > key.txt
```

Then we need to add it to the current index:

```bash
git add key.txt
```

This will return:

```
The following paths are ignored by one of your .gitignore files:
key.txt
hint: Use -f if you really want to add them.
hint: Disable this message with "git config set advice.addIgnoredFile false"
```

This means that we have to use the `-f` (force) flag:

```bash
git add -f key.txt
```

Then we need to create a [commit](https://git-scm.com/docs/git-commit):

```bash
git commit -m "key"
```

The `-m` flag specifies the commit message in double quotes (`"`). Otherwise you'll be prompted to put your commit message in your default editor.

We now need to push these changes:

```bash
git push
```

If this it your first time using git on this machine, you'll get this error message:

```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.

Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'user@hostname.(none)')
```

To slve this, run:

```bash
git config --global user.email "you@example.com"
```

and:

```bash
git config --global user.name "Your Name"
```

Then push again:

```bash
git push
```

We'll be prompted for our password:
```
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit31-git@bandit.labs.overthewire.org's password: 
```

Then we'll see:

```
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 2 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 515 bytes | 515.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: ### Attempting to validate files... ####
remote: 
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote: 
remote: Well done! Here is the password for the next level:
remote: pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT 
remote: 
remote: .oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.oOo.
remote: 
```

This means that the password for user bandit32 is:

>`pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

[Previous]({{ site.baseurl }}/bandit/Level-30_to_Level-31) [Next]({{ site.baseurl }}/bandit/Level-32_to_Level-33)