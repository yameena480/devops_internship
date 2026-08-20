# Week 7 - Thursday : AWS CLI & Automation

## Task
Write a shell script that uses the AWS CLI to list all running EC2 instances and their public IPs.

## Solution
```bash
#!/bin/bash
# list_running_instances.sh
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PublicIpAddress,InstanceType]" \
  --output table
```

**Explanation:** `--query` uses JMESPath to extract only the fields you need from the AWS API's JSON response, and `--output table` formats it for easy reading - this pattern is common for building simple infra automation/reporting scripts.
