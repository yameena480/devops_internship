# Week 8 - Thursday : Infrastructure as Code Intro - Terraform Basics

## Task
Write a minimal Terraform config that provisions an S3 bucket.

## Solution
`main.tf`:
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "intern_bucket" {
  bucket = "devops-intern-terraform-bucket-2026"
}
```

```bash
terraform init
terraform plan
terraform apply
terraform destroy   # cleanup
```

**Explanation:** Terraform lets you define infrastructure declaratively in code, track it in version control, and apply/destroy it repeatably instead of clicking through the AWS console manually.
