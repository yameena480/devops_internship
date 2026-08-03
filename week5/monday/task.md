# Week 5 - Monday : CI/CD Concepts

## Task
Research and summarize, in your own words:
- What Continuous Integration (CI) means
- What Continuous Delivery vs Continuous Deployment means
- Draw (in text) a simple pipeline: code push -> build -> test -> deploy

## Solution
**CI (Continuous Integration):** Developers frequently merge code into a shared branch; each merge triggers an automated build + test run to catch issues early.

**Continuous Delivery:** Code is automatically built, tested, and packaged so it's *always ready* to deploy, but the final deploy to production is a manual trigger.

**Continuous Deployment:** Same as delivery, but every change that passes the pipeline is deployed to production automatically, with no manual step.

**Simple pipeline:**
```
Code Push -> Build -> Run Tests -> Package (e.g. Docker image) -> Deploy to Staging -> (Manual/Auto) Deploy to Production
```

**Explanation:** CI/CD reduces integration problems, catches bugs early, and makes releases fast and repeatable instead of manual and error-prone.
