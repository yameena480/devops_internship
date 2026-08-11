# Week 6 - Tuesday : Pods & Deployments

## Task
- Write a Deployment manifest that runs 3 replicas of an nginx pod
- Apply it and verify the pods are running

## Solution
`deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get deployments
```

**Explanation:** A Deployment manages a set of identical Pods (via `replicas`) and automatically replaces any Pod that crashes, keeping the desired state.
