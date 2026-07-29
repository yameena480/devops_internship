# Week 4 - Wednesday : Docker Volumes & Networking

## Task
- Run a MySQL container with a named volume so data persists across restarts
- Create a custom Docker network and connect two containers so they can talk by name

## Solution
```bash
# Named volume for persistent data
docker volume create mysql-data
docker run -d --name my-mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  -v mysql-data:/var/lib/mysql \
  mysql:8

# Custom network
docker network create app-net
docker run -d --name backend --network app-net my-node-app
docker run -d --name db --network app-net -e MYSQL_ROOT_PASSWORD=secret mysql:8
# backend can now reach the db at hostname 'db'
```

**Explanation:** Volumes persist data outside the container's writable layer, surviving container removal. A custom bridge network gives containers DNS resolution by container name, avoiding hardcoded IPs.
