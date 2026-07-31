# Week 4 - Friday : Docker Best Practices & Image Optimization

## Task
- Reduce the size of a Docker image using a multi-stage build
- Add a `.dockerignore` file

## Solution
```dockerfile
# Stage 1: build
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: run
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]
```

`.dockerignore`:
```
node_modules
.git
*.log
Dockerfile
```

**Explanation:** Multi-stage builds keep build tools out of the final image, drastically shrinking size. `.dockerignore` speeds up builds and prevents accidentally copying secrets or unnecessary files into the image.
