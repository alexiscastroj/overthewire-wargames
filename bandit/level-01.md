##### ◈ OBJECTIVE

The password for bandit2 is stored in a file named - inside the home directory. 

##### ◈ COMMANDS

* `ls` — List directory contents
* `cat` — Print file contents
* `.` — Represents the current folder
* `/` — Directory separator

##### ◈ EXECUTION

* `ssh bandit1@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password

* `ls`

* `cat` 

* it results to read from standard input so the correct command is to use `./filename`

* `ctrl + c` to exit the stdin

* `cat ./-` — `./` basically tells `cat` to check the current directory first then reads the filename `-`  *(Password omitted)*
