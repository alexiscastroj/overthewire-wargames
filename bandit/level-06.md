##### ◈ OBJECTIVE

The password for the next level is stored somewhere on the server and has all of the following properties:

owned by user bandit7  <br>
owned by group bandit6 <br>
33 bytes in size

##### ◈ COMMANDS

* `ls` — List directory contents
* `cat` — Print file contents
* `find` — Searches recursively and includes hidden files by default without needing extra flags
* `/` — points to the `root` (top-level) folder where every other fold and file on the system lives inside it.

##### ◈ EXECUTION

* `ssh bandit6@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `ls /` lists every `folder` and `file` at the `root` (top-level). Not necessary to run this command.

* `find / -user bandit7 -group bandit6 -size 1033c` Finds every output whose owned by user `bandit7`, owned by group `bandit6`, and size matches `33c`. You will see a lot of directories all with permission denied except for one which is `/var/lib/dpkg/info/bandit7.password`. NOTE: There must be way or command to filter out the `permission denied` but for now I manually looked for it.

* `cat /var/lib/dpkg/info/bandit7.password` *(Password omitted)*
