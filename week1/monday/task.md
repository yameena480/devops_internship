# Week 1 - Monday : Linux Filesystem Navigation & Permissions

## Task
- Explore the Linux filesystem hierarchy (`/`, `/etc`, `/var`, `/home`, etc.)
- Create a directory structure: `project/logs`, `project/scripts`, `project/data`
- Create a file `notes.txt` inside `project/` and change its permissions so only the owner can read/write it (600)
- Check the permissions using `ls -l`

## Solution
```bash
mkdir -p project/logs project/scripts project/data
touch project/notes.txt
chmod 600 project/notes.txt
ls -l project/notes.txt
# Output: -rw------- 1 user user 0 <date> project/notes.txt
```

**Explanation:** `chmod 600` sets read+write (6) for the owner and no permissions (0) for group/others. Use `chmod +x file` to make a script executable, and `ls -l` to always verify permission changes.
