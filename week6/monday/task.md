# Week 6 - Monday : Kubernetes Architecture & Minikube Setup

## Task
- Install `minikube` and `kubectl`
- Start a local cluster
- Verify the cluster is running and explore its nodes

## Solution
```bash
brew install minikube kubectl   # macOS

minikube start
kubectl get nodes
kubectl cluster-info
```

**Key concepts:**
- **Control Plane:** manages the cluster (API server, scheduler, controller manager, etcd)
- **Node:** a worker machine that runs your containers
- **Pod:** the smallest deployable unit, wraps one or more containers

**Explanation:** Minikube spins up a single-node local Kubernetes cluster for learning/testing. `kubectl` is the CLI used to interact with any Kubernetes cluster.
