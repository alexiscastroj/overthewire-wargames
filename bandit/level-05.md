##### ◈ OBJECTIVE

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties:

  human-readable<br>
  1033 bytes in size<br>
  not executable

##### ◈ COMMANDS

* `ls` — List directory contents
* `file` — Searches recursively and includes hidden files by default without needing extra flags
* `./*` — `./` points to the directory you are currently in. `*` is a wildcard meaning "everything here"
* `cat` — Print file contents
* `cd` — Change directory

##### ◈ EXECUTION

* `ssh bandit5@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password

* `ls`

* `cd inhere`

* `ls` lists multiple files and one of them contains the password.

* `file ./*` Checks every item in the current directory at once and avoids any confusion since the filenames starts with a dash`-` so `file` won't mistake filenames like `-file00` for command-line flags.

* Lists the `filenames` inside the `inhere` directory and checks what kind of data is inside a file and prints a short description of its type. After running `file ./*` we can see that only 3 files stand out and the rest are just labeled data. Among the three one is only labeled `ASCII text` so we check it out.

* `cat ./-file07` *(Password omitted)*
