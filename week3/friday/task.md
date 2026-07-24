# Week 3 - Friday : Systemd Services

## Task
Create a systemd service that runs a simple Python script continuously and restarts it automatically if it crashes.

## Solution
`app.py`:
```python
import time
while True:
    print("Service running...")
    time.sleep(5)
```

`/etc/systemd/system/myapp.service`:
```
[Unit]
Description=My Simple App Service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=always
User=ubuntu

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable myapp
sudo systemctl start myapp
sudo systemctl status myapp
```

**Explanation:** `Restart=always` makes systemd auto-restart the process if it fails. `enable` makes it start on boot. This is the standard way to run background services on Linux.
