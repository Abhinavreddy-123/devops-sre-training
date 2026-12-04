# Networking, Packages, and Automation Basics

- **Duration:** 1h 47m
- **Path section:** Linux Fundamentals

## Summary

Checking network state, installing software, connecting to remote machines, and automating small tasks with shell scripts and cron.

## How to follow along

Start from the repo root. Practice files are in `linux/sample-data/` (`app.log`, `access.log`, `config.conf`, `names.txt`).

Output blocks below are real output from running the commands on those sample files. Dates, usernames and system details will differ on your machine. Steps marked _not run_ need a real Linux machine.

## 1. Networking basics (real machine, not run here)

- Useful questions: what is my IP, what is listening, can I reach that host, does DNS work, is that web endpoint up?

**Step 1.** Show IP addresses and the routing table.

```bash
$ ip a
$ ip route
```

_Not run here; output depends on the machine._

**Step 2.** Show listening ports and the programs behind them.

```bash
$ sudo ss -tulpn
```

_Not run here; output depends on the machine._

**Step 3.** Can I reach a host? (`-c 4` = send 4 packets).

```bash
$ ping -c 4 8.8.8.8
```

_Not run here; output depends on the machine._

**Step 4.** Resolve a name with DNS.

```bash
$ dig example.com +short
```

_Not run here; output depends on the machine._

**Step 5.** Check a web endpoint: headers only, then follow redirects.

```bash
$ curl -I https://example.com
$ curl -L https://example.com
```

_Not run here; output depends on the machine._

## 2. Remote access with SSH (not run here)

- Key-based login is safer than passwords.

**Step 6.** Create a key pair, copy the public key to the server, and connect.

```bash
$ ssh-keygen -t ed25519
$ ssh-copy-id user@server
$ ssh user@server
```

_Not run here; output depends on the machine._

**Step 7.** Copy files to and from a server.

```bash
$ scp file.txt user@server:/tmp/
$ scp user@server:/var/log/app.log .
```

_Not run here; output depends on the machine._

## 3. Installing software (not run here)

- Debian/Ubuntu use `apt`; RHEL/Fedora use `dnf` (older: `yum`). Refresh the package index before installing.

**Step 8.** Debian/Ubuntu.

```bash
$ sudo apt update
$ sudo apt install -y htop
$ apt search nginx
$ sudo apt remove htop
```

_Not run here; output depends on the machine._

**Step 9.** RHEL/Fedora.

```bash
$ sudo dnf install -y htop
$ dnf search nginx
$ sudo dnf remove htop
```

_Not run here; output depends on the machine._

## 4. Automation with shell scripts

- A script is just commands in a file. First line `#!/bin/bash` (the shebang) names the interpreter.
- `$1` is the first argument; `${1:-default}` gives a default. `$?` is the exit code of the last command (0 = success).
- `exit 0` = OK, non-zero = failure. Automation tools rely on exit codes.

**Step 10.** Go to the practice folder and write a small health-check script.

```bash
$ cd linux/sample-data
cat > health.sh <<'EOF'
#!/bin/bash
# Simple log health check
name=${1:-world}
echo "Hello, $name"
for f in *.log; do
  echo "$f: $(wc -l < "$f") lines"
done
if grep -q ERROR app.log; then
  echo "Errors found in app.log"
  exit 1
fi
echo "All good"
EOF
```

**Step 11.** Make it executable and run it with an argument. Print the exit code on the same line, because `$?` only holds the status of the command that ran just before.

```bash
$ chmod +x health.sh
$ ./health.sh Abhinav; echo "exit code: $?"
Hello, Abhinav
access.log: 8 lines
app.log: 12 lines
Errors found in app.log
exit code: 1
```

**Step 12.** Use the exit code to decide what to do next.

```bash
$ ./health.sh > /dev/null || echo "health check failed"
health check failed
```

**Step 13.** Remove the script again so the sample folder stays clean.

```bash
$ rm health.sh
```

## 5. Scheduling with cron (not run here)

- Crontab line = `minute hour day-of-month month day-of-week command`. `*` = every.
- Examples: `0 2 * * *` every day at 02:00; `*/15 * * * *` every 15 minutes; `0 9 * * 1-5` weekdays at 09:00.
- Use full paths in cron and send output to a log, because cron has a minimal environment.

**Step 14.** Edit and list my crontab.

```bash
$ crontab -e
$ crontab -l
```

_Not run here; output depends on the machine._

**Step 15.** Example entry: run the backup script daily at 02:00 and log the output.

```bash
$ 0 2 * * * /home/abhinav/backup.sh >> /home/abhinav/backup.log 2>&1
```

_Not run here; output depends on the machine._

## Quick reference

| Command / option        | What it does                              |
| ----------------------- | ----------------------------------------- | ---------------- |
| `ip a / ss -tulpn`      | addresses / listening ports               |
| `ping, dig, curl -I`    | reachability / DNS / HTTP                 |
| `ssh, scp, ssh-keygen`  | remote login / copy / keys                |
| `apt install            | dnf install`                              | install packages |
| `#!/bin/bash, chmod +x` | make a script runnable                    |
| `$1, $?, exit N`        | argument / last exit code / set exit code |
| `crontab -e`            | schedule jobs                             |

## Try it yourself

- Change `health.sh` to also fail if `access.log` contains a `500` status.
- Write the cron line that runs a script every 10 minutes.
- Write a script that takes a log filename as `$1` and prints its ERROR count.

## My questions / to revisit

-
