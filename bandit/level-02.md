##### ◈ OBJECTIVE

The password for the next level is stored in a file called --spaces in this filename-- located in the home directory 

##### ◈ COMMANDS

* `ls` — List directory contents
* `cat` — Print file contents
* `.` — Represents the current folder
* `/` — Directory separator

##### ◈ EXECUTION

* `ssh bandit2@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password

* `ls`

* `cat --spaces in this filename--` 

* it results to an error because `--` looks like a command-line option and is commonly used to signal a long option/flag and even using quotations causes an error so the correct command is to use `cat ./--spaces in this filename--`
* 
* `cat ./-` — `./` basically tells `cat` to check the current directory first then reads the filename `-`  *(Password omitted)*
