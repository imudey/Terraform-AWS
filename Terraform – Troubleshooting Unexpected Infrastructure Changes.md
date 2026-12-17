# Terraform – Troubleshooting Unexpected Infrastructure Changes

![Terraform](https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Troubleshooting%20Documented-blue)

## 📌 Project Overview

While importing existing AWS EC2 instances into Terraform, I encountered unexpected infrastructure changes when running `terraform plan`.

Terraform proposed creating, modifying and destroying resources, even though my intention was to manage the existing infrastructure without unnecessarily replacing instances.

The objective was to troubleshoot the configuration, identify the root cause and align Terraform with the existing AWS infrastructure.

## 🎯 Objectives

- Import and manage existing AWS EC2 instances using Terraform.
- Configure multiple AWS regions using provider aliases.
- Understand unexpected changes in Terraform plans.
- Use input variables and local values to improve configuration.
- Avoid unnecessary EC2 instance replacements.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS EC2 | Virtual machine instances |
| AWS Provider | Manage AWS resources |
| Terraform State | Track existing infrastructure |
| HCL | Terraform configuration language |

## ⚠️ The Problem

During the troubleshooting process, `terraform plan` initially displayed unexpected infrastructure changes:

```text
Plan: 1 to add, 1 to change, 1 to destroy.
```

The plan proposed:

- Creating an additional EC2 instance.
- Modifying an existing EC2 instance.
- Destroying another EC2 instance.

Further investigation revealed that the Terraform configuration did not correctly match the existing infrastructure.

## 🔍 Troubleshooting Process

### 1. Configuring Multiple AWS Providers

I configured two AWS providers to manage resources in different regions:

- London: `eu-west-2`
- Stockholm: `eu-north-1`

**provider.tf**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# London provider
provider "aws" {
  region = "eu-west-2"
}

# Stockholm provider
provider "aws" {
  alias  = "stockholm"
  region = "eu-north-1"
}
```

### 2. Introducing Input Variables and Local Values

I moved repeated configuration values into Terraform variables and local values.

**variables.tf**

```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type for the web server"
  default     = "t3.micro"
}

locals {
  instance_ami        = "ami-xxxxxxxxxxxxxxxxx"
  instance_import_ami = "ami-yyyyyyyyyyyyyyyyy"
}
```

*Note: AMI IDs have been replaced with placeholders for portfolio purposes. Valid AMI IDs must be supplied before deployment.*

### 3. Identifying the Root Cause

The issue was in `ec2.tf`.

The imported Stockholm instance was incorrectly referencing:

```hcl
ami = local.instance_ami
```

This meant Terraform was trying to change its AMI to the London AMI.

Because changing an EC2 instance's AMI requires replacement, Terraform proposed destroying and recreating the imported instance.

### 4. Applying the Correction

I corrected the local variable reference so that each EC2 instance used its own AMI.

**ec2.tf**

```hcl
resource "aws_instance" "this" {
  ami           = local.instance_ami
  instance_type = var.instance_type
}

resource "aws_instance" "import" {
  provider      = aws.stockholm
  ami           = local.instance_import_ami
  instance_type = var.instance_type

  tags = {
    Name = "terraform import"
  }

  user_data_replace_on_change = false
}
```

## ✅ Verification

After correcting the configuration, I used the following commands to check the Terraform setup:

```bash
terraform fmt
terraform validate
terraform plan
```

- `terraform fmt` – Formats the Terraform configuration.
- `terraform validate` – Checks that the configuration is valid.
- `terraform plan` – Reviews the proposed infrastructure changes before applying them.

**Expected result:** Terraform should no longer propose replacing the imported EC2 instance because of an incorrect AMI reference.

*Final verification is pending confirmation from the latest Terraform plan.*

## 🔐 Security Considerations

Before publishing the project, I replaced infrastructure-specific identifiers with example placeholders.

For this public portfolio:

- AWS account IDs and resource-specific identifiers are not included.
- EC2 instance IDs, subnet IDs and security group IDs are omitted.
- AMI IDs are represented by placeholders.
- No AWS access keys, secret keys or credentials are included.
- Terraform state files are excluded from the repository.

The example configuration is intended for demonstration and must be updated with valid AWS resource values before use.

## 📚 Key Learnings

Through this troubleshooting exercise, I developed a better understanding of:

- How Terraform tracks infrastructure through state.
- How to configure multiple AWS providers and provider aliases.
- The difference between input variables and local values.
- How incorrect resource attributes can trigger unnecessary replacements.
- How to interpret Terraform plan output.
- Why reviewing infrastructure changes before running `terraform apply` is important.
- The importance of protecting sensitive infrastructure information when publishing projects.

## 💡 Conclusion

This project helped me understand how small configuration mistakes can result in significant infrastructure changes.

It reinforced the importance of understanding Terraform state, provider configurations, resource attributes and plan output before making changes to AWS infrastructure.

Rather than simply applying the proposed changes, I investigated the cause and corrected the configuration to better match the existing AWS resources.
