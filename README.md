# Python Flask Task Manager – CI/CD Pipeline Using Jenkins & Docker

## Project Overview

This project demonstrates the implementation of an automated CI/CD pipeline for a Python Flask Task Manager application using Jenkins, Docker, Docker Hub and AWS EC2.

The pipeline automates source code checkout, file transfer, application testing, Docker image creation, image publishing and deployment on an Ubuntu EC2 instance.

## Application Features

- Create new tasks.
- View existing tasks.
- Update tasks.
- Delete tasks.
- REST API integration.
- Database persistence.
- Web-based user interface.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Framework | Flask |
| Database | SQLAlchemy |
| Testing | Pytest |
| Production Server | Gunicorn |
| CI/CD | Jenkins |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Cloud Platform | AWS EC2 |
| Operating System | Ubuntu Linux |
| Version Control | Git & GitHub |

## CI/CD Pipeline Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Controller (Windows)
    |
    v
Git Checkout
    |
    v
Transfer Application Files
    |
    v
Ubuntu EC2 (Remote Docker Server)
    |
    v
Run Automated Tests (Pytest)
    |
    v
Build Docker Image
    |
    v
Push Image to Docker Hub
    |
    v
Pull Image on EC2
    |
    v
Deploy Docker Container
    |
    v
Running Flask Application
```

## Jenkins Pipeline Stages

1. **Git Checkout:** Retrieves the latest application source code from GitHub.
2. **Transfer Files:** Transfers application files to the Ubuntu EC2 instance using the Publish Over SSH plugin.
3. **Run Tests:** Executes automated test cases using Pytest inside a Docker container.
4. **Docker Build:** Builds a Docker image containing the Flask application and its dependencies.
5. **Docker Push:** Authenticates with Docker Hub and pushes the versioned image.
6. **Deploy:** Pulls the image from Docker Hub, replaces the existing container and starts the new application container.

## Docker Configuration

The application is containerized using a Dockerfile.

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:create_app()"]
```

## Application Deployment

The Flask application runs inside a Docker container on Ubuntu EC2.

**Container port:** 5000

**Application URL:**

```text
http://<EC2-PUBLIC-IP>:5000
```

Ensure that inbound TCP port 5000 is allowed in the EC2 security group.

## Key DevOps Practices Implemented

- Automated CI/CD pipeline.
- Automated application testing.
- Docker-based application packaging.
- Docker Hub image publishing.
- Versioned Docker image tags using Jenkins build numbers.
- Jenkins credential management.
- Remote deployment on AWS EC2.
- SSH-based server communication.

## Repository

GitHub: https://github.com/Vaishnavi-Bhoite/python-flask-application-CICD

## Learning Outcomes

Through this project, I gained practical experience in automating the deployment of a Python application, integrating Jenkins with Docker, executing automated tests, managing Docker images and deploying containerized applications on AWS EC2.
