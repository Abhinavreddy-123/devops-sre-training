# Operational Pattern Matching with the Linux Grep Command

- **Duration:** 45m
- **Path section:** Ignition

## Summary

Going deeper with grep: regular expressions, extracting just the matching part, context lines, and turning logs into counts. This is the log-triage workflow I would use on a real incident.

## How to follow along

Start from the repo root. Practice files are in `linux/sample-data/` (`app.log`, `access.log`, `config.conf`, `names.txt`).

Output blocks below are real output from running the commands on those sample files. Dates, usernames and system details will differ on your machine. Steps marked _not run_ need a real Linux machine.

## 1. Anchors and whole words

- `^` = start of line, `$` = end of line. `-w` matches whole words only.

**Step 1.** Go to the practice folder.

```bash
$ cd linux/sample-data
```

**Step 2.** Lines that START with a given prefix (everything logged between 10:00 and 10:09).

```bash
$ grep "^2026-12-01 10:0" app.log
2026-12-01 10:00:01 INFO Service started
2026-12-01 10:00:05 INFO Connected to database
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:03:00 INFO Retrying request id=4821
2026-12-01 10:03:02 INFO Request id=4821 succeeded
```

**Step 3.** Lines that END with a pattern (slow queries reported in ms).

```bash
$ grep "ms$" app.log
2026-12-01 10:01:12 WARN Slow query took 2300ms
```

**Step 4.** Whole-word match: `WARN` as a word, not part of a longer word.

```bash
$ grep -w "WARN" app.log
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:15:44 WARN Disk usage at 85%
```

## 2. Extended regex (`-E`)

- `-E` turns on `|` (or), `+`, `?` and `{n}`. Without it I would have to escape them.

**Step 5.** Match either of two patterns.

```bash
$ grep -E "ERROR|WARN" app.log
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:15:44 WARN Disk usage at 85%
2026-12-01 10:20:10 ERROR Timeout while calling auth-service
```

**Step 6.** The same thing using two `-e` options.

```bash
$ grep -e "ERROR" -e "WARN" app.log
2026-12-01 10:01:12 WARN Slow query took 2300ms
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:15:44 WARN Disk usage at 85%
2026-12-01 10:20:10 ERROR Timeout while calling auth-service
```

**Step 7.** Drop comment lines and blank lines from a config file.

```bash
$ grep -vE "^(#|$)" config.conf
app_name=demo
port=8080
db_host=localhost
db_port=5432
log_level=info
```

## 3. Extract only the matching part (`-o`)

- `-o` prints just the matched text, not the whole line. Great for pulling out values.

**Step 8.** Pull out the query time.

```bash
$ grep -oE "[0-9]+ms" app.log
2300ms
```

**Step 9.** Pull out request IDs.

```bash
$ grep -oE "id=[0-9]+" app.log
id=4821
id=4821
```

**Step 10.** Pull out the IP addresses from the access log.

```bash
$ grep -oE "^[0-9]{1,3}(\.[0-9]{1,3}){3}" access.log
10.0.0.5
10.0.0.9
10.0.0.5
203.0.113.7
203.0.113.7
203.0.113.7
10.0.0.9
10.0.0.5
```

## 4. Context around a match

- `-A n` = n lines After, `-B n` = n lines Before, `-C n` = both. Shows what happened around an error.

**Step 11.** Show one line before and after the failed connection.

```bash
$ grep -C 1 "Connection refused" app.log
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:03:00 INFO Retrying request id=4821
```

**Step 12.** Show the line after each ERROR.

```bash
$ grep -A 1 "ERROR" app.log
2026-12-01 10:02:30 ERROR Timeout while calling payment-service
2026-12-01 10:02:31 ERROR Connection refused: payment-service:8443
2026-12-01 10:03:00 INFO Retrying request id=4821
--
2026-12-01 10:20:10 ERROR Timeout while calling auth-service
2026-12-01 10:21:00 INFO User login ok user=alice
```

## 5. From logs to counts (the useful part)

- Pattern: `grep -o ... | sort | uniq -c | sort -nr` = count and rank.

**Step 13.** How many lines per log level?

```bash
$ grep -oE "INFO|WARN|ERROR|DEBUG" app.log | sort | uniq -c | sort -nr
      6 INFO
      3 ERROR
      2 WARN
      1 DEBUG
```

**Step 14.** Which IP addresses hit the server most?

```bash
$ grep -oE "^[0-9.]+" access.log | sort | uniq -c | sort -nr
      3 203.0.113.7
      3 10.0.0.5
      2 10.0.0.9
```

**Step 15.** Who is failing to log in? (HTTP 401 = unauthorized) Count by IP.

```bash
$ grep ' 401$' access.log | grep -oE '^[0-9.]+' | sort | uniq -c
      3 203.0.113.7
```

**Step 16.** Which requests returned a server error (5xx)?

```bash
$ grep -E ' 5[0-9]{2}$' access.log
10.0.0.9 - - [01/Dec/2026:10:02:10 +0000] "GET /api/items HTTP/1.1" 500
```

## Quick reference

| Command / option | What it does                        |
| ---------------- | ----------------------------------- | --------- | -------------- |
| `^ / $`          | start / end of line                 |
| `-w`             | whole word                          |
| `-E`             | extended regex (                    | + ? {})   |
| `-o`             | print only the match                |
| `-A / -B / -C n` | context lines after / before / both |
| `[0-9]+`         | one or more digits                  |
| `sort            | uniq -c                             | sort -nr` | count and rank |

## Try it yourself

- Find which paths in `access.log` were requested most.
- Show every ERROR with 2 lines of context after it.
- Print only the usernames from the `User login ok` lines (hint: `-o 'user=[a-z]*'`).

## My questions / to revisit

-
