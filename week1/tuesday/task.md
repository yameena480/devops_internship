# Week 1 - Tuesday : Shell Scripting Basics (Variables & Loops)

## Task
Write a shell script `server_check.sh` that:
- Takes a list of hostnames as arguments
- Loops through them and prints whether each one is reachable (use `ping`)

## Solution
```bash
#!/bin/bash
# server_check.sh
for host in "$@"; do
  if ping -c 1 -W 1 "$host" &> /dev/null; then
    echo "$host is UP"
  else
    echo "$host is DOWN"
  fi
done
```

Run it with:
```bash
chmod +x server_check.sh
./server_check.sh google.com github.com nonexistent.local
```

**Explanation:** `"$@"` expands to all script arguments as separate words. `-c 1` sends a single ping, `-W 1` sets a 1-second timeout so the script doesn't hang on unreachable hosts.
