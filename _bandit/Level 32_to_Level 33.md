---
layout: default
title: Level 32 → Level 33
order: 33
---

# [Level 32 → Level 33](https://overthewire.org/wargames/bandit/bandit33.html)

As the game tells us, this level is not about git anymore:

```
After all this git stuff, it’s time for another escape. Good luck!
```

So we'll login normally:

```bash
ssh bandit32@bandit.labs.overthewire.org -p 2220
```

And we'll paste this level's password: `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

Successfully logging in will return:

```
WELCOME TO THE UPPERCASE SHELL
```

And running usual commands such as:

```bash
ls
```

Returns:

```
sh: 1: LS: Permission denied
```

The fact that we see `LS` being printed and `WELCOME TO THE UPPERCASE SHELL` when we login tells us all commands get turned to uppercase before being interpreted. There are, however, characters who behave normally:

```bash
&
```

returns:

```
sh: 1: Syntax error: "&" unexpected
```

```bash
"
```

and

```bash
'
```

return:

```
sh: 2: Syntax error: Unterminated quoted string
```

```bash
!
```

returns:

```
sh: 2: Syntax error: newline unexpected
```

```bash
|
```

returns:

```
sh: 1: Syntax error: "|" unexpected
```

This means that there are some special characters that get interpreted correctly. Let's now try some [environment variables](https://www.geeksforgeeks.org/linux-unix/environment-variables-in-linux-unix/). One of these is `$SHELL`. Since we can not print out the variable's content (in this case, the user's login shell path) with `echo $SHELL`, we can just execute the shell:

```bash
$SHELL
```

which returns:

```
WELCOME TO THE UPPERCASE SHELL
```

This means that global variables get interpreted correctly. Let's now use $0 to execute the actual shelll the restricted shell has been executed inside:

```bash
$0
```

which returns:

```
$
```

which means that we got a normal shell. Let's list files and directories from the directory we are in:

```bash
ls
```

Which will show:

```bash
upperhsell
```

This is the shell that we were stuck in before. We can check this by running 

```bash
echo $SHELL
```

 now that we can. This will return:
 
 ```
/home/bandit32/uppershell
```

which proves us right. Let's see which permissions this file has with

```bash
ls -l
```

This will return:

```
-rwsr-x--- 1 bandit33 bandit32 15136 Oct 25 13:37 uppershell
```

Which means that only user `bandit33` can run this. This then tells us we're logged in as user `bandit33`. Now we can read our password like we did in [Level 19 → Level 20]({{ site.baseurl }}/bandit/Level-19_to_Level-20):

```bash
cat /etc/bandit_pass/bandit33
```

which will be:

>`u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

[Previous]({{ site.baseurl }}/bandit/Level-31_to_Level-32)