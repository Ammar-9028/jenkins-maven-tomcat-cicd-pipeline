# End-to-End CI/CD Pipeline Automation using Jenkins, Maven & Tomcat on AWS

## Project Overview
This project demonstrates an automated CI/CD pipeline for deploying a Java web application on an AWS EC2 Ubuntu server using Jenkins, Maven, GitHub, and Apache Tomcat.

Whenever a developer pushes code changes to GitHub, a webhook triggers Jenkins to automatically build and deploy the application.

## Architecture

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
4. Cloned the Java application source code from GitHub.
5. Built the application using `mvn clean package`.
6. Generated a WAR deployment artifact.
7. Installed and configured Apache Tomcat.
8. Created a declarative Jenkins pipeline.
9. Integrated GitHub with Jenkins using Webhooks.
10. Automated application deployment to Tomcat.

## Jenkins Pipeline Stages
- Git Checkout
- Maven Build
- Check WAR
- Deploy to Tomcat

## Automated Deployment
GitHub code changes trigger the Jenkins pipeline automatically through a webhook.

Jenkins checks out the latest code, builds the application using Maven, and deploys the generated WAR file to Apache Tomcat.

## Project Outcome
Successfully implemented a CI/CD pipeline that automates Java application build and deployment on AWS EC2.

## Screenshots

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

## Architecture Diagram
![Jenkins CI/CD Architecture](screenshots/Architecture.png)

## Author
Mohammed Ammar Iqbal Ahmed

GitHub: https://github.com/Ammar-9028
