# Week 5 - Thursday : CD - Deploying via Pipeline

## Task
Extend the pipeline so that after tests pass on `main`, it builds a Docker image and pushes it to Docker Hub.

## Solution
```yaml
  deploy:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: myuser/myapp:latest
```

**Explanation:** `needs` makes this job wait for `build-and-test` to succeed. `if` restricts deployment to the `main` branch. Secrets (`secrets.DOCKERHUB_USERNAME`) are stored securely in the repo settings, never hardcoded.
