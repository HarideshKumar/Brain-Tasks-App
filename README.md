<p><strong>GUVI DevOps Final Project 1 – Brain-Tasks-App (MindTrack)</strong></p><p><strong>1. Project Overview</strong></p>Brain-Tasks-App (MindTrack) is a React-based task management application deployed using AWS cloud infrastructure and DevOps practices.

This project demonstrates application containerization, CI/CD workflow implementation, Docker image management using Amazon Elastic Container Registry (ECR), and Kubernetes deployment using Amazon Elastic Kubernetes Service (EKS).

The objective is to automate the application build and deployment process while applying cloud-native deployment practices.

<p><strong>2. Project Objectives</strong></p>- Deploy a React application in a cloud environment.
- Containerize the application using Docker.
- Store and manage Docker images in Amazon ECR.
- Deploy the application using Kubernetes on Amazon EKS.
- Implement a CI/CD workflow using AWS CodePipeline and AWS CodeBuild.
- Configure Kubernetes Deployment and Service resources.
- Expose the application through a Kubernetes LoadBalancer.
- Gain practical experience with AWS, Docker, Kubernetes, and CI/CD automation.

<p><strong>3. Technologies Used</strong></p>Technology| Purpose
Amazon Web Services (AWS)| Cloud infrastructure and deployment platform
GitHub| Source code repository
AWS CodePipeline| CI/CD pipeline orchestration
AWS CodeBuild| Build automation and Docker image creation
Amazon ECR| Container image storage
Amazon EKS| Managed Kubernetes cluster
Docker| Application containerization
Kubernetes| Container orchestration
AWS IAM| Identity and access management
YAML| Build and Kubernetes configuration

<p><strong>4. Project Architecture</strong></p>GitHub Repository
       |
       v
AWS CodePipeline
       |
       v
AWS CodeBuild
       |
       v
Docker Image Build
       |
       v
Amazon ECR
       |
       v
Amazon EKS Cluster
       |
       v
Kubernetes Deployment
       |
       v
Kubernetes LoadBalancer Service
       |
       v
User Browser

<p><strong>5. AWS Infrastructure Details</strong></p>Configuration| Details
AWS Region| ap-south-2 (Hyderabad)
EKS Cluster| brain-tasks-cluster
ECR Repository| brain-tasks-app
Application Port| 3000
Kubernetes Deployment Manifest| deployment.yaml
Kubernetes Service Manifest| service.yaml
CodeBuild Configuration| buildspec.yml

<p><strong>6. GitHub Repository</strong></p><strong>Repository URL:</strong>

"Brain-Tasks-App – GitHub Repository" (https://github.com/HarideshKumar/Brain-Tasks-App)

<strong>Repository Structure</strong>

Brain-Tasks-App/
│
├── dist/
│   └── Production-ready React application files
│
├── Dockerfile
├── buildspec.yml
├── deployment.yaml
├── service.yaml
└── README.md

<strong>Project File Description</strong>

File / Folder| Description
dist/| Contains compiled production application files
Dockerfile| Defines the Docker image build configuration
buildspec.yml| Contains AWS CodeBuild build instructions
deployment.yaml| Defines Kubernetes Deployment resources
service.yaml| Defines Kubernetes Service configuration
README.md| Project documentation

<p><strong>7. CI/CD Pipeline Workflow</strong></p>The CI/CD pipeline is designed to follow this workflow:

1. Source code is maintained in the GitHub repository.
2. AWS CodePipeline retrieves the source code.
3. AWS CodeBuild executes the build instructions.
4. Docker builds the application image.
5. The Docker image is pushed to Amazon ECR.
6. The deployment stage connects to the Amazon EKS cluster.
7. Kubernetes manifests are applied to deploy the application.
8. The application is exposed through a LoadBalancer service.

<p><strong>8. Docker and Amazon ECR</strong></p>Docker is used to package the application into a container image.

Amazon ECR provides a private repository for storing and managing the Docker image.

<strong>ECR Configuration</strong>

- Repository Name: "brain-tasks-app"
- AWS Region: "ap-south-2"
- Image Tag: "v1"

The container image is built using the Dockerfile and pushed to Amazon ECR as part of the build workflow.

<p><strong>9. Kubernetes Deployment</strong></p>Amazon EKS is used to manage the Kubernetes application deployment.

<strong>Deployment Manifest</strong>

The "deployment.yaml" file defines the Kubernetes Deployment resource, including the container image and application configuration.

<strong>Service Manifest</strong>

The "service.yaml" file defines the Kubernetes Service resource used to expose the application.

<strong>Application Port</strong>

The application is configured to run on port "3000".

<p><strong>10. Application Access</strong></p>The application is intended to be accessed through the Kubernetes LoadBalancer service using the DNS endpoint below, provided the AWS resources are active and the deployment is healthy.

<strong>LoadBalancer DNS:</strong>

a8aabab43aa224de8a81f6b39cf4211b-1392399981.ap-south-2.elb.amazonaws.com

<strong>Application URL:</strong>

"MindTrack Application" (http://a8aabab43aa224de8a81f6b39cf4211b-1392399981.ap-south-2.elb.amazonaws.com)

<strong>Note:</strong> The endpoint is accessible only while the associated AWS resources are active and the application is successfully deployed.

<p><strong>11. Prerequisites</strong></p>The following tools and access are required to reproduce the deployment:

- AWS account with appropriate permissions
- AWS CLI
- Docker
- kubectl
- Git
- Amazon EKS cluster
- Amazon ECR repository
- AWS CodeBuild and CodePipeline access
- IAM permissions for ECR and EKS operations

<p><strong>12. Deployment Procedure</strong></p><strong>Step 1: Clone the Repository</strong>

git clone https://github.com/HarideshKumar/Brain-Tasks-App.git
cd Brain-Tasks-App

<strong>Step 2: Configure AWS CLI</strong>

aws configure

Configure the AWS Region:

ap-south-2

<strong>Step 3: Authenticate with Amazon ECR</strong>

Replace "<AWS_ACCOUNT_ID>" with your AWS account ID.

aws ecr get-login-password --region ap-south-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-2.amazonaws.com

<strong>Step 4: Build and Push the Docker Image</strong>

Build the application image using the Dockerfile and push it to the Amazon ECR repository.

<strong>Step 5: Configure EKS Access</strong>

Update the Kubernetes configuration to connect to the EKS cluster:

aws eks update-kubeconfig --region ap-south-2 --name brain-tasks-cluster

<strong>Step 6: Deploy Kubernetes Resources</strong>

Apply the deployment and service manifests:

kubectl apply -f deployment.yaml -f service.yaml

<strong>Step 7: Verify Kubernetes Resources</strong>

kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services

<strong>Step 8: Access the Application</strong>

Retrieve the LoadBalancer endpoint from the Kubernetes Service output and access the application using a browser.

<p><strong>13. Troubleshooting</strong></p>Issue| Possible Cause| Resolution
CodeBuild deployment authorization failure| Pipeline action role lacks EKS access| Configure the required EKS access entry and permissions
Docker image push failure| ECR authentication or IAM permissions issue| Verify ECR repository access and IAM permissions
Application not accessible| LoadBalancer or application configuration issue| Verify Service, Pods, and application port
Kubernetes deployment failure| Invalid manifest or image reference| Validate YAML and verify image URI
Pods not running| Image pull or resource issue| Inspect Pod events and logs using kubectl

<p><strong>14. Project Outcome</strong></p>This project provides hands-on experience with AWS cloud infrastructure, Docker containerization, Amazon ECR, Amazon EKS, Kubernetes deployment, and CI/CD automation using AWS CodeBuild and CodePipeline.

It also helps develop practical skills in IAM access management, cloud deployment configuration, container orchestration, and application troubleshooting.

<p><strong>15. Screenshots and Evidence</strong></p>Project screenshots and deployment evidence are included in the final project report.
