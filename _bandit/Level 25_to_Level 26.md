---
layout: default
title: Level 25 → Level 26
order: 26
---

# [Level 25 → Level 26](https://overthewire.org/wargames/bandit/bandit26.html)

After trying to log in with the private key ([Level 16 → Level 17]({{ site.baseurl }}/bandit/Level-16_to_Level-17) for reference) we realize that the server automatically closes the connection:

```bash
ssh -p 2220 -i bandit26.sshkey bandit26@bandit.labs.overthewire.org 
```

```
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

  _                     _ _ _   ___   __  
 | |                   | (_) | |__ \ / /  
 | |__   __ _ _ __   __| |_| |_   ) / /_  
 | '_ \ / _` | '_ \ / _` | | __| / / '_ \ 
 | |_) | (_| | | | | (_| | | |_ / /| (_) |
 |_.__/ \__,_|_| |_|\__,_|_|\__|____\___/ 
Connection to bandit.labs.overthewire.org closed.
```

This is what the game tells us:

```
Logging in to bandit26 from bandit25 should be fairly easy… The shell for user bandit26 is not /bin/bash, but something else. Find out what it is, how it works and how to break out of it.
```

In order to find out which shell user bandit26 is using, we can login as bandit25 (or any other user) and read the content of the /etc/passwd file with `cat /etc/passwd`. However this will return a wall of text containing all users' username, password, user and group ID, home direcotory and login shell. To search only for the bandit26 user, we can search the file with grep: 

```bash
cat /etc/passwd | grep bandit26
```

This will return:

```
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
```

This means that the `/usr/bin/showtext` script is executed upon login. Let's see what it does with:

```bash
cat /usr/bin/showtext
```

This will return:

```bash
#!/bin/sh

export TERM=linux

exec more ~/text.txt
exit 0
```

This means that the script executes the [`more`](https://en.wikipedia.org/wiki/More_(command)) pager to display this screen:

```
  _                     _ _ _   ___   __  
 | |                   | (_) | |__ \ / /  
 | |__   __ _ _ __   __| |_| |_   ) / /_  
 | '_ \ / _` | '_ \ / _` | | __| / / '_ \ 
 | |_) | (_| | | | | (_| | | |_ / /| (_) |
 |_.__/ \__,_|_| |_|\__,_|_|\__|____\___/ 
 ```
 
 However, `more` is [executed in non-interactive mode](https://stackoverflow.com/questions/43372743/more-command-from-background-thread#1). This happens when `stdin` (the input source) isn't a terminal. In order to run `more` in interactive mode, first shrink the window in which it is executed:
 
![shrinked terminal]({{ site.baseurl }}/assets/images/botw/shrink.png)
 
 Once it has been shrinked, try to login again:
 
```bash
 ssh -p 2220 -i bandit26.sshkey bandit26@bandit.labs.overthewire.org 
```
You'll see that `more` is in interactive mode now:

![interactive more]({{ site.baseurl }}/assets/images/botw/interactive.png)

This means that we can now [press `v` to start an editor](https://www.man7.org/linux/man-pages/man1/more.1.html). Specifically, this will open `vim`. This will ask you to confirm:

![confirmation]({{ site.baseurl }}/assets/images/botw/confirm.png)

Just press Enter. You are now in `vim`. Normalyy, you can get a shell from `vim` by typing `:shell`. However, since the default shell is `/usr/bin/showtext`, typing `:shell` will only result in the `text.txt` file being shown in `more` again. We first must set another shell path with:

```
:set shell=/bin/bash
```

and then 

```
:shell
```

We now have a shell and can read the bandit26 user password with:

```bash
cat /etc/bandit_pass/bandit26
```

This will return:

>`jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ`

[Previous]({{ site.baseurl }}/bandit/Level-24_to_Level-25) [Next]({{ site.baseurl }}/bandit/Level-26_to_Level-27)