# CI/CD Pipelines
## Overview
Our continuous integration and deployment pipeline is built using GitHub Actions, with infrastructure managed through Terraform.
Initial Infrastructure Setup
To enable collaborative infrastructure management between local development and GitHub Actions, we established a centralized state management system using AWS services. The core components include:

S3 bucket for Terraform state storage
DynamoDB table for state locking

This setup was initially created using a master AWS account. Below is the Terraform configuration that establishes these foundational components:
```terraform
# Configure AWS Provider
provider "aws" {
  region = "eu-west-2"
}

# Create S3 bucket for Terraform state
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state-bucket-<ID>"

  # Prevent accidental deletion of this S3 bucket
  lifecycle {
    prevent_destroy = true
  }
}

# Enable versioning for state files
resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

# Enable server-side encryption by default
resource "aws_s3_bucket_server_side_encryption_configuration" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Block all public access to the S3 bucket
resource "aws_s3_bucket_public_access_block" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# Create DynamoDB table for state locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}

# Backend configuration
# terraform {
#   backend "s3" {
#     bucket         = "my-terraform-state-bucket-<ID>"
#     key            = "<project-name>-terraform.tfstate"
#     region         = "eu-west-2"
#     encrypt        = true
#     dynamodb_table = "terraform-state-locks"
#   }
# }
```
## Security and Authentication Setup
Several authentication mechanisms were established to enable secure CI/CD operations:
1. AWS Authentication: Implemented using OpenID Connect, providing a more secure alternative to traditional access keys. While set up manually, this could be automated via Terraform in the future.
2. Docker Hub Integration: Configured using a dedicated personal access token for GitHub Actions, enabling controlled access for container image management.
3. EC2 Access: SSH key pair created in AWS and stored as EC2_SSH_KEY in GitHub Secrets for secure instance access during deployments.
4. API Integration: Established Visual Crossing API access through a developer key for weather data services.
This configuration provides a secure and maintainable foundation for our CI/CD processes while maintaining flexibility for future improvements.