# Week 3 - Tuesday : SSH & Key-Based Authentication

## Task
- Generate an SSH key pair
- Copy the public key to a remote server for passwordless login
- Connect to the server via SSH

## Solution
```bash
# Generate a key pair (ed25519 recommended)
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy public key to remote server
ssh-copy-id user@remote-server-ip

# Connect
ssh user@remote-server-ip
```

If `ssh-copy-id` isn't available:
```bash
cat ~/.ssh/id_ed25519.pub | ssh user@remote-server-ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**Explanation:** SSH key auth is more secure than passwords. The private key stays on your machine; the public key is placed in `~/.ssh/authorized_keys` on the server, which verifies your identity cryptographically.
