# Week 8 - Friday : Final Project - Full Stack Deploy with CI/CD

## Task
Tie the internship together: take a simple app and deploy it with a full pipeline.

**Requirements:**
1. App is containerized with a Dockerfile
2. Code is in a Git repo with a proper `.gitignore`
3. GitHub Actions workflow builds, tests, and pushes the Docker image
4. App is deployed to either a VM (EC2 + systemd/Nginx) or a Kubernetes cluster (Deployment + Service)
5. Basic monitoring (Prometheus/Grafana) or at least health-check logging is in place

## Solution (suggested architecture)
```
GitHub repo (app + Dockerfile + k8s manifests + workflow)
        |
GitHub Actions: build -> test -> docker build/push
        |
Kubernetes cluster: kubectl apply -f deployment.yaml,service.yaml
        |
Service exposed via NodePort/LoadBalancer
        |
Prometheus scrapes app metrics -> Grafana dashboard
```

**Checklist to submit:**
- [ ] Public/shared Git repo link
- [ ] Passing CI pipeline (screenshot or link)
- [ ] Live/reachable deployed app URL or demo
- [ ] Short README explaining the architecture and how to run it locally

**Explanation:** This final project is a condensed version of a real DevOps workflow: version control -> CI -> containerization -> deployment -> observability. It's meant to demonstrate everything covered across the 8 weeks in one working example.
