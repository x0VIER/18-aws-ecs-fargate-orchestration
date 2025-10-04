# Lab 18: Container Orchestration with Amazon ECS (Fargate)

## Overview

This lab focuses on deploying and managing containerized applications using Amazon Elastic Container Service (ECS) with the Fargate launch type. Participants will learn to define task definitions, create ECS services, and deploy applications without managing the underlying EC2 instances, showcasing modern container orchestration skills in a serverless compute environment.

## Technologies Used

*   Amazon ECS (Elastic Container Service)
*   AWS Fargate
*   AWS ECR (Elastic Container Registry)
*   Docker
*   AWS IAM (Identity and Access Management)
*   A simple containerized web application
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand the core components of Amazon ECS (clusters, task definitions, services).
*   Create and configure an ECS cluster with the Fargate launch type.
*   Define an ECS Task Definition for a containerized application.
*   Build and push a Docker image to Amazon ECR.
*   Create and deploy an ECS Service to run and maintain desired tasks.
*   Access and test the deployed containerized application.

## Lab Structure

```
.gitignore
README.md
app/
├── app.py          # Example Flask application
├── requirements.txt
└── Dockerfile
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with appropriate permissions to create ECS clusters, ECR repositories, IAM roles, and VPC components.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Docker:** Ensure Docker is installed on your local machine to build and test images locally.
4.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/18-aws-ecs-fargate-orchestration.git
    cd 18-aws-ecs-fargate-orchestration
    ```
5.  **Prepare Web Application:** Place your simple web application files (e.g., `app.py`, `requirements.txt`, `Dockerfile`) into the `app/` directory. This should be a basic web app that can be containerized.

## Lab Tasks

### Task 1: Create an ECR Repository and Push Docker Image

*   Create a new Amazon ECR repository (e.g., `my-ecs-app`).
*   Build your Docker image locally from the `app/` directory.
*   Tag your Docker image with the ECR repository URI.
*   Authenticate Docker to your ECR registry.
*   Push your Docker image to the ECR repository.

### Task 2: Create an ECS Cluster

*   Create a new ECS cluster using the Fargate launch type (e.g., `my-fargate-cluster`).

### Task 3: Define an ECS Task Definition

*   Create an IAM Task Role with permissions for your application (e.g., logging to CloudWatch).
*   Create a new ECS Task Definition:
    *   Specify the Fargate launch type compatibility.
    *   Define a container with your ECR image URI.
    *   Set port mappings (e.g., 80 for HTTP).
    *   Configure CPU and memory allocations.
    *   Assign the IAM Task Role.

### Task 4: Create an ECS Service

*   Create a new ECS Service within your cluster:
    *   Select your Task Definition.
    *   Set the desired number of tasks (e.g., 2).
    *   Configure network settings, including VPC, subnets, and a security group that allows inbound HTTP traffic.
    *   (Optional) Integrate with an Application Load Balancer (ALB) for external access and load distribution.

### Task 5: Test the Deployed Application

*   If using an ALB, access the application via the ALB's DNS name.
*   If not using an ALB, retrieve the public IP of one of the Fargate tasks and access the application directly.
*   Verify that the application is running and accessible.

## Expected Outcome

By the end of this lab, you will have a containerized web application deployed and managed by Amazon ECS Fargate. Your `README.md` should include details of your ECR repository, ECS cluster, task definition, and service configurations. Screenshots or CLI output demonstrating successful image push, service deployment, and application access are highly recommended.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

