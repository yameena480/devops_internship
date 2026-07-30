# Week 4 - Thursday : Docker Compose - Multi-Container Apps

## Task
Write a `docker-compose.yml` that runs a Node.js app and a MySQL database together.

## Solution
```yaml
version: "3.9"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    depends_on:
      - db
    environment:
      - DB_HOST=db
  db:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=secret
      - MYSQL_DATABASE=appdb
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

```bash
docker compose up -d
docker compose ps
docker compose logs -f app
docker compose down
```

**Explanation:** Compose lets you define and run multi-container apps from one YAML file. Services can reference each other by name (e.g., `db`), and `depends_on` controls startup order.
