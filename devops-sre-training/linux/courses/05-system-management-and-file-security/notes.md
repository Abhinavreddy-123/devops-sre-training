# System Management and File Security

- **Duration:** 1h 37m
- **Path section:** Linux Fundamentals

## Summary

Permissions, ownership, users, processes and services: the basics of managing and securing a Linux machine. Principle throughout: least privilege.

## How to follow along

Start from the repo root. Practice files are in `linux/sample-data/` (`app.log`, `access.log`, `config.conf`, `names.txt`).

Output blocks below are real output from running the commands on those sample files. Dates, usernames and system details will differ on your machine. Steps marked _not run_ need a real Linux machine.

## 1. Reading permissions

- `ls -l` shows e.g. `-rwxr-xr--`. First character = type (`-` file, `d` directory). Then three triplets: owner, group, others.
- r = read (4), w = write (2), x = execute (1). Add them up per triplet: `rwx`=7, `r-x`=5, `r--`=4. So `755` = `rwxr-xr-x` and `644` = `rw-r--r--`.
- On a directory, `x` means I can enter it; `r` means I can list it.

**Step 1.** Create a file and look at its default permissions.

```bash
$ cd linux/sample-data
$ mkdir -p practice && cd practice
$ touch report.txt
$ ls -l report.txt
-rw-r--r-- 1 root root 0 Dec  4 14:19 report.txt
```

**Step 2.** The default comes from the umask. `0022` removes write for group and others.

```bash
$ umask
0022
```

## 2. Changing permissions with chmod

- Numeric: `chmod 640 file`. Symbolic: `u`/`g`/`o`/`a` plus `+`/`-`/`=` plus `r`/`w`/`x`.

**Step 3.** Owner read/write only. Good for private files.

```bash
$ chmod 600 report.txt
$ ls -l report.txt
-rw------- 1 root root 0 Dec  4 14:19 report.txt
```

**Step 4.** Add execute for the owner (symbolic form).

```bash
$ chmod u+x report.txt
$ ls -l report.txt
-rwx------ 1 root root 0 Dec  4 14:19 report.txt
```

**Step 5.** Standard script/program permissions.

```bash
$ chmod 755 report.txt
$ ls -l report.txt
-rwxr-xr-x 1 root root 0 Dec  4 14:19 report.txt
```

**Step 6.** Remove execute from group and others.

```bash
$ chmod g-x,o-x report.txt
$ ls -l report.txt
-rwxr--r-- 1 root root 0 Dec  4 14:19 report.txt
```

**Step 7.** `stat` shows the numeric and symbolic form together.

```bash
$ stat -c '%a %A %n' report.txt
744 -rwxr--r-- report.txt
```

## 3. Special bits

- setuid (`4xxx`): program runs as the file's owner. Powerful, so security reviews check for unexpected ones.
- sticky bit (`1xxx`) on a directory: users can only delete their own files (used on `/tmp`).

**Step 8.** Setuid shows as `s` in the owner triplet.

```bash
$ touch tool.sh
$ chmod 4755 tool.sh
$ ls -l tool.sh
-rwsr-xr-x 1 root root 0 Dec  4 14:19 tool.sh
```

**Step 9.** Sticky bit shows as `t` at the end.

```bash
$ mkdir shared
$ chmod 1777 shared
$ ls -ld shared
drwxrwxrwt 2 root root 4096 Dec  4 14:19 shared
```

**Step 10.** Clean up the practice folder.

```bash
$ cd ..
$ rm -r practice
$ ls
access.log
app.log
config.conf
names.txt
```

## 4. Ownership, users and groups (real machine, not run here)

- User accounts are in `/etc/passwd`; password hashes in `/etc/shadow` (root only). Groups are in `/etc/group`.
- Use `sudo` for single admin commands rather than logging in as root.

**Step 11.** Who am I, and which groups am I in?

```bash
$ whoami
$ id
```

_Not run here; output depends on the machine._

**Step 12.** Change owner and group of a file.

```bash
$ sudo chown alice:developers report.txt
```

_Not run here; output depends on the machine._

**Step 13.** Create a user with a home folder, set a password, add to a group.

```bash
$ sudo useradd -m alice
$ sudo passwd alice
$ sudo usermod -aG developers alice
```

_Not run here; output depends on the machine._

**Step 14.** Check what sudo allows me to do.

```bash
$ sudo -l
```

_Not run here; output depends on the machine._

## 5. Processes and services (real machine, not run here)

**Step 15.** List processes; show a live view; stop one politely, then forcefully.

```bash
$ ps aux | head
$ top
$ kill <pid>
$ kill -9 <pid>
```

_Not run here; output depends on the machine._

**Step 16.** Manage a service with systemd.

```bash
$ systemctl status ssh
$ sudo systemctl restart ssh
$ sudo systemctl enable --now ssh
```

_Not run here; output depends on the machine._

**Step 17.** Read a service's logs.

```bash
$ journalctl -u ssh --since "1 hour ago"
```

_Not run here; output depends on the machine._

**Step 18.** Check disk and memory.

```bash
$ df -h
$ free -m
```

_Not run here; output depends on the machine._

## Quick reference

| Command / option              | What it does            |
| ----------------------------- | ----------------------- | ---- | ------- | ------- | -------- |
| `chmod 600 / 640 / 644 / 755` | common permission sets  |
| `chmod u+x f`                 | add execute for owner   |
| `chown user:group f`          | change owner/group      |
| `umask`                       | default permission mask |
| `sudo cmd`                    | run one command as root |
| `ps aux, top, kill`           | processes               |
| `systemctl status             | start                   | stop | restart | enable` | services |
| `journalctl -u name`          | service logs            |

## Try it yourself

- Make a file only you can read and write, and verify with `ls -l`.
- Create a shared directory where users can only delete their own files.
- Explain what `chmod 750 script.sh` allows for owner, group and others.

## My questions / to revisit

-
