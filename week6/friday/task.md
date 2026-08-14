# Week 6 - Friday : Scaling & Rolling Updates

## Task
- Scale the nginx Deployment from 3 to 5 replicas
- Update the image version and perform a rolling update
- Roll back if needed

## Solution
```bash
# Scale
kubectl scale deployment nginx-deployment --replicas=5

# Rolling update to a new image version
kubectl set image deployment/nginx-deployment nginx=nginx:1.27
kubectl rollout status deployment/nginx-deployment

# Rollback if something goes wrong
kubectl rollout undo deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
```

**Explanation:** Kubernetes rolling updates replace old Pods with new ones gradually, avoiding downtime. `rollout undo` reverts to the previous ReplicaSet if the new version has issues.
