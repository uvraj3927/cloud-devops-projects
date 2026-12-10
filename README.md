# Cloud & DevOps Projects

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=flat-square&logo=amazon-aws)
![Terraform](https://img.shields.io/badge/Terraform-IaC-purple?style=flat-square&logo=terraform)
![Linux](https://img.shields.io/badge/Linux-SysAdmin-blue?style=flat-square&logo=linux)
![Serverless](https://img.shields.io/badge/Architecture-Serverless-green?style=flat-square)

A curated, step-by-step progression of my hands-on **AWS, Linux, Infrastructure as Code (IaC), and DevOps** projects—organized from foundational building blocks to complete, multi-tier and serverless applications.

---

## Learning & Architecture Progression

| Step | Project | Focus Area | Key Stack |
| :--- | :--- | :--- | :--- |
| **01** | [terraform-aws-beginner](https://github.com/YOUR-USERNAME/terraform-aws-beginner) | IaC & Core Compute/Storage | Terraform, AWS EC2, S3 |
| **02** | [Cloud-Native-Modular-AWS-VPC](https://github.com/YOUR-USERNAME/Cloud-Native-Modular-AWS-VPC) | Cloud Network Isolation | AWS VPC, Subnets, Routing |
| **03** | [automated-backup-system](https://github.com/YOUR-USERNAME/automated-backup-system) | Linux Automation & S3 | Linux, Systemd, Restic, AWS S3 |
| **04** | [aws-serverless-auth-app](https://github.com/YOUR-USERNAME/aws-serverless-auth-app) | Serverless Auth Flows | AWS Lambda, API Gateway, JS |
| **05** | [Restaurent-Booking-system](https://github.com/YOUR-USERNAME/Restaurent-Booking-system) | **Flagship:** Full-Stack VPC + RDS | Terraform, VPC, EC2, RDS MySQL, Flask |
| **06** | [craftnest-aws-serverless](https://github.com/YOUR-USERNAME/craftnest-aws-serverless) | **Flagship:** Serverless E-Commerce | S3 Hosting, API Gateway, Lambda, DynamoDB, CloudWatch |

---

## Stage 1: Foundations (IaC, Networking & S3 Storage)

### 1. [terraform-aws-beginner](https://github.com/YOUR-USERNAME/terraform-aws-beginner)
* **Overview:** Entry-level Infrastructure as Code project provisioning AWS EC2 instances and S3 buckets using reusable Terraform modules.
* **Tech Stack:** Terraform, AWS EC2, AWS S3, AWS CLI
* **Key Takeaway:** Moving away from manual console setups to repeatable, version-controlled infrastructure.

### 2. [Cloud-Native-Modular-AWS-VPC](https://github.com/YOUR-USERNAME/Cloud-Native-Modular-AWS-VPC)
* **Overview:** Modular design of a custom Virtual Private Cloud (VPC) for isolated cloud environments.
* **Tech Stack:** AWS VPC, Subnets, Route Tables, Security Groups
* **Key Takeaway:** Structuring network boundaries and traffic flow before deploying compute or database layers.

### 3. [automated-backup-system](https://github.com/YOUR-USERNAME/automated-backup-system)
* **Overview:** Automated Linux backup pipeline using Restic and `systemd` timers to push encrypted snapshots to Amazon S3.
* **Tech Stack:** Linux, Shell Scripting, Systemd, Restic, AWS S3
* **Key Takeaway:** Combining OS-level scheduling with durable cloud object storage.

---

## Stage 2: Serverless Building Blocks

### 4. [aws-serverless-auth-app](https://github.com/YOUR-USERNAME/aws-serverless-auth-app)
* **Overview:** Lightweight serverless authentication workflow handling user sign-up and login logic without managing backend servers.
* **Tech Stack:** JavaScript, AWS Serverless Services
* **Key Takeaway:** Understanding stateless execution and API-driven authentication prior to building full serverless applications.

---

## Stage 3: Flagship End-to-End Projects

### 5. [Restaurent-Booking-system](https://github.com/YOUR-USERNAME/Restaurent-Booking-system)
* **Overview:** Full-stack Flask web application deployed on AWS using Terraform, a custom VPC, EC2, and an RDS MySQL database—complete with real-world troubleshooting notes and fixes.
* **Tech Stack:** Python, Flask, Terraform, AWS VPC, EC2, RDS MySQL, Linux
* **Key Takeaway:** Connecting multi-tier compute, networking, and relational database layers while documenting real production debugging steps.

### 6. [craftnest-aws-serverless](https://github.com/YOUR-USERNAME/craftnest-aws-serverless)
* **Overview:** End-to-end serverless e-commerce application featuring S3 static web hosting, API Gateway, AWS Lambda, DynamoDB, IAM least-privilege policies, and CloudWatch monitoring.
* **Tech Stack:** HTML, AWS S3, API Gateway, AWS Lambda, DynamoDB, IAM, CloudWatch
* **Key Takeaway:** Designing a scalable, zero-server-management architecture with integrated observability and fine-grained IAM permissions.