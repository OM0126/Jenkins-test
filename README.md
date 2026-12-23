
# End-to-End DevSecOps CI/CD Pipeline on AWS EKS

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/ba87d6d6-a19d-43fd-8294-2085c5bcfb2b" />


## Project Overview

I built an end-to-end DevSecOps CI/CD pipeline to automate the building, testing, scanning and deployment of a Java web application on AWS EKS.

The main purpose of this project was to understand how different DevOps tools work together and how an application moves from source code to a running application in a Kubernetes cluster.

I also wanted to gain practical experience with cloud infrastructure, automation, containerization, GitOps and troubleshooting real deployment issues.

Instead of manually building and deploying the application every time, I automated the process using Jenkins, Docker, SonarQube, Trivy, Kubernetes and Argo CD.

## Project Repositories

This project is divided into two separate GitHub repositories.

| Repository | Purpose |
|---|---|
| [Jenkins-test](https://github.com/OM0126/Jenkins-test) | Application source code and CI pipeline |
| [gitops-Jenkins-test](https://github.com/OM0126/gitops-Jenkins-test) | CD pipeline and Kubernetes manifests |
| [Docker Hub](https://hub.docker.com/r/om0126/register-app-pipeline) | Application Docker images |

The CI repository is responsible for building and testing the application, while the GitOps repository manages the application deployment on Kubernetes.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting Jenkins, SonarQube and the EKS bootstrap server |
| AWS IAM | Managing AWS access and permissions |
| AWS EKS | Running the Kubernetes cluster |
| Git and GitHub | Source code and configuration management |
| Jenkins | CI/CD automation |
| Java 21 | Running and building the Java application |
| Maven | Building and testing the application |
| PostgreSQL | SonarQube database |
| SonarQube | Static code analysis |
| Docker | Application containerization |
| Docker Hub | Storing Docker images |
| Trivy | Container vulnerability scanning |
| Apache Tomcat | Running the Java web application |
| Kubernetes | Container orchestration |
| Argo CD | GitOps-based application deployment |
| eksctl | Creating and managing the EKS cluster |
| kubectl | Managing Kubernetes resources |

## Project Architecture

The complete workflow of the project is:

```
Developer
    |
    v
GitHub Application Repository
    |
    v
Jenkins CI Pipeline
    |
    v
Maven Build and Test
    |
    v
SonarQube Analysis and Quality Gate
    |
    v
Docker Build and Push
    |
    v
Trivy Vulnerability Scan
    |
    v
Cleanup Artifacts
    |
    v
Jenkins CD Pipeline
    |
    v
GitHub GitOps Repository
    |
    v
Argo CD
    |
    v
AWS EKS Cluster
    |
    v
AWS Load Balancer
    |
    v
End Users
```

Slack notifications are shown in the architecture diagram as a planned improvement.

## Infrastructure Setup

I created separate EC2 instances for different components of the project.

| Server | Responsibility |
|---|---|
| Jenkins Master | Manages Jenkins jobs and pipelines |
| Jenkins Agent | Executes builds, tests and Docker operations |
| SonarQube Server | Performs source code analysis |
| EKS Bootstrap Server | Creates and manages the EKS cluster |
| EKS Worker Nodes | Run the application and Kubernetes workloads |

The EKS cluster was created with three worker nodes, while the application was configured to run with two replicas.

## Project Implementation

### 1. Jenkins Master and Agent Setup

I created two Ubuntu EC2 instances, one for the Jenkins master and another for the Jenkins agent.

On the Jenkins master, I installed Java and Jenkins.

On the Jenkins agent, I installed Java and Docker because the application builds and Docker operations are performed on this server.

I configured SSH key-based authentication between the Jenkins master and agent.

After connecting the agent to Jenkins, I configured the agent label as `jenkins-agent`.

I configured Jenkins so that application pipeline stages run on the agent instead of the master.

This helped separate pipeline management from build execution.

### 2. Jenkins Tools and Credentials

I installed and configured the required Jenkins plugins.

I configured the following tools:

- Java 21
- Maven
- Git
- Docker integration
- SonarQube integration
- Workspace Cleanup

I also configured credentials for GitHub, Docker Hub, SonarQube and the Jenkins API.

Instead of storing passwords and access tokens directly inside the Jenkinsfile, I stored them in Jenkins credentials.

### 3. Creating the CI Pipeline

I created a Jenkins pipeline job named `register-app-ci`.

I connected the job to the application repository using Pipeline Script from SCM.

The Jenkinsfile contains the complete CI pipeline configuration.

### 4. Cleanup Workspace

Before starting a new build, Jenkins cleans the previous workspace using `cleanWs()`.

This helps prevent files from previous builds from affecting the current build.

### 5. Checkout Source Code

Jenkins pulls the latest application code from the main branch of the GitHub repository.

The GitHub credentials configured in Jenkins are used for repository access.

### 6. Build Application

I used Maven to build the Java application.

```bash
mvn clean package
```

Maven downloads the required dependencies, compiles the application, runs the configured tests and creates the application artifact.

The application is packaged as a WAR file, which is later deployed using Apache Tomcat.

### 7. Test Application

After building the application, Jenkins runs the application tests using Maven.

```bash
mvn test
```

This stage helps identify problems in the application before continuing with the next stages.

### 8. SonarQube Setup and Integration

I created a separate EC2 instance for SonarQube.

I installed PostgreSQL and created a database for SonarQube.

After configuring the database connection and required Linux system settings, I started the SonarQube service.

I generated an authentication token from SonarQube and stored it in Jenkins credentials.

I then configured the SonarQube server in Jenkins and added a code analysis stage to the pipeline.

```bash
mvn sonar:sonar
```

SonarQube helps identify code quality issues, bugs, vulnerabilities and maintainability problems in the source code.

### 9. Quality Gate and Webhook

I configured a webhook in SonarQube to communicate the code analysis result back to Jenkins.

I also added a Quality Gate stage in the Jenkins pipeline.

In the current learning setup, Jenkins checks the Quality Gate result, but the pipeline is not configured to automatically stop when the Quality Gate fails.

### 10. Docker Image Build and Push

After the code analysis, Jenkins builds a Docker image using the Dockerfile available in the application repository.

The Dockerfile uses Apache Tomcat as the base image and copies the generated WAR file into the Tomcat web applications directory.

I configured Docker Hub credentials in Jenkins so that Jenkins could push the application images to Docker Hub.

The image version is generated using the release version and Jenkins build number.

Example:

```
om0126/register-app-pipeline:1.0.0-26
```

Here, `1.0.0` represents the application release version and `26` represents the Jenkins build number.

The pipeline pushes both the versioned image and the latest image tag.

Using versioned images helps identify which application build is deployed and makes it easier to manage rollbacks.

### 11. Trivy Vulnerability Scanning

I integrated Trivy into the Jenkins pipeline to scan the Docker image for known vulnerabilities.

Trivy runs inside a Docker container on the Jenkins agent and displays high and critical vulnerability findings in the Jenkins console.

The current scan reports vulnerabilities without automatically blocking the deployment based on their severity.

### 12. Cleanup Artifacts

After the image scan, Jenkins removes the locally tagged application Docker images from the agent.

This helps reduce unnecessary storage usage on the build server.

The images already pushed to Docker Hub remain available for deployment.

### 13. Trigger CD Pipeline

After completing the CI stages, Jenkins triggers a separate CD pipeline.

The CI pipeline passes the newly generated image version using the `IMAGE_TAG` parameter.

The CD pipeline updates the Kubernetes deployment configuration in the GitOps repository.

Argo CD then detects the updated configuration and deploys the new application version to AWS EKS.

## CI Pipeline Stages

| Stage | Purpose |
|---|---|
| Cleanup Workspace | Removes files from previous builds |
| Checkout from SCM | Pulls the application source code |
| Build Application | Builds the Java application |
| Test Application | Runs application tests |
| SonarQube Analysis | Checks source code quality |
| Quality Gate | Checks the SonarQube analysis result |
| Build and Push Docker Image | Builds and uploads the application image |
| Trivy Scan | Scans the image for vulnerabilities |
| Cleanup Artifacts | Removes locally tagged application images |
| Trigger CD Pipeline | Starts the deployment update process |

## Continuous Integration Automation

I configured Poll SCM in Jenkins to check the GitHub repository for new commits.

Whenever a developer pushes a change to the application repository, Jenkins detects the change and starts the CI pipeline.

After completing the pipeline, Jenkins triggers the CD job with the new image version.

This removes the need to manually build the application, create Docker images and update the Kubernetes deployment for every code change.

## Troubleshooting and Challenges

During this project, I faced several practical issues. I investigated these problems using Jenkins console logs and Linux commands.

### Trivy Scan Failure

One of the Jenkins builds failed during the Trivy scan.

The error message was:

```
no space left on device
```

I connected to the Jenkins agent and checked the disk usage.

```bash
df -h
df -i
docker system df
docker ps -a --size
docker images
```

I found that the root filesystem was 97% full.

Multiple stopped Trivy containers were consuming approximately 18 GB of disk space because a new container was created every time the scan was executed.

I removed the unnecessary stopped containers and identified the `--rm` option as the permanent prevention step.

The improved Docker command automatically removes the scan container after execution.

The `--rm` change still needs to be committed if it was applied only through Jenkins Replay.

### GitHub Authentication Failure

The CD pipeline initially failed while pushing the updated deployment file to GitHub.

The error returned HTTP 403.

I checked the GitHub credentials and repository permissions configured in Jenkins and corrected the access issue.

### Incorrect Docker Image Tag

The CD pipeline also generated an incorrect Docker image reference.

This caused the newly created Kubernetes pod to enter the ImagePullBackOff state.

I investigated the issue using Kubernetes commands and corrected the image replacement command in the CD Jenkinsfile.

After correcting the configuration, Argo CD deployed the application successfully.

## Project Result

The CI and CD pipelines were successfully connected and tested.

The application was built, tested, analyzed, containerized and deployed on AWS EKS using the automated workflow.

The Argo CD dashboard showed the application as Healthy and Synced, with two running application pods.

## What I Learned

Through this project, I gained practical experience in:

- Setting up Jenkins master and agent architecture.
- Configuring SSH authentication between servers.
- Building and testing applications using Maven.
- Integrating SonarQube with Jenkins.
- Managing application images using Docker and Docker Hub.
- Scanning container images using Trivy.
- Managing Jenkins credentials.
- Creating AWS EKS infrastructure.
- Connecting CI and CD pipelines.
- Implementing GitOps using Argo CD.
- Reading system logs and troubleshooting pipeline failures.
- Identifying and resolving Linux storage issues.
- Understanding Kubernetes deployments and rolling updates.

This project helped me understand not only how to deploy an application but also how to investigate and resolve issues when different components fail.

## Future Improvements

- Configure and verify Slack notifications.
- Implement Horizontal Pod Autoscaling.
- Perform application load testing.
- Improve infrastructure monitoring.
- Configure stricter security and quality gates.
- Improve Docker image and vulnerability database cache management.

## Continuous Delivery Repository

The CD pipeline, Kubernetes manifests and Argo CD deployment details are available in the following repository:

[GitOps Continuous Delivery Repository](https://github.com/OM0126/gitops-Jenkins-test)


