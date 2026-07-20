# Week 3 - Monday : Networking Basics (IP, DNS, Ports)

## Task
- Find your machine's local IP address
- Resolve a domain name to its IP using `dig` or `nslookup`
- Check which ports are open/listening on your machine

## Solution
```bash
# Local IP (macOS)
ipconfig getifaddr en0

# DNS resolution
dig github.com +short
nslookup github.com

# Listening ports (macOS/Linux)
lsof -i -P -n | grep LISTEN
# or
netstat -an | grep LISTEN
```

**Explanation:** DNS translates human-readable domains into IPs. `lsof -i` lists open network connections/ports, useful for checking whether a service (e.g., a web server) is actually listening.
