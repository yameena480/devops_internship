# Week 2 - Thursday : GitHub - Remotes, Push/Pull, Pull Requests

## Task
- Connect a local repo to a remote GitHub repository
- Push your `main` branch
- Create a feature branch, push it, and open a Pull Request

## Solution
```bash
git remote add origin https://github.com/<username>/<repo>.git
git branch -M main
git push -u origin main

git checkout -b feature/readme-update
echo "## Setup Instructions" >> README.md
git add README.md
git commit -m "Add setup instructions"
git push -u origin feature/readme-update
```
Then open GitHub in the browser, select the pushed branch, and click **"Compare & pull request"**.

**Explanation:** `git remote add` links the local repo to GitHub. `-u` sets the upstream so future `git push`/`git pull` don't need the remote/branch specified. PRs let teammates review before merging into `main`.
