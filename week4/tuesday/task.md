# Week 4 - Tuesday : Writing Dockerfiles

## Task
Write a Dockerfile for a simple Node.js app and build/run it.

## Solution
`app.js`:
```javascript
const http = require('http');
http.createServer((req, res) => res.end('Hello from Docker!')).listen(3000);
```

`Dockerfile`:
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY app.js .
EXPOSE 3000
CMD ["node", "app.js"]
```

```bash
docker build -t my-node-app .
docker run -d -p 3000:3000 my-node-app
curl http://localhost:3000
```

**Explanation:** Each Dockerfile instruction creates a layer. `WORKDIR` sets the working directory inside the image, `EXPOSE` documents the port, and `CMD` defines the default command run when the container starts.
