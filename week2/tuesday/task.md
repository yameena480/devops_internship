# Week 2 - Tuesday : Branching & Merging

## Task
- Create a new branch `feature/logging`
- Make a change and commit it on that branch
- Merge it back into `main`

## Solution
```bash
git checkout -b feature/logging
echo "logging enabled=true" > config.txt
git add config.txt
git commit -m "Add logging config"

git checkout main
git merge feature/logging
```

**Explanation:** `checkout -b` creates and switches to a new branch in one step. Merging brings the feature branch's commits into `main`; Git fast-forwards if there's no divergent history.
