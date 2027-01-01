---
layout: default
title: Level 16 → Level 17
order: 17
---

# [Level 16 → Level 17](https://overthewire.org/wargames/bandit/bandit17.html)

After logging in with 

`ssh bandit16@bandit.labs.overthewire.org -p 2220`

Password: `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

we can see that there isn't any file in the `/home/bandit16` directory. This is because, as the game tells us, we have to first find on which port (between  31000 to 32000) of the localhost machine the server is listening on, then find which of these active ports supports SSL/TLS, then submit the password for the current level to it via `openssh s_client`.

First, we have to find open ports on the localhost: [nmap](https://nmap.org/) will help us. nmap is a port scanning utility that sends TCP/UDP packets to scan for open ports. In our case, we'll need the standard `SYN` scan on ports  31000-32000:

`nmap -p 31000-32000 localhost`

This will return:

```
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown
```

This means that there are 5 open ports in this port range on localhost. Now we just need to find which one supports ssl. Let's run  nmap -p [port] -sV localhost on each of our ports:

```
nmap -p 31046 -sV localhost
nmap -p 31518 -sV localhost
nmap -p 31691 -sV localhost
nmap -p 31790 -sV localhost
nmap -p 31960 -sV localhost
```

This will return, respectively to each command:

```
PORT      STATE SERVICE VERSION
31046/tcp open  echo
```

```
PORT      STATE SERVICE  VERSION
31518/tcp open  ssl/echo
```

```
PORT      STATE SERVICE VERSION
31691/tcp open  echo
```

```
PORT      STATE SERVICE     VERSION
31790/tcp open  ssl/unknown
```

```
PORT      STATE SERVICE VERSION
31960/tcp open  echo
```

The port we are looking for is claarly 31790, as it supports SSL and has an unknown service (but we definitely don't need 31518's echo service, as it would give us back our password). Let's connect to the 31790 port with:

`openssl s_client -connect localhost:31790`

and send our password. 

This however, returns KEYUPDATE. After looking [online](https://stackoverflow.com/questions/58547963/openssl-keyupdate-and-ssl-key-updatewrong-ssl-version), we get to know that the `-ign_eof` falg is needed instead of the `-connect` flag:

`openssl s_client -ign_eof localhost:31790`

Then submit our password.

This will return the private key for our next level:

Let's copy the key to a file like we did in [Level 12 → Level 13]({{ site.baseurl }}/bandit/Level-12_to_Level-13). We can copy it to our machine by selecting it all and copying it. Then after using nano sshkey.private paste it inside the file.

The syntax for our login will be:

`ssh -p 2220 -i sshkey.private bandit17@bandit.labs.overthewire.org`. 

However, after doing so, our login attempt is rejected because `Permissions 0640 for 'sshkey.private' are too open.`. This means that we need to change our file's permissions with `chmod g-r sshkey.private` or `chmod 600 sshkey.private`.

Then we can login into the next level again.

> `ssh -p 2220 -i sshkey.private bandit17@bandit.labs.overthewire.org`

[Previous]({{ site.baseurl }}/bandit/Level-15_to_Level-16) [Next]({{ site.baseurl }}/bandit/Level-17_to_Level-18)