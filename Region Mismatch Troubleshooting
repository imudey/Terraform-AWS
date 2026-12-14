Overview
While practising Terraform Import, I attempted to import an existing AWS EC2 instance into Terraform management.

The import initially failed because Terraform was configured to use the wrong AWS region.

Technologies Used
Terraform
AWS EC2
AWS Provider
AWS Management Console
Issue Encountered
My initial Terraform import command returned:

text
Error: Cannot import non-existent remote object
Terraform could not locate the EC2 instance, even though it existed in AWS.

Investigation
I investigated the issue by:

Checking the EC2 Instance ID.
  Confirming that the instance existed in AWS.
  Checking the Availability Zone in the AWS Console.
  Comparing the instance's region with my Terraform provider configuration.
  I discovered that my EC2 instance was deployed in Availability Zone eu-north-1b, which belongs to the eu-north-1 region.

However, my Terraform provider was configured for a different region.

Solution
I updated my AWS provider configuration to use the correct region:


hcl
provider "aws" {
  region = "eu-north-1"
}
I then retried the import:


bash
terraform import aws_instance.import i-0e46fbdc4afdc169b
Result

text
Import successful!
The existing EC2 instance was successfully imported into Terraform state.

Key Learning
AWS Availability Zones belong to specific AWS regions.
Terraform must use the correct region to locate existing AWS resources.
EC2 Instance IDs and AMI IDs serve different purposes.
Terraform Import allows existing manually created infrastructure to be managed through Infrastructure as Code.
Practical Experience
Learned how to troubleshoot Terraform import failures by checking resource IDs, AWS regions and provider configuration.
