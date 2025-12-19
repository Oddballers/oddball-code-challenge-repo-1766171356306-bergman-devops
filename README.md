# oddball-code-challenge-repo-1766171356306-bergman-devops

# Coding Challenge

## Problem Description
Josh, as part of your application for the Devops position, you are tasked with creating a deployment pipeline using AWS services. This challenge is designed to test your expertise at a senior level in managing cloud infrastructure and automation.

## Requirements
1. Set up an EC2 instance that runs a simple web server.
2. Use Terraform to manage the infrastructure as code, ensuring that it can be deployed and destroyed easily.
3. Configure an S3 bucket for static file storage and ensure that the web server can serve files from this bucket.
4. Implement ECS to containerize the application and manage the deployment of multiple instances.
5. Ensure that the solution is scalable and follows best practices in security and efficiency.

## Technical Specifications  
- Use Terraform version 1.0 or later.
- Ensure that the AWS CLI is configured correctly for deployment.
- The EC2 instance should run an Amazon Linux 2 AMI.
- The web server should be accessible over the internet.
- Follow the principle of least privilege for IAM roles.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0" # Amazon Linux 2
  instance_type = "t2.micro"

  tags = {
    Name = "WebServer"
  }
}

resource "aws_s3_bucket" "static_files" {
  bucket = "my-static-files-bucket"
  acl    = "private"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-ecs-cluster"
}

resource "aws_ecs_task_definition" "web_task" {
  family                   = "web"
  network_mode            = "bridge"
  requires_compatibilities = ["EC2"]

  container_definitions = jsonencode([{
    name      = "web"
    image     = "nginx:latest"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 80
      hostPort      = 80
    }]
  }])
}
```

### File 2: `user_data.sh`
```bash
#!/bin/bash
yum update -y
yum install -y httpd
service httpd start
chkconfig httpd on
echo "<h1>Hello from AWS EC2!</h1>" > /var/www/html/index.html
```

### File 3: `variables.tf`
```hcl
variable "region" {
  description = "The AWS region to deploy resources"
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  default     = "t2.micro"
}

variable "bucket_name" {
  description = "S3 bucket name"
  default     = "my-static-files-bucket"
}
```

## Sample Data (if applicable)
No specific sample data is required for this challenge.

## Evaluation Criteria
- Correctness and functionality of the deployed infrastructure.
- Adherence to best practices in security and resource management.
- Quality and clarity of the Terraform code.
- Scalability of the solution.

## Submission Instructions
Please package your Terraform files and any scripts into a ZIP file and submit it via the provided portal. Ensure that the ZIP file is named `Josh_DevOps_Challenge.zip`.