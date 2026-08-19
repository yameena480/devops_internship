# Week 7 - Wednesday : VPC & Security Groups

## Task
- Understand the default VPC structure (subnets, route tables, internet gateway)
- Create a Security Group that only allows inbound traffic on port 22 from your own IP

## Solution
```bash
# Get your public IP
MY_IP=$(curl -s ifconfig.me)

# Create security group
aws ec2 create-security-group \
  --group-name intern-sg \
  --description "SSH only from my IP"

aws ec2 authorize-security-group-ingress \
  --group-name intern-sg \
  --protocol tcp --port 22 \
  --cidr ${MY_IP}/32
```

**Explanation:** A VPC is your isolated virtual network in AWS. Security Groups act as a stateful firewall at the instance level; scoping SSH access to a single IP (`/32`) dramatically reduces attack surface compared to `0.0.0.0/0`.
