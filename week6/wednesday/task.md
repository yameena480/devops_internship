# Week 6 - Wednesday : Services & Networking

## Task
Expose the nginx Deployment from yesterday internally and externally.

## Solution
`service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f service.yaml
kubectl get services
minikube service nginx-service --url
```

**Explanation:** A Service gives a stable network endpoint for a set of Pods (which have ephemeral IPs). `ClusterIP` (default) exposes it internally only; `NodePort` also exposes it on a static port on every node, useful for local testing.
