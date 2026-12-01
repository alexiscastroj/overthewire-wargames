##### ◈ OBJECTIVE

The password for the next level is stored in the file data.txt next to the word millionth

##### ◈ COMMANDS

* `ls` — List directory contents
* `cat` — Print file contents
* `grep` — Searches for patterns in each `FILE` 

##### ◈ EXECUTION

* `ssh bandit7@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `ls`   

* `cat data.txt` run it for a surprise

* `man grep` shows that `grep` is the perfect man for the job since `data.txt` is literally flooded with so many `ASCII text`

* `grep millionth data.txt` *(Password omitted)*
