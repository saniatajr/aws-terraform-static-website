\# AWS Terraform Static Website



A professional static website deployed on \*\*Amazon S3 using Terraform (Infrastructure as Code)\*\*.



\## 🌐 Live Website



\[Open Live Website](http://sania-terraform-portfolio-2026.s3-website.ap-south-1.amazonaws.com)



\## 💻 GitHub Repository



\[View Source Code](https://github.com/saniatajr/aws-terraform-static-website)



\## Architecture



```text

User

&#x20; ↓

Amazon S3 Static Website Hosting

&#x20; ↓

Website Files (HTML)

```



\## AWS Services Used



\* \*\*Amazon S3\*\* – Hosts the static website and stores website files

\* \*\*AWS IAM\*\* – Provides controlled access to AWS resources

\* \*\*Terraform\*\* – Provisions and manages AWS infrastructure as Code



\## Project Files



| File                  | Description                                                   |

| --------------------- | ------------------------------------------------------------- |

| `main.tf`             | AWS provider and S3 website infrastructure                    |

| `s3-policy.tf`        | S3 bucket access policy                                       |

| `s3-security.tf`      | S3 security configuration                                     |

| `variables.tf`        | Terraform variables                                           |

| `outputs.tf`          | Terraform outputs                                             |

| `index.html`          | Main website page                                             |

| `error.html`          | Custom error page                                             |

| `.gitignore`          | Prevents Terraform state and local files from being committed |

| `.terraform.lock.hcl` | Locks Terraform provider versions                             |



\## Terraform Commands



Initialize the project:



```bash

terraform init

```



Format Terraform files:



```bash

terraform fmt

```



Validate the configuration:



```bash

terraform validate

```



Preview infrastructure changes:



```bash

terraform plan

```



Apply the infrastructure:



```bash

terraform apply

```



\## How It Works



Terraform defines the AWS infrastructure required for the static website.



The S3 bucket is configured for static website hosting, and the HTML files are uploaded to the bucket through Terraform.



When a user accesses the website endpoint, Amazon S3 serves the requested HTML content.



\## Project Status



\* ✅ Terraform initialized successfully

\* ✅ Terraform configuration validated

\* ✅ Terraform files formatted

\* ✅ AWS S3 infrastructure deployed

\* ✅ Website files uploaded

\* ✅ Static website verified successfully

\* ✅ Project source code pushed to GitHub



\## Security



Terraform state files and local Terraform directories are excluded from Git using `.gitignore`.



Sensitive credentials and Terraform state should never be committed to the GitHub repository.



\## Technologies



\* AWS

\* Amazon S3

\* Terraform

\* HTML

\* Git

\* GitHub



