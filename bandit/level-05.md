##### ◈ OBJECTIVE

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

  human-readable<br>
  1033 bytes in size<br>
  not executable

##### ◈ COMMANDS

* `ls` — List directory contents
* `find` — Searches recursively and includes hidden files by default without needing extra flags
* `./*` — `./` points to the directory you are currently in. `*` is a wildcard meaning "everything here"
* `cat` — Print file contents
* `cd` — Change directory
* `man` — manual for a specific command
* `-size 1033c` — Matches files with an exact size of 1033 bytes `c`(stands for `bytes`)

##### ◈ EXECUTION

* `ssh bandit5@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password

* `ls`

* `cd inhere`

* `ls` lists multiple `maybehere` directories and inside are `files` and presumably `hidden files` that contains the password

* `find ./* -size 1033c` Finds every output whose size matches `1033c` `c`(means `bytes`) including hidden files like `.file2`

* `cat ./maybehere07/.file2` reads the file directly using its relative path `./maybehere07/.file2` *(Password omitted)*
