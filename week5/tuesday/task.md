# Week 5 - Tuesday : GitHub Actions Basics

## Task
Create a GitHub Actions workflow that runs on every push to `main` and executes a simple test command.

## Solution
`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test
```

**Explanation:** `on` defines the trigger events. Each `job` runs on a fresh virtual machine (`runs-on`). `uses` calls a reusable action; `run` executes shell commands directly.
