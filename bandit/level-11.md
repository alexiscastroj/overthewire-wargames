##### ◈ OBJECTIVE

The password for the next level is stored in the file data.txt, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions

##### ◈ COMMANDS

* `man` — manual
* `tr` — translate or delete characters
* `<` — input redirection operator
* `'A-Za-z' 'N-ZA-Mn-za-m'` — character sets for 13-position letter rotation

##### ◈ EXECUTION

* `ssh bandit11@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `tr < data.txt 'A-Za-z' 'N-ZA-Mn-za-m'` *(Password omitted)*

##### ◈ NOTE
I do not know what Rot13 so I searched it and its a simple letter substitution cipher that replaces each letter of the Latin alphabet with the letter 13 positions after it. so `A-M` becomes `N-Z` and `N-Z` becomes `A-M`.
