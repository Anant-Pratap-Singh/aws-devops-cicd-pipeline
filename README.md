
# AWS DevOps & Final Cloud Deployment Project

## Project Overview

This project demonstrates the implementation of a cloud-based application using Amazon Web Services (AWS). It combines AWS cloud services with basic DevOps and CI/CD concepts to build, test, and deploy a web application.

The project includes a static website hosted on Amazon S3 and a serverless greeting application using AWS Lambda and API Gateway.

## Objectives

- Understand AWS cloud deployment.
- Implement serverless computing.
- Configure basic cloud security and permissions.
- Understand CI/CD workflow using GitHub Actions.
- Monitor application execution using CloudWatch.
- Document the complete cloud architecture.

## AWS Services Used

1. **Amazon S3:** Used for storing and hosting static website files.
2. **AWS Lambda:** Executes the serverless greeting function.
3. **Amazon API Gateway:** Provides an HTTP endpoint to invoke the Lambda function.
4. **AWS IAM:** Manages roles and permissions for AWS resources.
5. **Amazon CloudWatch:** Used for monitoring and viewing Lambda execution logs.

## Project Architecture

The application follows this workflow:

User / Browser → Amazon S3 → API Gateway → AWS Lambda → CloudWatch

AWS IAM provides the necessary execution permissions to Lambda.

### Architecture Diagram

![AWS Architecture Diagram](aws-architecture.png)

## Implementation Steps

### 1. Static Website Deployment
- Created an Amazon S3 bucket.
- Uploaded the website files.
- Configured the website hosting settings.
- Verified the website deployment.

### 2. Serverless Application
- Created an AWS Lambda function.
- Configured the greeting function.
- Created an API Gateway endpoint.
- Connected API Gateway with Lambda.
- Tested the API successfully.

### 3. Security Configuration
- Used the existing AWS Academy LabRole.
- Verified existing IAM permissions.
- Enabled S3 Block Public Access settings.
- Enabled S3 default encryption.
- Enabled bucket versioning.

### 4. Monitoring
- Used Amazon CloudWatch for monitoring.
- Verified Lambda execution logs.

### 5. CI/CD Concepts
- Created a GitHub repository.
- Added a GitHub Actions workflow.
- Configured repository secrets for AWS credentials.
- Used GitHub Actions to understand automated deployment.

## Testing and Results

The serverless application was tested successfully.

**Sample API Response:**

Hello Anant, welcome to AWS Serverless Computing. Status success.

The application successfully executed the Lambda function through API Gateway.

The GitHub Actions workflow was also configured and tested.

## Security Considerations

- AWS IAM roles are used to manage permissions.
- AWS credentials are stored as GitHub repository secrets.
- S3 default encryption is enabled.
- S3 Block Public Access settings are enabled.
- Existing AWS Academy role permissions are retained.

## Key Learnings

- AWS cloud infrastructure and deployment.
- Amazon S3 static website hosting.
- Serverless application development.
- API Gateway and Lambda integration.
- IAM roles and security permissions.
- CloudWatch monitoring.
- Git and GitHub version control.
- GitHub Actions and CI/CD fundamentals.

## Conclusion

This project provided practical exposure to AWS cloud services, serverless application deployment, cloud security, monitoring, and DevOps fundamentals. It helped develop an understanding of how different AWS services work together to support a cloud-based application.

## Author

**Anant Pratap Singh**

B.Tech – Computer Science and Engineering

GitHub: https://github.com/Anant-Pratap-Singh
