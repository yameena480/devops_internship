# Week 7 - Monday : AWS IAM & EC2 Basics

## Task
- Create an IAM user with limited permissions (EC2 read-only)
- Launch a small EC2 instance (t2.micro / t3.micro)
- SSH into it

## Solution
```bash
# Via AWS CLI - create IAM user
aws iam create-user --user-name devops-intern
aws iam attach-user-policy --user-name devops-intern \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess

# Launch EC2 instance
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --instance-type t2.micro \
  --key-name my-key \
  --security-groups default

# SSH in
ssh -i my-key.pem ec2-user@<public-ip>
```

**Explanation:** IAM controls *who* can do *what* in AWS (principle of least privilege). EC2 instances are virtual servers; the key pair provides SSH access instead of a password.
