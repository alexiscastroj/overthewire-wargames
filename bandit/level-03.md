##### ◈ OBJECTIVE

The password for the next level is stored in a hidden file in the inhere directory. 

##### ◈ COMMANDS

* `ls` — List directory contents
* `find` — Searches recursively and includes hidden files by default without needing extra flags
* `cat` — Print file contents
* `cd` — Change directory
* `Tab` key — Automatically finishes typing command names, folder paths and filenames based on what exists. 

##### ◈ EXECUTION

* `ssh bandit3@bandit.labs.overthewire.org -p 2220`

* copy paste or type the password

* `ls`

* `cd inhere`

* `ls` nothing appears because it is a hidden file. `ls` hides file that start with a dot `.` by default to keep normal directory listings clean so we use `find`. NOTE: `ls` can still be used in this level but with flags `ls -a` - shows all hidden files, `ls -la` - show hidden files with extra details, and `ls -A` - show hidden files without `.` and `..`

* `cd ~/` returns to home directory

* `find inhere`: lists the following: `inhere` and `inhere/...Hiding-From-You`

* `cat inhere/...Hiding-From-You` *(Password omitted)*
