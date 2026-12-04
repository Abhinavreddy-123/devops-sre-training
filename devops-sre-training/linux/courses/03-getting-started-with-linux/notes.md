# Getting Started with Linux

- **Duration:** 1h 8m
- **Path section:** Linux Fundamentals

## Summary

What Linux is, how the filesystem is organised, and how to move around and manage files from the shell.

## How to follow along

Start from the repo root. Practice files are in `linux/sample-data/` (`app.log`, `access.log`, `config.conf`, `names.txt`).

Output blocks below are real output from running the commands on those sample files. Dates, usernames and system details will differ on your machine. Steps marked _not run_ need a real Linux machine.

## 1. Concepts

- Linux is the kernel. A distribution (Ubuntu, Debian, RHEL, Fedora) bundles the kernel with tools and a package manager.
- The shell (usually bash) is the program that reads my commands. The terminal is the window it runs in.
- Everything is a file: documents, devices (`/dev`), even processes (`/proc`).
- Paths: absolute starts with `/`; relative is from where I am now. `~` is my home folder, `.` is here, `..` is the parent.

**Step 1.** Confirm the OS family.

```bash
$ uname -s
Linux
```

**Step 2.** Check which distro and version (output depends on the machine).

```bash
$ cat /etc/os-release
```

_Not run here; output depends on the machine._

**Step 3.** Who am I and where am I? (output depends on the machine).

```bash
$ whoami
$ pwd
```

_Not run here; output depends on the machine._

## 2. Filesystem map (the folders I will keep meeting)

- `/` root of everything
- `/home` user home folders, `/root` the root user's home
- `/etc` configuration files
- `/var/log` logs (`/var` holds data that changes)
- `/usr` installed programs, `/bin` and `/sbin` core commands
- `/tmp` temporary files, cleared often
- `/proc` and `/sys` live information about the kernel and processes
- `/dev` devices, `/mnt` and `/media` mounted disks

**Step 4.** Look at the top level of the filesystem (output depends on the machine).

```bash
$ ls /
```

_Not run here; output depends on the machine._

## 3. Moving around and creating things

**Step 5.** Go to the practice folder and make a workspace. `-p` creates parent folders and does not complain if it exists.

```bash
$ cd linux/sample-data
$ mkdir -p practice/docs
$ cd practice
$ pwd
~/devops-sre-training/linux/sample-data/practice
```

**Step 6.** Create an empty file and a file with content.

```bash
$ touch notes.txt
$ echo "first line" > docs/readme.txt
$ ls -R
.:
docs
notes.txt

./docs:
readme.txt
```

**Step 7.** Read a file: `cat` prints all of it, `head`/`tail` the start/end.

```bash
$ cat docs/readme.txt
first line
$ head -n 2 ../app.log
2026-12-01 10:00:01 INFO Service started
2026-12-01 10:00:05 INFO Connected to database
$ tail -n 2 ../app.log
2026-12-01 10:22:13 INFO User login ok user=bob
2026-12-01 10:30:00 DEBUG Cache refreshed
```

**Step 8.** Copy, then move/rename.

```bash
$ cp docs/readme.txt docs/readme.bak
$ mv docs/readme.bak docs/readme-old.txt
$ ls docs
readme-old.txt
readme.txt
```

**Step 9.** Copy a whole folder with `-r`.

```bash
$ cp -r docs docs-backup
$ ls
docs
docs-backup
notes.txt
```

**Step 10.** Delete. There is NO recycle bin, so I check before using `-r`.

```bash
$ rm docs/readme-old.txt
$ rm -r docs-backup
$ ls docs
readme.txt
```

**Step 11.** Go back up one level and clean up the practice folder.

```bash
$ cd ..
$ rm -r practice
$ ls
access.log
app.log
config.conf
names.txt
```

## 4. Getting help

**Step 12.** Every command has a manual and a short help text.

```bash
$ man ls
$ ls --help | head
```

_Not run here; output depends on the machine._

**Step 13.** Find which command does something, and where a command lives.

```bash
$ apropos copy
$ which grep
```

_Not run here; output depends on the machine._

## Quick reference

| Command / option        | What it does                   |
| ----------------------- | ------------------------------ |
| `pwd`                   | where am I                     |
| `ls -la`                | list all files with details    |
| `cd /path, cd .., cd ~` | change folder                  |
| `mkdir -p a/b`          | make folders                   |
| `touch f`               | create empty file              |
| `cp / mv / rm`          | copy / move or rename / delete |
| `cat, less, head, tail` | view files                     |
| `man cmd`               | manual                         |

## Try it yourself

- Create `~/lab/a/b/c` in one command, then remove it again.
- Copy `config.conf` to `config.bak` and confirm both exist.
- Use `tail -n 3` to see the last three lines of `app.log`.

## My questions / to revisit

-
