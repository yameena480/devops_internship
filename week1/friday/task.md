# Week 1 - Friday : Package Management & System Monitoring

## Task
- Install a package using your OS package manager (`brew` on macOS, `apt` on Ubuntu)
- Check disk usage and memory usage
- Find the top 5 processes consuming the most CPU

## Solution
```bash
# macOS
brew install htop

# Ubuntu
sudo apt update && sudo apt install -y htop

# Disk usage
df -h

# Memory usage
free -h   # Linux
vm_stat   # macOS equivalent

# Top 5 CPU-consuming processes
ps aux --sort=-%cpu | head -6
```

**Explanation:** `df -h` shows disk usage in human-readable form. `ps aux --sort=-%cpu` sorts processes by CPU descending; `head -6` keeps the header row plus the top 5 processes.
