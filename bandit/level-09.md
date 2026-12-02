##### ◈ OBJECTIVE

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

##### ◈ COMMANDS

* `man` — manual
* `strings` — manual
* `grep` — Searches for patterns in each `FILE`
* `==` — given hint in this level *preceded by several ‘=’ characters*

##### ◈ EXECUTION

* `ssh bandit9@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `strings data.txt` floods with random strings. Running this already reveals the password but we can take a step further by using `|` and `grep`

* `grep "=="` does nothing on its own so we add a `-a` so that grep processes a binary file as if it were text but you get flooded with gibberish unreadable symbols
  
* `strings data.txt | grep "=="` *(Password omitted)*

* NOTE: There are more ways to tighten the filter, I just haven't fully figured them out.
