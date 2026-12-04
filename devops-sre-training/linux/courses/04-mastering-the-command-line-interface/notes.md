# Mastering the Command Line Interface (CLI)

- **Duration:** 1h 17m
- **Path section:** Linux Fundamentals

## Summary

Working faster on the command line: pipes, redirection, text processing, finding files, variables and shortcuts. Combining small commands with pipes is the core Linux idea.

## How to follow along

Start from the repo root. Practice files are in `linux/sample-data/` (`app.log`, `access.log`, `config.conf`, `names.txt`).

Output blocks below are real output from running the commands on those sample files. Dates, usernames and system details will differ on your machine. Steps marked _not run_ need a real Linux machine.

## 1. Pipes and redirection

- `|` sends the output of one command into the next.
- `>` writes to a file (overwrites), `>>` appends, `2>` redirects errors, `2>&1` merges errors into normal output.
- `<` feeds a file into a command.

**Step 1.** Go to the practice folder. Count how many files are here by piping `ls` into `wc`.

```bash
$ cd linux/sample-data
$ ls | wc -l
4
```

**Step 2.** Redirect output to a file, then append another line.

```bash
$ echo "first" > out.txt
$ echo "second" >> out.txt
$ cat out.txt
first
second
```

**Step 3.** Redirect errors separately from normal output.

```bash
$ ls nofile 2> err.txt
$ cat err.txt
ls: cannot access 'nofile': No such file or directory
```

**Step 4.** Send a file into a command with `<`.

```bash
$ wc -l < app.log
12
```

## 2. Text-processing toolbox

**Step 5.** First and last lines.

```bash
$ head -n 3 app.log
2026-12-01 10:00:01 INFO Service started
2026-12-01 10:00:05 INFO Connected to database
2026-12-01 10:01:12 WARN Slow query took 2300ms
$ tail -n 2 app.log
2026-12-01 10:22:13 INFO User login ok user=bob
2026-12-01 10:30:00 DEBUG Cache refreshed
```

**Step 6.** Sort, then count duplicates with `uniq -c` (needs sorted input), then rank.

```bash
$ sort names.txt | uniq -c | sort -nr
      3 apple
      2 banana
      1 mango
      1 cherry
```

**Step 7.** Cut out a column. Here field 3 (space separated) is the log level.

```bash
$ cut -d' ' -f3 app.log | sort | uniq -c
      1 DEBUG
      3 ERROR
      6 INFO
      2 WARN
```

**Step 8.** `awk` for more control: print the time of every ERROR.

```bash
$ awk '$3=="ERROR" {print $1, $2}' app.log
2026-12-01 10:02:30
2026-12-01 10:02:31
2026-12-01 10:20:10
```

**Step 9.** Change characters with `tr`.

```bash
$ echo "hello devops" | tr a-z A-Z
HELLO DEVOPS
```

**Step 10.** Split output to the screen and a file at once with `tee`.

```bash
$ grep ERROR app.log | tee errors.txt | wc -l
3
```

## 3. Finding files and running commands on them

**Step 11.** Find files by name.

```bash
$ find . -name "*.log"
./access.log
./app.log
```

**Step 12.** Feed the results to another command with `xargs`.

```bash
$ find . -name "*.log" | xargs wc -l
   8 ./access.log
  12 ./app.log
  20 total
```

**Step 13.** Wildcards (globbing): `*` any characters, `?` one character.

```bash
$ ls *.log
access.log
app.log
$ ls app.l?g
app.log
```

**Step 14.** Clean up the files created during this exercise so the sample folder stays tidy.

```bash
$ rm out.txt err.txt errors.txt
$ ls
access.log
app.log
config.conf
names.txt
```

## 4. Variables and command substitution

- Variables: `NAME=value` (no spaces), read with `$NAME`. `export` makes it visible to child programs.
- `$(command)` puts the output of a command inside another command.

**Step 15.** Set and use a variable.

```bash
$ NAME="Abhinav"
$ echo "Hello $NAME"
Hello Abhinav
```

**Step 16.** Command substitution.

```bash
$ echo "app.log has $(wc -l < app.log) lines"
app.log has 12 lines
```

**Step 17.** Make a variable available to programs I start.

```bash
$ export APP_ENV=dev
$ bash -c 'echo "env is $APP_ENV"'
env is dev
```

**Step 18.** Look at the search path for commands (output depends on the machine).

```bash
$ echo $PATH
```

_Not run here; output depends on the machine._

## 5. Productivity (interactive, not run here)

- `Tab` completes names, `Ctrl+R` searches history, `Ctrl+C` stops a command, `Ctrl+L` clears the screen, `!!` repeats the last command.

**Step 19.** Follow a log live while something happens.

```bash
$ tail -f /var/log/syslog
```

_Not run here; output depends on the machine._

**Step 20.** Create a shortcut for the current session (put it in `~/.bashrc` to keep it).

```bash
$ alias ll='ls -la'
```

_Not run here; output depends on the machine._

**Step 21.** See and re-run past commands.

```bash
$ history | tail
$ !42
```

_Not run here; output depends on the machine._

## Quick reference

| Command / option     | What it does                        |
| -------------------- | ----------------------------------- | ----------------------------- |
| `cmd1                | cmd2`                               | pipe output into next command |
| `> / >> / 2>`        | overwrite / append / errors to file |
| `sort                | uniq -c`                            | count duplicates              |
| `cut -d' ' -f3`      | take column 3                       |
| `find . -name '*.x'` | find files                          |
| `xargs`              | turn input lines into arguments     |
| `$(cmd)`             | use output of cmd                   |
| `tee`                | write to screen and file            |

## Try it yourself

- Count how many distinct log levels appear in `app.log`.
- Find all `.log` files and print how many lines each has.
- Save only the WARN lines to `warn.txt` and display how many there are.

## My questions / to revisit

-
