# ⚙️ Laravel DevOps Pipeline

An end-to-end DevOps pipeline built around a Laravel application — covering the full journey from source code to a monitored, orchestrated deployment in the cloud. This project was built to get hands-on with the complete DevOps toolchain, integrating **9 tools** across the pipeline.

## 📌 What This Project Demonstrates

A real-world CI/CD and infrastructure workflow: containerizing an app, provisioning cloud infrastructure as code, automating deployment, orchestrating containers, and monitoring everything — the way it's done in production environments.

## 🧰 Tech Stack

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS%20EC2-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## 🔄 Pipeline Overview

| Step | Tool | What It Does |
|---|---|---|
| 1 | **Laravel** | Base application setup |
| 2 | **Git & GitHub** | Version control & source push |
| 3 | **Docker** | Containerizing the application |
| 4 | **AWS EC2** | Cloud deployment target |
| 5 | **Jenkins** | CI/CD pipeline — automated build & deploy |
| 6 | **Kubernetes** | Container orchestration |
| 7 | **Terraform** | Infrastructure as Code — provisioning AWS resources |
| 8 | **Ansible** | Configuration management & automation |
| 9 | **Grafana** | Monitoring & visualization dashboards |

## 📖 Step-by-Step Breakdown

### Step 1: Laravel Project Setup
Base Laravel application created and configured as the project to be deployed through the pipeline.

### Step 2: Git Setup & GitHub Push
Project initialized with Git, pushed to GitHub as the source of truth for the pipeline.

### Step 3: Docker Containerization
Application containerized with Docker for consistent, portable deployment across environments.

### Step 4: AWS EC2 Deployment
Cloud infrastructure on AWS EC2 set up as the deployment target for the containerized app.

### Step 5: Jenkins CI/CD Pipeline
Jenkins configured to automate the build, test, and deployment process on every push.

### Step 6: Kubernetes (K8s) Orchestration
Kubernetes used to manage, scale, and orchestrate the application containers.

### Step 7: Terraform — Infrastructure as Code
AWS infrastructure provisioned and managed through Terraform scripts instead of manual setup.

### Step 8: Ansible Configuration Management
Server configuration and application setup automated using Ansible playbooks.

### Step 9: Grafana Monitoring & Visualization
Grafana dashboards set up to monitor system/application metrics in real time.



## 👤 Author

**Muhammad Saqib**
[LinkedIn](https://www.linkedin.com/in/muhammad-saqib-b1a634282) · ms0326012@gmail.com
