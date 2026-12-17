
# AWS EC2 – Terraform Import Region Mismatch

![Terraform](https://img.shields.io/badge/Terraform-Infrastructure_as_Code-844FBA?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

## Project Overview

Successfully troubleshot a Terraform import failure caused by an incorrect AWS region.

**Objective:** Import an existing manually created EC2 instance into Terraform without recreating the infrastructure.

---

## 1. The Problem

My initial Terraform import returned:

```text
Error: Cannot import non-existent remote object
```

The EC2 instance existed in AWS, but Terraform could not locate it.

## 2. Investigation

I investigated the following:

- Checked the EC2 Instance ID.
- Confirmed the instance existed in AWS.
- Checked the Availability Zone.
- Compared the AWS region with my Terraform provider configuration.

**Root cause:** My EC2 instance was deployed in `eu-north-1b` (Stockholm), but my Terraform provider was configured for a different region.

## 3. The Solution

**Before – Incorrect region:**

```hcl
provider "aws" {
  region = "eu-west-2"
}
```

**After – Correct region:**

```hcl
provider "aws" {
  region = "eu-north-1"
}
```

I retried the import:

```bash
terraform import aws_instance.import i-0e46fbdc4afdc169b
```

## 4. Successful Result

![Success](https://img.shields.io/badge/Import-Successful-brightgreen)

```text
Import successful!
```

The existing EC2 instance was successfully imported into Terraform state.

## 5. Key Learning

- AWS Availability Zones belong to specific AWS regions.
- Terraform must use the correct region to locate existing resources.
- EC2 Instance IDs and AMI IDs serve different purposes.
- Terraform Import allows manually created infrastructure to be managed through Infrastructure as Code.

---

## Troubleshooting Summary

| Category | Details |
|---|---|
| Technology | Terraform and AWS |
| Service | EC2 |
| Error | Cannot import non-existent remote object |
| Root cause | Incorrect AWS region |
| Solution | Updated provider region |
| Outcome | Successful import |

**Key takeaway:** Always verify the AWS region and resource ID before importing existing infrastructure.

*Hands-on DevOps troubleshooting experience.*
