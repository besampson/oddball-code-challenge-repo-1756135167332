# oddball-code-challenge-repo-1756135167332

# Coding Challenge

## Problem Description

Hello and welcome to your coding challenge for the position of DevOps Engineer at Oddball! In this challenge, you will demonstrate your skills in automation, CI/CD best practices, and infrastructure management. The goal is to create a CI/CD pipeline that builds and deploys a simple application to an AWS environment using Docker, Terraform, and GitHub Actions. You will also work with Ansible to configure your application.

## Requirements

1. Create a simple Node.js application that responds with a "Hello, World!" message.
2. Write a Dockerfile to containerize the application.
3. Use Terraform to provision an AWS ECS service to run your Dockerized application.
4. Create an Ansible playbook to configure the application once it is deployed to the ECS service.
5. Set up a GitHub Actions workflow to automate the build and deployment process.
6. Ensure that the CI/CD pipeline includes the necessary steps for Linting, Testing, Building the Docker image, and deploying to AWS.

## Technical Specifications

1. **Application**: A simple Node.js application.
2. **Docker**: The application must be containerized using Docker.
3. **Terraform**: Infrastructure as Code (IaC) using Terraform to set up AWS resources.
4. **Ansible**: Use Ansible for application configuration post-deployment.
5. **GitHub Actions**: Define a CI/CD workflow file (`.github/workflows/ci-cd.yml`).
6. **AWS Services**: Use Amazon ECS for deployment, S3 for storing artifacts, and RDS for any necessary database configuration.

## Evaluation Criteria

- **Functionality**: The application must run successfully in the deployed environment, responding with "Hello, World!".
- **Code Quality**: The code should follow best practices for readability, maintainability, and performance.
- **Infrastructure**: Terraform scripts should correctly provision the necessary AWS resources.
- **Automation**: The GitHub Actions workflow should execute successfully without manual intervention.
- **Documentation**: Provide clear documentation on how to set up the environment and run the application.

## Submission Instructions

1. Fork the provided GitHub repository with the starter code files below.
2. Implement the required features and fix any issues in the starter files.
3. Test your application and CI/CD pipeline thoroughly.
4. Push your changes to your forked repository.
5. Submit a pull request to the original repository for review. 

### Starter Code Files

#### `app.js`

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

#### `Dockerfile`

```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the application port
EXPOSE 3000

# Command to run the application
CMD ["node", "app.js"]
```

#### `main.tf`

```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_ecs_task_definition" "app_task" {
  family                   = "my-app"
  container_definitions    = jsonencode([{
    name      = "my-app-container"
    image     = "my_docker_image" # Update with your Docker image
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
    }]
  }])
}

resource "aws_ecs_service" "app_service" {
  name            = "my-app-service"
  cluster         = aws_ecs_cluster.app_cluster.id
  task_definition = aws_ecs_task_definition.app_task.id
  desired_count   = 1
  launch_type     = "EC2"
}
```

#### `ansible-playbook.yml`

```yaml
---
- name: Configure Application
  hosts: all
  tasks:
    - name: Ensure Node.js is installed
      apt:
        name: nodejs
        state: present

    - name: Start the application
      command: node /usr/src/app/app.js
      async: 5
      poll: 0
```

#### `.github/workflows/ci-cd.yml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '14'

    - name: Install dependencies
      run: npm install

    - name: Run tests
      run: npm test

    - name: Build Docker image
      run: docker build -t my_docker_image .

    - name: Deploy to AWS
      run: |
        # Add deployment commands here
```

Good luck, and we look forward to seeing your solution!