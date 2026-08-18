# Week 7 - Tuesday : S3 Storage

## Task
- Create an S3 bucket
- Upload a file to it
- Make a single object publicly readable (understand the risk)

## Solution
```bash
aws s3 mb s3://my-devops-intern-bucket-2026

aws s3 cp report.txt s3://my-devops-intern-bucket-2026/

aws s3api put-object-acl \
  --bucket my-devops-intern-bucket-2026 \
  --key report.txt \
  --acl public-read
```

**Explanation:** S3 is object storage, great for backups, static assets, and logs. Public ACLs should be used sparingly and deliberately - accidental public buckets are one of the most common cloud security mistakes.
