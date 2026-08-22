Terraform AWS Static Website Portfolio



This project deploys a static portfolio website on AWS using Terraform.



Architecture



User → CloudFront → Amazon S3



AWS Services Used

Amazon S3 – Stores the website files

Amazon CloudFront – Delivers the website globally

AWS IAM – Provides secure access

Terraform – Infrastructure as Code



Project Files



main.tf – AWS provider, S3 bucket, website configuration, and website files

cloudfront.tf – CloudFront distribution

s3-policy.tf – S3 bucket access policy

s3-security.tf – S3 security configuration

variables.tf – Project variables

outputs.tf – Terraform outputs

index.html – Main website page

error.html – Error page



Terraform Commands



terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

Current Status

Terraform initialized successfully

Configuration validated successfully

Formatting check completed successfully

AWS deployment pending credentials configuration



How It Works



Terraform creates and configures the AWS infrastructure. The website files are uploaded to an S3 bucket, and CloudFront is configured to deliver the website.

