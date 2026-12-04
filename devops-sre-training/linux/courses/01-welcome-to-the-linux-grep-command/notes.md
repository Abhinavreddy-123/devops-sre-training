# Welcome to the Linux Grep Command

## 1. What grep does

- Syntax: `grep [options] PATTERN [FILE...]`. It prints every line that contains the pattern.
- It reads from files or from a pipe, so it combines with almost every other command.
- Exit status: 0 if something matched, 1 if nothing matched. Scripts use that (`grep -q`).

## 2. Basic searches

$ grep "ERROR" app.log

$ grep -i "timeout" app.log

$ grep -n "WARN" app.log

**Step 6.** Count matching lines with `-c` instead of printing them.

```bash
$ grep -c "INFO" app.log
6
```

**Step 7.** Invert the match with `-v`: show everything except INFO lines.

```bash
$ grep -v "INFO" app.log
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:15:44 WARN Disk usage at 85%
2026-12-01 10:20:10 ERROR Timeout while calling auth-service
2026-12-01 10:30:00 DEBUG Cache refreshed
```

## 3. Searching many files

**Step 8.** Search a whole folder recursively with `-r`. Output is `file:line:text`.

```bash
$ grep -rn "payment" .
./app.log:4:2026-12-01 10:02:30 ERROR Timeout while calling payment-service
./app.log:5:2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
```

**Step 9.** List only the names of files that match with `-l`.

```bash
$ grep -rl "login" .
./access.log
./app.log
```

**Step 10.** Search from a pipe instead of a file.

```bash
$ cat app.log | grep "WARN"
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:15:44 WARN Disk usage at 85%
```

**Step 11.** Use the exit status to branch in a script (`-q` = quiet).

```bash
$ grep -q "ERROR" app.log && echo "errors present"
errors present
```

## 4. On a real server (not run here)

- Searching live system state needs a real machine; output depends on it.

**Step 12.** Find a running process by name.

```bash
$ ps aux | grep nginx
```

_Not run here; output depends on the machine._

**Step 13.** Search the auth log for failed SSH logins.

```bash
$ sudo grep "Failed password" /var/log/auth.log
```

_Not run here; output depends on the machine._

## Quick reference

| Command / option    | What it does                |
| ------------------- | --------------------------- |
| `grep PATTERN file` | print matching lines        |
| `-i`                | ignore case                 |
| `-n`                | show line numbers           |
| `-c`                | count matches               |
| `-v`                | invert (non-matching lines) |
| `-r`                | recurse into folders        |
| `-l`                | only file names             |
| `-q`                | quiet, exit status only     |

## Try it yourself

- Count how many ERROR lines there are in `app.log`.
- List every line that is not a comment in `config.conf` (hint: `-v '^#'`).
- Find all lines that mention `user=` in `app.log`.

## My questions / to revisit

-
