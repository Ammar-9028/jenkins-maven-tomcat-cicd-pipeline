# End-to-End CI/CD Pipeline Automation using Jenkins, Maven & Tomcat on AWS

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for automating the build and deployment of a Java web application on an AWS EC2 Ubuntu server.

Whenever a developer pushes code changes to GitHub, a GitHub Webhook automatically triggers Jenkins. Jenkins fetches the latest source code, builds the application using Maven, and deploys the generated WAR file to Apache Tomcat.

## Architecture Diagram

![Jenkins CI/CD Architecture](screenshots/Architecture.png)

### CI/CD Workflow

GitHub → GitHub Webhook → Jenkins → Maven Build → WAR Artifact → Apache Tomcat → Web Application

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Jenkins
- Java 21
- Apache Maven
- Git & GitHub
- Apache Tomcat 9
- GitHub Webhooks

## Project Implementation

1. Created and configured an AWS EC2 Ubuntu instance.
2. Installed Java 21 and Jenkins.
3. Installed and configured Apache Maven.
4. Connected the GitHub repository with Jenkins.
5. Built the Java application using `mvn clean package`.
6. Generated the WAR deployment artifact.
7. Installed and configured Apache Tomcat.
8. Created a Declarative Jenkins Pipeline.
9. Configured GitHub Webhooks to trigger automatic builds.
10. Deployed the WAR file to Apache Tomcat.

## Jenkins Pipeline Stages

1. **Git Checkout** – Fetches source code from GitHub.
2. **Maven Build** – Compiles and packages the Java application.
3. **Check WAR** – Verifies the generated WAR artifact.
4. **Deploy to Tomcat** – Deploys the WAR file to the Tomcat server.

## Automated Deployment

GitHub Webhooks automatically trigger the Jenkins pipeline whenever code changes are pushed to the repository.

Jenkins checks out the latest code, builds the application using Maven, and deploys the generated WAR file to Apache Tomcat.

## Project Outcome

- Successfully implemented an end-to-end CI/CD pipeline.
- Automated Java application build and deployment.
- Integrated GitHub Webhooks with Jenkins.
- Deployed the application on AWS EC2 using Apache Tomcat.
- Reduced manual deployment steps through automation.

## Project Screenshots

### 1. Jenkins Dashboard

![Jenkins Dashboard](screenshots/Jenkins%20Dashboard.png)

### 2. Pipeline Stages

![Pipeline Stages](screenshots/Pipeline%20Stages.png)

### 3. Jenkins Console Output

![Console Output](screenshots/Console%20Output.png)

### 4. Running Application

![Running Application](screenshots/Running%20Application.png)

### 5. GitHub Repository

![GitHub Repository](screenshots/GitHub%20Repository.png)

## Author

**Mohammed Ammar Iqbal Ahmed**

GitHub: [Ammar-9028](https://github.com/Ammar-9028)
