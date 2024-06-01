# Deploying Containerized Flask Applications Using Elastic Beanstalk

Created By | Code Repository | Environment | Technologies | AWS Services
-- | -- | -- | -- | --
Fırat Melih Yılmaz | https://github.com/fmyilmaz/Cloud-Projects/tree/main/AWS/beanstalk_flask_app | Production | DevOps; Containers & microservices; Infrastructure | Benstalk, ECR,ECS, DynamoDB, SNS


## Summary
This project aims to create a Flask application that registers users and sends notifications using AWS services. The application will be containerized using Docker, and the infrastructure will be managed with Terraform. The project will utilize AWS Elastic Beanstalk, ECS, DynamoDB, and SNS for deployment and integration. GitHub Actions will be used for CI/CD to automate the build, push, and deployment processes.

## Architecture
![Untitled-2024-05-25-0010-2](https://github.com/fmyilmaz/Cloud-Projects/assets/41309751/8e3d4ea4-925f-4bc8-a037-cad8b14d743f)

1. Develop a Flask Application:
   * Create a simple Flask application with endpoints for user registration.
   * Integrate AWS DynamoDB for storing user data and AWS SNS for sending notifications.
2. Containerize the Application:
   * Write a Dockerfile to build a Docker image for the Flask application.
   * Test the Docker image locally to ensure functionality.
3. Push Docker Image to Amazon ECR:
   * Create an Amazon ECR repository.
   * Authenticate Docker with ECR and push the Docker image to the repository.
4. Set Up AWS Infrastructure with Terraform:
   * Use Terraform to create and configure an ECS cluster, task definitions, and services.
   * Set up an Elastic Beanstalk application and environment.
5. Integrate with GitHub Actions:
   * Create a GitHub Actions workflow to automate Docker build, push, and Terraform apply.
   * Add necessary secrets and credentials to the GitHub repository.
6. Deploy and Monitor the Application:
   * Deploy the Flask application using AWS Elastic Beanstalk.
   * Set up AWS CloudWatch for monitoring and alerting.
