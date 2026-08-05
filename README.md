# Learning Management System (LMS) - AWS Cloud Deployment with Docker

A production-grade Learning Management System built with Python Flask, containerized using Docker, and deployed on AWS EC2 within a Custom VPC. This project implements modern DevOps practices including infrastructure as code, CI/CD pipelines, and serverless architecture.


## Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [AWS Infrastructure](#aws-infrastructure)
- [Docker Implementation](#docker-implementation)
- [CI/CD Pipeline](#cicd-pipeline)
- [Installation Guide](#installation-guide)
- [Deployment Instructions](#deployment-instructions)
- [Application Features](#application-features)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)


## Project Overview

This project demonstrates a complete cloud-native application deployment workflow. The Learning Management System provides user authentication, course management, and dashboard functionalities, while showcasing modern DevOps principles through containerization, cloud infrastructure setup, and automated deployment pipelines.

Key Objectives:
- Deploy a Flask web application on AWS EC2
- Implement containerization using Docker
- Design and configure a custom AWS VPC
- Establish CI/CD pipeline with GitHub Actions
- Integrate AWS S3 for storage
- Implement serverless processing with AWS Lambda
- Monitor application performance with CloudWatch


## System Architecture

                     ┌─────────────────┐
                     │   Internet      │
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │ Internet Gateway│
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │  Custom VPC     │
                     │  (10.0.0.0/16)  │
                     └────────┬────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
     ┌────────▼────────┐     │     ┌─────────▼────────┐
     │  Public Subnet 1│     │     │  Public Subnet 2 │
     │ (10.0.1.0/24)   │     │     │ (10.0.2.0/24)    │
     └────────┬────────┘     │     └─────────┬────────┘
              │              │               │
              └──────────────┼───────────────┘
                             │
                    ┌────────▼────────┐
                    │   EC2 Instance  │
                    │  (Ubuntu 22.04) │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Docker Engine  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │Docker Compose   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Flask LMS App  │
                    │   (Port 5000)   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  SQLite DB      │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼────────┐     │     ┌────────▼────────┐
     │  Amazon S3      │     │     │  AWS Lambda     │
     │  (Storage)      │     │     │  (Serverless)   │
     └─────────────────┘     │     └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  CloudWatch     │
                    │  (Monitoring)   │
                    └─────────────────┘


## Technology Stack

Application Layer:
- Backend: Python 3.9+
- Web Framework: Flask 2.3.2
- Frontend: HTML5, CSS3
- Database: SQLite 3.0
- Template Engine: Jinja2 3.1.2

Containerization:
- Container Runtime: Docker 24.0+
- Orchestration: Docker Compose 2.20+

Cloud Infrastructure (AWS):
- VPC: Network isolation and security
- EC2: Application hosting
- S3: Object storage
- Lambda: Serverless processing
- CloudWatch: Monitoring and logging
- IAM: Access management
- Security Groups: Firewall rules

CI/CD:
- GitHub: Version control
- GitHub Actions: Automated pipeline
- Docker Hub: Container registry (optional)


## AWS Infrastructure

VPC Configuration:
- CIDR Block: 10.0.0.0/16
- Tenancy: Default
- DNS Hostnames: Enabled
- DNS Resolution: Enabled

Subnets:
| Subnet | CIDR | Availability Zone | Type |
|--------|------|-------------------|------|
| Public Subnet 1 | 10.0.1.0/24 | ap-south-1a | Public |
| Public Subnet 2 | 10.0.2.0/24 | ap-south-1b | Public |

Network Components:
- Internet Gateway: Provides internet connectivity to VPC
- Route Tables: Configured with default route to Internet Gateway
- Security Groups: Inbound Rules (HTTP 80, HTTPS 443, SSH 22, Custom 5000)

EC2 Instance Details:
- AMI: Ubuntu 22.04 LTS
- Instance Type: t2.micro (Free tier eligible)
- Storage: 20 GB EBS
- Public IP: Enabled
- Key Pair: Required for SSH access

S3 Bucket Configuration:
- Versioning enabled
- Server-side encryption (SSE-S3)
- Public access blocked
- Lifecycle policies configured

Lambda Function:
- Runtime: Python 3.9
- Memory: 128 MB
- Timeout: 30 seconds
- Trigger: S3 PUT events
- CloudWatch logs enabled


## Docker Implementation

Dockerfile Structure:
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]

Docker Compose Configuration:
version: '3.8'

services:
  web:
    build: .
    container_name: lms-app
    ports:
      - "80:5000"
    volumes:
      - ./database.db:/app/database.db
    environment:
      - FLASK_ENV=production
      - FLASK_APP=app.py
    restart: unless-stopped

Build and Run Commands:

Build Docker image:
docker build -t lms:latest .

Run container:
docker run -d -p 80:5000 --name lms-app lms:latest

Deploy with Compose:
docker-compose up -d

View logs:
docker-compose logs -f

Stop services:
docker-compose down


## CI/CD Pipeline

GitHub Actions Workflow:

The project includes a CI/CD pipeline configured in .github/workflows/deploy.yml with the following stages:

name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
      - name: Setup Python
      - name: Install dependencies
      - name: Run tests

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker image
      - name: Push to registry

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: SSH to EC2
      - name: Pull and run container

Pipeline Stages:
1. Code Checkout: Retrieves latest code from repository
2. Testing: Runs unit tests and linting
3. Build: Creates Docker image
4. Push: Uploads image to container registry
5. Deploy: Connects to EC2 and updates application


## Installation Guide

Prerequisites:
- Git installed on local machine
- Python 3.9 or higher
- Docker and Docker Compose (for containerized deployment)
- AWS CLI (for cloud deployment)
- AWS account with appropriate permissions

Local Development Setup:

1. Clone the repository:
git clone https://github.com/PavanGujari/PROJECT-2-LMS-VPC.git
cd PROJECT-2-LMS-VPC

2. Create virtual environment:
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

3. Install dependencies:
pip install -r requirements.txt

4. Run the application:
python app.py

5. Access the application:
Open browser and navigate to: http://localhost:5000


## Deployment Instructions

Method 1: Local Deployment
- Install dependencies: pip install -r requirements.txt
- Run Flask application: python app.py
- Access at localhost:5000

Method 2: Docker Deployment
- Build Docker image: docker build -t lms:latest .
- Run container: docker run -d -p 80:5000 --name lms-app lms:latest
- Access at localhost:80

Method 3: Docker Compose
- Deploy with Docker Compose: docker-compose up -d
- Verify status: docker-compose ps
- View logs: docker-compose logs -f

Method 4: AWS EC2 Deployment

1. Launch EC2 instance with Ubuntu 22.04
2. Configure Security Group with required ports
3. SSH into instance:
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>

4. Install Docker:
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl start docker
sudo usermod -aG docker ubuntu

5. Clone and deploy:
git clone https://github.com/PavanGujari/PROJECT-2-LMS-VPC.git
cd PROJECT-2-LMS-VPC
docker-compose up -d

6. Access application:
http://<EC2-PUBLIC-IP>


## Application Features

Authentication System:
- User registration and login
- Session management
- Password hashing for security

Course Management:
- Create new courses
- View all courses
- Update course details
- Delete existing courses

Dashboard:
- Summary statistics
- Recent activity feed
- Quick action buttons

Database:
- SQLite for simplicity
- Tables for users and courses
- CRUD operations implemented

File Storage:
- S3 integration for file uploads
- Automatic event triggering
- Lambda processing for uploads

Monitoring:
- CloudWatch logging integration
- Application performance metrics
- Error tracking and alerting


## Screenshots

Application Interface:

Home Page
![Home Page]("C:\Users\asus\Downloads\project-2 ss\project2 -lms running.png")

Login Page
![Login Page](lms/screenshots/project2 -lms running.png)

User Dashboard
![Dashboard](screenshots/dashboard.png)

Course Management
![Courses](screenshots/courses.png)

Add Course Form
![Add Course](screenshots/add-course.png)

Docker Implementation:

Docker Image Build
![Docker Image](screenshots/docker-image.png)

Running Containers
![Docker Containers](screenshots/docker-container.png)

AWS Infrastructure:

Custom VPC Configuration
![VPC](screenshots/vpc.png)

Public Subnets
![Subnets](screenshots/subnets.png)

Internet Gateway
![IGW](screenshots/internet-gateway.png)

Route Table
![Route Table](screenshots/route-table.png)

Security Groups
![Security Group](screenshots/security-group.png)

EC2 Instance
![EC2](screenshots/ec2-instance.png)

Application on EC2
![LMS on EC2](screenshots/ec2-lms.png)

AWS Services:

S3 Bucket
![S3 Bucket](screenshots/s3-bucket.png)

Lambda Function
![Lambda](screenshots/lambda.png)

CloudWatch Logs
![CloudWatch](screenshots/cloudwatch.png)


## Future Enhancements

Infrastructure:
- Implement Kubernetes for container orchestration
- Add Auto Scaling Groups for high availability
- Deploy Application Load Balancer
- Use RDS for production database

Automation:
- Implement Terraform for infrastructure as code
- Add Ansible for configuration management
- Integrate Jenkins for CI/CD
- Implement GitOps with ArgoCD

Monitoring:
- Set up Prometheus for metrics collection
- Deploy Grafana for visualization
- Implement ELK stack for log aggregation
- Add automated alerting with PagerDuty

Application:
- User roles and permissions
- Course enrollment system
- Video upload and streaming
- Assessment and quiz modules
- Discussion forums
- Analytics dashboard


## Contributing

We welcome contributions to this project. Please follow these steps:

1. Fork the repository
2. Create a feature branch (git checkout -b feature/your-feature)
3. Commit your changes (git commit -m 'Add your feature')
4. Push to branch (git push origin feature/your-feature)
5. Open a Pull Request

Contribution Guidelines:
- Follow PEP 8 style guide for Python code
- Write clear commit messages
- Update documentation as needed
- Test your changes thoroughly
- Ensure CI/CD pipeline passes


## Author

Pavan Gujari
DevOps & Cloud Engineer

GitHub: https://github.com/PavanGujari
LinkedIn: https://linkedin.com/in/pavan-gujari


## License

This project is licensed under the MIT License - see the LICENSE file for details.


## Support

If you encounter any issues or have questions, please open an issue on GitHub. For professional support or consulting, contact the author directly.


Version: 1.0.0
Last Updated: August 2024
Status: Production Ready