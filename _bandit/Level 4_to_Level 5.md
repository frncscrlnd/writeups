---
layout: default
title: Level 4 → Level 5
order: 5
---

# [Level 4 → Level 5](https://overthewire.org/wargames/bandit/bandit5.html)
After logging in with 

`ssh bandit4@bandit.labs.overthewire.org -p 2220`

Password: `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`

that the `ls` command shows the inhere folder, which is the target of our research. Moving into this directory with `cd` and by showing its' content with `ls` again, we'll see that there are 9 files in here:

`-file00  -file01  -file02  -file03  -file04  -file05  -file06  -file07  -file08  -file09`

By running `cat` on each one of them (remember to use the full filename that starts with `./` e.g. `cat ./-file00`) we'll realize that only human-readable file is `-file07`, and it contains our password:

> `4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw`

Alternatively, you can print all of the files' contents in one command by using a [glob](https://en.wikipedia.org/wiki/Glob_(programming)). In this case we can use the `*` wildcard like this:

`cat ./-file*`

This will print the contant of all files that start with `-file`, like this:

```
bandit4@bandit:~/inhere$ cat ./-file*
"M͖��_:�%��^▒
        ���x���A�hʨ7���B���w��Y�M�h
                                   u�+��
1�m%��]�Va&
��ë��ӲK#(�R��G��[�J����b��;��▒����P�c�n����o��n`��tr�R#PLix��8�;{!��
�c7�V5���W~M��Ŀ��������|�/� ��c�Q�� ޷ښ��;^���޺������)��̊�C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
�C�m�MU0�;${���%��o���P�h"�+�W|�dߘ��e�k��>�;w��
                                               �_Yٶy���
```