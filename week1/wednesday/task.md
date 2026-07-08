# Week 1 - Wednesday : Text Processing (grep, sed, awk)

## Task
Given a log file `app.log` with lines like:
`2026-08-10 10:23:11 ERROR Failed to connect to DB`
`2026-08-10 10:23:15 INFO Request handled`

- Count how many ERROR lines exist
- Print only the timestamp and message of ERROR lines
- Replace all occurrences of `ERROR` with `CRITICAL` in a new file

## Solution
```bash
# Count ERROR lines
grep -c "ERROR" app.log

# Print timestamp + message of ERROR lines
awk '/ERROR/ {print $1, $2, $4, $5, $6, $7}' app.log

# Replace ERROR with CRITICAL, write to new file
sed 's/ERROR/CRITICAL/g' app.log > app_updated.log
```

**Explanation:** `grep -c` counts matching lines. `awk` splits each line by whitespace into $1, $2, etc. so you can select specific fields. `sed 's/old/new/g'` does a global find-and-replace; redirecting to a new file keeps the original log intact.
