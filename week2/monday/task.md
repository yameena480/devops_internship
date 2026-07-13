# Week 2 - Monday : Git Basics (init, add, commit, log)

## Task
- Initialize a new Git repository
- Create a file `README.md`, stage it, and commit it
- View the commit history

## Solution
```bash
git init my-devops-repo
cd my-devops-repo
echo "# My DevOps Repo" > README.md
git add README.md
git commit -m "Initial commit: add README"
git log --oneline
```

**Explanation:** `git init` creates a `.git` folder to track changes. `git add` stages files, `git commit` snapshots them. `git log --oneline` gives a compact history view.
