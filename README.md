# Multi-Tier AWS Infrastructure with Terraform

This project provisions a complete multi-tier cloud architecture on **AWS** using **Terraform**. The setup includes VPC networking, EC2 application server, RDS MariaDB, Amazon MQ (RabbitMQ), and ElastiCache Redis.

---

## 📌 Architecture Overview

The deployed environment includes:

* **VPC** with two public subnets
* **Internet Gateway + Routing**
* **Security Group** allowing full inbound/outbound (for demo purposes)
* **EC2 Instance (Ubuntu)** running Nginx
* **RDS MariaDB** instance
* **Amazon MQ (RabbitMQ)** broker
* **ElastiCache Redis** cluster

All resources are deployed in **eu-north-1**.

---

## 🚀 Features

* Fully automated provisioning using **Terraform**.
* Custom VPC and networking layers.
* High-availability subnets.
* Automatically installs **Nginx** on EC2 during boot.
* Managed database, caching, and message broker services.
* Modular and production-ready structure.

---

## 📁 File Structure

```
project/
├── main.tf   # Main Terraform configuration
├── variables.tf (optional)
├── outputs.tf (optional)
└── README.md
```

---

## 🧩 Required Tools

* Terraform >= 1.0
* AWS account with IAM permissions
* Configured AWS CLI or AWS access keys

---

## ⚙️ How to Deploy

### 1. Initialize Terraform

```bash
terraform init
```

### 2. Validate configuration

```bash
terraform validate
```

### 3. Preview execution plan

```bash
terraform plan
```

### 4. Apply and deploy infrastructure

```bash
terraform apply
```

Confirm with **yes**.

---

## 📤 Outputs

After deployment, Terraform will display:

* Public IP of EC2 server
* MariaDB endpoint
* Redis endpoint

Example:

```
app_server_ip = 13.53.xx.xx
mariadb_endpoint = app-mariadb.xxxxxx.eu-north-1.rds.amazonaws.com
redis_endpoint = app-redis.xxxxxx.clustercfg.euw1.cache.amazonaws.com
```

---

## 🛑 Cleanup

To destroy all provisioned resources:

```bash
terraform destroy
```

---

## 🔐 Security Notes

* The security group currently allows **0.0.0.0/0** ingress/egress.
  ⚠️ Change this in production.
* DB credentials are hardcoded for demonstration — consider using **AWS Secrets Manager**.
* RDS and MQ are set to **publicly accessible** for testing.

---

## 🙌 Credits

Created as part of a DevOps learning journey using Terraform & AWS.
