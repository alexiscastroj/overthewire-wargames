##### ◈ OBJECTIVE

The password for the next level is stored in the file `data.txt`, which is a `hexdump` of a file that has been repeatedly compressed. For this level it may be useful to create a directory under `/tmp` in which you can work. Use `mkdir` with a hard to guess directory name. Or better, use the command `mktemp -d`. Then copy the datafile using `cp`, and rename it using `mv` (read the manpages!)

##### ◈ COMMANDS

* `mktemp -d` — create a temporary directory with a unique name and print its path
* `cd` — change current directory
* `cp` — copy
* `mv` — move or rename files
* `file` — Determine the file type
* `xxd -r` — reverse a `hexdump` back into binary
* `gzip -d` — decompress `.gz` files
* `bunzip2` — decompress `.bz2` files
* `tar -xf` — extract files from a `.tar` archive

##### ◈ EXECUTION

* `ssh bandit12@bandit.labs.overthewire.org -p 2220`

* `ctrl` + `shift` + `v` copy paste the password

* `mktemp -d` then copy the absolute path `/tmp/tmp.directoryname`

* `cd /tmp/tmp.directoryname`

* `cp /home/bandit12/data.txt .`

* `xxd -r data.txt > 1st`

* `file 1st` gzip compressed data
  
* `mv 1st 2nd.gz`
* `gzip -d 2nd.gz`
* `file 2nd` bzip2 compressed data
  
* `mv 2nd 3rd.bz2`
* `bunzip2 3rd.bz2`
* `file 3rd` gzip compressed data
  
* `mv 3rd 4th.gz`
* `gzip -d 4th.gz`
* `file 4th` POSIX tar archive
  
* `mv 4th 5th.tar`
* `tar -xf 5th.tar`

* `ls`

* `file data5.bin` POSIX tar archive
* `tar -xf data5.bin`

* `ls`

* `file data6.bin` bzip2 compressed data
* `bunzip2 data6.bin` fumbled this one so it became `data6.bin.out`

* `file data6.bin.out` POSIX tar archive

* `tar -xf data6.bin.out` 
* `file data8.bin` gzip compressed data

* `mv data8.bin 9th.gz`
* `gzip -d 9th.gz`
* `file 9th` ASCII text
* `cat 9th` *(Password omitted)*

##### ◈ NOTES
* Always run `file filename` before choosing `gzip -d`, `bunzip2`, or `tar -xf`.
* `gzip -d` and `bunzip2` remove the compressed input file after decompressing it; `tar -xf` extracts contents while keeping the `.tar` file unless you remove it.
* Remember to delete your `/tmp` working folder so you leave a clean workspace.
