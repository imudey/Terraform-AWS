# Terraform – Troubleshooting Variables and Invalid References

![Terraform](https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![HCL](https://img.shields.io/badge/Language-HCL-blue)
![Status](https://img.shields.io/badge/Status-Resolved-success)

## 📌 Project Overview

While learning Terraform input variables and local values, I encountered several configuration issues when replacing hardcoded values with reusable variables.

Terraform returned an `Invalid reference` error because an AMI ID was not enclosed in quotation marks. I also discovered that references to Terraform variables and local values must not be enclosed in quotation marks.

Additionally, inconsistent EC2 instance types caused Terraform to propose changes to existing infrastructure.

This project documents the errors, troubleshooting process and corrections made to the configuration.

## 🎯 Objectives

- Understand how Terraform input variables work.
- Use local values to avoid repeating configuration.
- Replace hardcoded values with reusable references.
- Understand the difference between strings and Terraform expressions.
- Troubleshoot invalid reference errors.
- Identify inconsistent variable values.
- Validate configuration before planning infrastructure changes.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS EC2 | Virtual machine resources |
| HCL | Terraform configuration language |
| Input Variables | Reusable configuration values |
| Local Values | Store reusable expressions and values |

## ⚠️ The Problems

During configuration, I encountered three main issues.

### 1. Invalid Reference Error

Terraform returned the following error:

```text
Error: Invalid reference

A reference to a resource type must be followed
by at least one attribute access.
```

The issue was caused by an AMI value being written without quotation marks.

**Incorrect:**

```hcl
locals {
  instance_ami = ami-example
}
```

**Correct:**

```hcl
locals {
  instance_ami = "ami-example"
}
```

### 2. Incorrect Variable References

I initially placed quotation marks around Terraform references:

**Incorrect:**

```hcl
resource "aws_instance" "this" {
  ami           = "local.instance_ami"
  instance_type = "var.instance_type"
}
```

This caused Terraform to interpret the references as literal strings rather than expressions.

**Correct:**

```hcl
resource "aws_instance" "this" {
  ami           = local.instance_ami
  instance_type = var.instance_type
}
```

### 3. Inconsistent EC2 Instance Types

Another issue occurred when the existing EC2 instances were configured with `t3.micro`, but the input variable had a default value of `t2.micro`.

Terraform detected the difference and proposed changing the existing instance type:

```text
instance_type = "t3.micro" -> "t2.micro"
```

This highlighted the importance of ensuring that variable defaults match the intended infrastructure configuration.

**Corrected variables.tf:**

```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type for the web server"
  default     = "t3.micro"
}
```

Using the correct default prevented Terraform from proposing an unintended instance type change, assuming both resources were intended to use `t3.micro`.

## 🔍 Troubleshooting Process

### 1. Understanding Input Variables

I created an input variable to manage the EC2 instance type instead of hardcoding the value in each resource.

```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type for the web server"
  default     = "t3.micro"
}
```

The variable can then be referenced using:

```hcl
var.instance_type
```

### 2. Understanding Local Values

I used a `locals` block to store reusable configuration values.

```hcl
locals {
  instance_ami = "ami-example"
}
```

The AMI value must be enclosed in quotation marks because it is a string.

Local values can then be referenced using:

```hcl
local.instance_ami
```

### 3. Corrected EC2 Configuration

**ec2.tf**

```hcl
resource "aws_instance" "this" {
  ami           = local.instance_ami
  instance_type = var.instance_type
}
```

This configuration uses a local value for the AMI and an input variable for the instance type.

## ✅ Verification

After correcting the configuration, I ran the following commands:

```bash
terraform fmt
terraform validate
terraform plan
```

| Command | Purpose |
|---|---|
| `terraform fmt` | Formats Terraform files |
| `terraform validate` | Checks configuration syntax and validity |
| `terraform plan` | Reviews proposed infrastructure changes |

Terraform successfully validated the corrected configuration.

I also reviewed the plan to check that the variable changes did not introduce unintended EC2 modifications.

## 📚 Key Learnings

Through this troubleshooting exercise, I learned:

- How to define Terraform input variables.
- How to reference variables using `var.variable_name`.
- How to define local values using a `locals` block.
- How to reference local values using `local.variable_name`.
- Why string values must be enclosed in quotation marks.
- Why Terraform expressions must not be enclosed in quotation marks.
- How inconsistent variable defaults can trigger infrastructure changes.
- How to interpret and resolve an `Invalid reference` error.
- Why `terraform validate` and `terraform plan` are important during troubleshooting.

## 💡 Conclusion

This exercise helped me understand the difference between literal strings and Terraform expressions, as well as the importance of keeping variable values consistent with existing infrastructure.

Small configuration mistakes, such as incorrect quotation marks or inconsistent instance types, can cause Terraform errors or unexpected infrastructure changes.

By identifying and correcting these issues, I developed a better understanding of Terraform variables, local values and infrastructure planning.

## 🔐 Security Considerations

- AWS credentials and secret keys must never be committed to GitHub.
- Real infrastructure identifiers have been replaced with example values.
- AMI values are placeholders and must be replaced with valid AMI IDs before deployment.
- Terraform state files should be excluded from public repositories.
