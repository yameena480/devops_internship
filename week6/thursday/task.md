# Week 6 - Thursday : ConfigMaps & Secrets

## Task
- Store non-sensitive config in a ConfigMap and sensitive data in a Secret
- Mount both as environment variables in a Pod

## Solution
```bash
kubectl create configmap app-config --from-literal=APP_ENV=production
kubectl create secret generic app-secret --from-literal=DB_PASSWORD=supersecret
```

Pod spec snippet:
```yaml
containers:
  - name: app
    image: my-node-app
    envFrom:
      - configMapRef:
          name: app-config
      - secretRef:
          name: app-secret
```

**Explanation:** ConfigMaps hold plain configuration; Secrets hold sensitive values (base64-encoded, and can be encrypted at rest). `envFrom` injects all keys from either as environment variables into the container.
