**GUVI DevOps Final Project 1 – Brain-Tasks-App (MindTrack)**

**1. Project Overview**

**Brain-Tasks-App (MindTrack)** is a React-based task management application deployed using AWS cloud infrastructure and DevOps practices.

This project demonstrates application containerization, CI/CD workflow implementation, Docker image management using Amazon Elastic Container Registry (ECR), and Kubernetes deployment using Amazon Elastic Kubernetes Service (EKS).

The objective is to automate the application build and deployment process while applying cloud-native deployment practices.

**2. Project Objectives**

- Deploy a React application in a cloud environment.
- Containerize the application using Docker.
- Store and manage Docker images in Amazon ECR.
- Deploy the application using Kubernetes on Amazon EKS.
- Implement a CI/CD workflow using AWS CodePipeline and AWS CodeBuild.
- Configure Kubernetes Deployment and Service resources.
- Expose the application through a Kubernetes LoadBalancer.
- Gain practical experience with AWS, Docker, Kubernetes, and CI/CD automation.

**3. Technologies Used**

| Technology | Purpose |
|---|---|
| Amazon Web Services (AWS) | Cloud infrastructure and deployment platform |
| GitHub | Source code repository |
| AWS CodePipeline | CI/CD pipeline orchestration |
| AWS CodeBuild | Build automation and Docker image creation |
| Amazon ECR | Container image storage |
| Amazon EKS | Managed Kubernetes cluster |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| AWS IAM | Identity and access management |
| YAML | Build and Kubernetes configuration |

**4. Project Architecture**

```text
GitHub Repository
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
```

**5. AWS Infrastructure Details**

| Configuration | Details |
|---|---|
| AWS Region | ap-south-2 (Hyderabad) |
| EKS Cluster | brain-tasks-cluster |
| ECR Repository | brain-tasks-app |
| Application Port | 3000 |
| Kubernetes Deployment Manifest | deployment.yaml |
| Kubernetes Service Manifest | service.yaml |
| CodeBuild Configuration | buildspec.yml |

**6. GitHub Repository**

**Repository URL:**

[Brain-Tasks-App – GitHub Repository](https://github.com/HarideshKumar/Brain-Tasks-App)

**Repository Structure**

```text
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
```

**Project File Description**

| File / Folder | Description |
|---|---|
| dist/ | Contains compiled production application files |
| Dockerfile | Defines the Docker image build configuration |
| buildspec.yml | Contains AWS CodeBuild build instructions |
| deployment.yaml | Defines Kubernetes Deployment resources |
| service.yaml | Defines Kubernetes Service configuration |
| README.md | Project documentation |

**7. CI/CD Pipeline Workflow**

The CI/CD pipeline is designed to follow this workflow:

1. Source code is maintained in the GitHub repository.
2. AWS CodePipeline retrieves the source code.
3. AWS CodeBuild executes the build instructions.
4. Docker builds the application image.
5. The Docker image is pushed to Amazon ECR.
6. The deployment stage connects to the Amazon EKS cluster.
7. Kubernetes manifests are applied to deploy the application.
8. The application is exposed through a LoadBalancer service.

**8. Docker and Amazon ECR**

Docker is used to package the application into a container image.

Amazon ECR provides a private repository for storing and managing the Docker image.

**ECR Configuration**

- **Repository Name:** `brain-tasks-app`
- **AWS Region:** `ap-south-2`
- **Image Tag:** `v1`

The container image is built using the Dockerfile and pushed to Amazon ECR as part of the build workflow.

**9. Kubernetes Deployment**

Amazon EKS is used to manage the Kubernetes application deployment.

**Deployment Manifest**

The `deployment.yaml` file defines the Kubernetes Deployment resource, including the container image and application configuration.

**Service Manifest**

The `service.yaml` file defines the Kubernetes Service resource used to expose the application.

**Application Port**

The application is configured to run on port `3000`.

**10. Application Access**

The application is intended to be accessed through the Kubernetes LoadBalancer service using the DNS endpoint below, provided the AWS resources are active and the deployment is healthy.

**LoadBalancer DNS:**

```text
a8aabab43aa224de8a81f6b39cf4211b-1392399981.ap-south-2.elb.amazonaws.com
```

**Application URL:**

[MindTrack Application](http://a8aabab43aa224de8a81f6b39cf4211b-1392399981.ap-south-2.elb.amazonaws.com)

**Note:** The endpoint is accessible only while the associated AWS resources are active and the application is successfully deployed.

**11. Prerequisites**

The following tools and access are required to reproduce the deployment:

- AWS account with appropriate permissions
- AWS CLI
- Docker
- kubectl
- Git
- Amazon EKS cluster
- Amazon ECR repository
- AWS CodeBuild and CodePipeline access
- IAM permissions for ECR and EKS operations

**12. Deployment Procedure**

**Step 1: Clone the Repository**

```bash
git clone https://github.com/HarideshKumar/Brain-Tasks-App.git
cd Brain-Tasks-App
```

**Step 2: Configure AWS CLI**

```bash
aws configure
```

Configure the AWS Region:

```text
ap-south-2
```

**Step 3: Authenticate with Amazon ECR**

Replace `<AWS_ACCOUNT_ID>` with your AWS account ID.

```bash
aws ecr get-login-password --region ap-south-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.ap-south-2.amazonaws.com
```

**Step 4: Build and Push the Docker Image**

Build the application image using the Dockerfile and push it to the Amazon ECR repository.

**Step 5: Configure EKS Access**

Update the Kubernetes configuration to connect to the EKS cluster:

```bash
aws eks update-kubeconfig --region ap-south-2 --name brain-tasks-cluster
```

**Step 6: Deploy Kubernetes Resources**

Apply the deployment and service manifests:

```bash
kubectl apply -f deployment.yaml -f service.yaml
```

**Step 7: Verify Kubernetes Resources**

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
```

**Step 8: Access the Application**

Retrieve the LoadBalancer endpoint from the Kubernetes Service output and access the application using a browser.

**13. Troubleshooting**

| Issue | Possible Cause | Resolution |
|---|---|---|
| CodeBuild deployment authorization failure | Pipeline action role lacks EKS access | Configure the required EKS access entry and permissions |
| Docker image push failure | ECR authentication or IAM permissions issue | Verify ECR repository access and IAM permissions |
| Application not accessible | LoadBalancer or application configuration issue | Verify Service, Pods, and application port |
| Kubernetes deployment failure | Invalid manifest or image reference | Validate YAML and verify image URI |
| Pods not running | Image pull or resource issue | Inspect Pod events and logs using kubectl |

**14. Project Outcome**

This project provides hands-on experience with AWS cloud infrastructure, Docker containerization, Amazon ECR, Amazon EKS, Kubernetes deployment, and CI/CD automation using AWS CodeBuild and CodePipeline.

It also helps develop practical skills in IAM access management, cloud deployment configuration, container orchestration, and application troubleshooting.

**15. Screenshots and Evidence**

Project screenshots and deployment evidence are included in the final project report.

