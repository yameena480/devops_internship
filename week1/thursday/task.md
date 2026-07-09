# Week 1 - Thursday : Process Management & Cron Jobs

## Task
- List all running processes and find the process ID (PID) of any running `nginx` (or any process you have)
- Kill a process by PID safely
- Schedule a cron job that appends the current date to `/tmp/heartbeat.log` every 5 minutes

## Solution
```bash
# List processes and filter
ps aux | grep nginx

# Kill gracefully, then force if needed
kill <PID>
kill -9 <PID>   # only if it doesn't terminate

# Edit crontab
crontab -e
```
Add this line inside the crontab editor:
```
*/5 * * * * echo $(date) >> /tmp/heartbeat.log
```

**Explanation:** `ps aux` shows all processes; `kill` sends SIGTERM (graceful), `kill -9` sends SIGKILL (forceful, last resort). The cron syntax `*/5 * * * *` means "every 5 minutes, every hour, every day."
