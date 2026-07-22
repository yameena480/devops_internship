# Week 3 - Wednesday : Firewalls (ufw) & Security Groups

## Task
- On a Linux server, allow only SSH (22) and HTTP (80) through the firewall, block everything else
- Understand the cloud equivalent: AWS Security Groups

## Solution
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw status verbose
```

**AWS Security Group equivalent:**
- Inbound rule: TCP 22 from your IP only
- Inbound rule: TCP 80 from 0.0.0.0/0 (public web traffic)
- All other inbound traffic denied by default

**Explanation:** `ufw` (Uncomplicated Firewall) is a simple wrapper around `iptables`. Security Groups do the same job at the cloud infrastructure level, acting as a virtual firewall for your instances.
