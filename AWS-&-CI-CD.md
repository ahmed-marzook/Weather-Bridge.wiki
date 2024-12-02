# AWS & Terraform Infrastructure

## AWS Architecture

### Infrastructure Components
```mermaid
graph TD
    Route53[Route 53] --> CloudFront[CloudFront]
    CloudFront --> S3[S3 Static Site]
    CloudFront --> ALB[Application Load Balancer]
    ALB --> ECS[ECS Fargate]
    ECS --> ElastiCache[ElastiCache Redis]
```

## Terraform Configuration

### Provider Setup
```hcl
# providers.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
  
  backend "s3" {
    bucket         = "weatherbridge-terraform-state"
    key            = "state/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}
```

### VPC Configuration
```hcl
# vpc.tf
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"

  name = "weatherbridge-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-west-2a", "us-west-2b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true
}
```

### ECS Fargate Setup
```hcl
# ecs.tf
resource "aws_ecs_cluster" "main" {
  name = "weatherbridge-cluster"
}

resource "aws_ecs_task_definition" "app" {
  family                   = "weatherbridge-app"
  network_mode            = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                     = 256
  memory                  = 512

  container_definitions = jsonencode([
    {