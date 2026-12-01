##### ◈ OBJECTIVE

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

##### ◈ COMMANDS

* `ls` — List directory contents
* `sort` — Display sorted concatenation of all `FILE(s)`
* `uniq` — Report or omit repeated lines
* `|` — connects the standard output `stdout` of one command directly to the standard input(stdin) of another command.
* `-u` — Print only unique lines 

##### ◈ EXECUTION

* `ssh bandit7@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `sort -u` floods with passwords. NOTE: only spots adjacent duplicate lines

* `uniq -u` also floods you with passwords. NOTE: keeps one copy of every distinct line including lines that appeared multiple times in the original file rather than only lines that occurred once

* `man uniq` shows examples of how to use both `uniq` and `sort` with `|` to display only unique lines.

* `sort data.txt | uniq -u` *(Password omitted)*
