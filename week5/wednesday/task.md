# Week 5 - Wednesday : Building a Full CI Pipeline (Build + Test + Lint)

## Task
Extend yesterday's workflow to add linting and a build step, and make it fail fast if lint fails.

## Solution
```yaml
name: CI

on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

**Explanation:** `npm ci` is preferred in CI over `npm install` because it installs exact versions from `package-lock.json`, giving reproducible builds. Steps run sequentially and the job stops at the first failing step.
