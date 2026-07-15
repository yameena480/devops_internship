# Week 2 - Wednesday : Resolving Merge Conflicts

## Task
- Create two branches that both modify the same line in a file
- Merge them and resolve the resulting conflict manually

## Solution
```bash
git checkout -b branch-a
echo "version=1.0" > version.txt
git add . && git commit -m "branch-a: set version 1.0"

git checkout main
git checkout -b branch-b
echo "version=2.0" > version.txt
git add . && git commit -m "branch-b: set version 2.0"

git checkout main
git merge branch-a
git merge branch-b   # CONFLICT occurs here
```
Open `version.txt`, resolve the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), then:
```bash
git add version.txt
git commit -m "Resolve version conflict"
```

**Explanation:** Git can't auto-merge when the same line changed differently on two branches. You manually pick/combine the correct content, remove conflict markers, stage the file, and commit to finish the merge.
