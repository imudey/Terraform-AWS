
# Terraform – Troubleshooting Unexpected Infrastructure Changes

![Terraform](https://img.shields.io/badge/Terraform-Infrastructure_as_Code-844FBA?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

## Project Overview

While importing an existing AWS EC2 instance into Terraform, I encountered unexpected infrastructure changes when running `terraform plan`.

**Objective:** Align my Terraform configuration with the existing AWS infrastructure without unnecessarily creating, modifying or destroying EC2 instances.

---

## 1. The Problem

My initial Terraform plan returned:

```text
Plan: 1 to add, 1 to change, 1 to destroy.
```

Terraform proposed:

- Creating `aws_instance.number2`.
- Updating `aws_instance.import`.
- Destroying `aws_instance.this`.

I needed to understand why Terraform was proposing these changes before proceeding.

## 2. Investigation

I carefully reviewed the Terraform execution plan and identified three issues:

| Resource | Issue identified |
|---|---|
| `aws_instance.number2` | Present in configuration but not in Terraform state. |
| `aws_instance.this` | Present in Terraform state but missing from configuration. |
| `aws_instance.import` | Missing existing resource attributes, including its Name tag. |

I also identified that my EC2 instances were deployed in different AWS regions.

---

## 3. The Solution

### A. Corrected the resource configuration

I removed the unnecessary `aws_instance.number2` resource block and restored the configuration for `aws_instance.this`.

This prevented Terraform from proposing an unnecessary creation and helped ensure the existing resource remained managed.

### B. Corrected the imported resource

I added the missing attributes to my imported EC2 resource:

```hcl
resource "aws_instance" "import" {
  provider      = aws.stockholm
  ami           = "ami-040bf97b1644734d8"
  instance_type = "t3.micro"

  tags = {
    Name = "terraform import"
  }

  user_data_replace_on_change = false
}
```

### C. Configured multiple AWS regions

I used AWS provider aliases to manage resources in both London and Stockholm.

```hcl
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

I referenced the Stockholm provider inside the imported EC2 resource.

---

## 4. Verification

After making the corrections, I repeatedly ran:

```bash
terraform plan
```

The final result was:

![Success](https://img.shields.io/badge/Terraform_Plan-No_Changes-brightgreen)

```text
No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure
against your configuration and found no differences.
```

### Final Terraform Plan

| Action | Result |
|---|---:|
| Resources to add | 0 |
| Resources to change | 0 |
| Resources to destroy | 0 |

---

## 5. Key Learning

- Terraform compares configuration against its state file and real infrastructure.
- Removing a resource block can cause Terraform to propose its destruction.
- Adding a resource block without an existing state entry can cause Terraform to propose its creation.
- Missing configuration attributes can cause unwanted updates.
- Provider aliases allow Terraform to manage infrastructure across multiple AWS regions.
- Always review `terraform plan` before running `terraform apply`.

---

## Troubleshooting Summary

| Category | Details |
|---|---|
| Technologies | Terraform and AWS |
| Service | EC2 |
| Initial issue | Unexpected create, update and destroy actions |
| Root cause | Configuration and state mismatches |
| Solution | Corrected resource blocks, attributes and provider references |
| Final outcome | No changes required |

**Key takeaway:** Always investigate Terraform execution plans carefully before applying changes. Understanding the difference between configuration, state and real infrastructure helps prevent accidental infrastructure changes.

*Hands-on DevOps troubleshooting experience.*
