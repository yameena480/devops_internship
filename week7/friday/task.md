# Week 7 - Friday : Deploying an App on EC2

## Task
Deploy a simple Node.js app on an EC2 instance and keep it running with systemd (from Week 3).

## Solution
```bash
# On the EC2 instance
sudo yum install -y nodejs   # Amazon Linux
git clone https://github.com/<you>/my-node-app.git
cd my-node-app
npm install
```

Create `/etc/systemd/system/myapp.service` (same pattern as Week 3, Day 5), then:
```bash
sudo systemctl daemon-reload
sudo systemctl enable myapp
sudo systemctl start myapp
```

Open port 3000 (or put Nginx in front on port 80) in the instance's Security Group.

**Explanation:** This ties together EC2 provisioning, app deployment, and process supervision - a realistic mini version of deploying a real service to the cloud.
