# Week 3 - Thursday : Web Servers - Nginx Basics

## Task
- Install Nginx
- Serve a static HTML page on port 80
- Configure a basic reverse proxy to a local app running on port 3000

## Solution
```bash
# Install (Ubuntu)
sudo apt update && sudo apt install -y nginx

# Static file
echo "<h1>Hello from Nginx</h1>" | sudo tee /var/www/html/index.html
sudo systemctl restart nginx
```

Reverse proxy config (`/etc/nginx/sites-available/default`):
```
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
```bash
sudo nginx -t          # test config
sudo systemctl reload nginx
```

**Explanation:** `proxy_pass` forwards incoming requests to your app server, letting Nginx handle TLS, load balancing, and static assets in front of your application.
