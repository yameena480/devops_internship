# Week 2 - Friday : Git Workflows & .gitignore

## Task
- Create a `.gitignore` file that excludes `node_modules/`, `*.log`, and `.env`
- Learn the basics of Git Flow (main, develop, feature/*, release/*, hotfix/*)

## Solution
```bash
cat > .gitignore << 'EOG'
node_modules/
*.log
.env
EOG

git add .gitignore
git commit -m "Add .gitignore"
```

**Git Flow branches:**
- `main` - production-ready code
- `develop` - integration branch for features
- `feature/*` - new features, branched from develop
- `release/*` - stabilizing a release before merging to main
- `hotfix/*` - urgent production fixes, branched from main

**Explanation:** `.gitignore` prevents secrets, dependencies, and logs from being committed. Git Flow gives a predictable structure for teams working on features, releases, and urgent fixes simultaneously.
