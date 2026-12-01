##### ◈ OBJECTIVE

Connect to the remote host as bandit0 and retrieve the password for bandit1 from the home directory. 

##### ◈ COMMANDS

* `ssh` — Remote shell login
  
* `ls` — List directory contents
  
* `cat` — Print file contents

##### ◈ EXECUTION
* `ssh bandit0@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password
  
* `-p 2220` — Specifies port 2220 instead of the default SSH port 22.
  
* `ls`
  
* `cat readme`

* Located `readme` in the home directory and printed its contents *(password omitted)*.

* `exit` — to logout and proceed to next level
