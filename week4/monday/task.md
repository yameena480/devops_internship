# Week 4 - Monday : Docker Intro - Images vs Containers

## Task
- Install Docker
- Pull the `nginx` image and run it as a container mapped to local port 8080
- List running containers and stop the container

## Solution
```bash
docker pull nginx
docker run -d --name my-nginx -p 8080:80 nginx

docker ps
curl http://localhost:8080

docker stop my-nginx
docker rm my-nginx
```

**Explanation:** An image is a read-only template; a container is a running instance of that image. `-p 8080:80` maps host port 8080 to container port 80. `-d` runs it detached (in the background).
