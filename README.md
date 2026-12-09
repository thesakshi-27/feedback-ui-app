
# AWS Serverless Feedback Web Application

## 📌 Project Overview

This project is an AWS-based serverless feedback application that allows users to submit feedback through a web interface. The feedback is processed using AWS Lambda, stored in DynamoDB, and email notifications are sent using Amazon SES.

The frontend is hosted on Amazon S3 and delivered through CloudFront. GitHub Actions is used to automate frontend deployment through CI/CD.

## 🛠️ Technologies Used

- AWS S3 – Static website hosting and file storage
- AWS Lambda – Backend processing using Python
- Amazon DynamoDB – Database management
- API Gateway – REST API integration
- Amazon SES – Email notifications
- Amazon CloudFront – Content delivery
- AWS IAM – Access management
- Amazon CloudWatch – Monitoring and logs
- GitHub – Source code management
- GitHub Actions – CI/CD automation

## 🏗️ Architecture

```text
              USER
                |
                v
            CLOUDFRONT
                |
                v
             AMAZON S3
            (Frontend)
                |
                v
           API GATEWAY
                |
                v
             LAMBDA
                |
       +--------+--------+
       |        |        |
       v        v        v
    DynamoDB   SES       S3
    Feedback  Email   PDF Storage
```

## ⚙️ Implementation Steps

1. Created an S3 bucket for storing frontend files.
2. Created a DynamoDB table for storing feedback.
3. Created an AWS Lambda function using Python.
4. Configured environment variables in Lambda.
5. Verified receiver email address using Amazon SES.
6. Created a REST API using API Gateway.
7. Integrated API Gateway with Lambda using the POST method.
8. Created another S3 bucket for website hosting.
9. Uploaded the index.html file to S3.
10. Created a CloudFront distribution.
11. Configured Origin Access Control (OAC).
12. Updated the S3 bucket policy to allow CloudFront access.
13. Configured IAM permissions for AWS services.
14. Created a GitHub repository and uploaded project files.
15. Configured GitHub repository secrets and variables.
16. Created a YAML workflow file for CI/CD automation.
17. Used Git commands to push changes to GitHub.

## 🔄 CI/CD Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
S3 Deployment
    |
    v
CloudFront Invalidation
    |
    v
Updated Website
```

## 🔐 Security Configuration

- IAM policies for controlled AWS resource access.
- S3 bucket policies for secure storage.
- CloudFront Origin Access Control.
- GitHub Secrets for storing AWS credentials.
- SES identity verification for email notifications.

## 📊 Monitoring

Amazon CloudWatch is used to monitor Lambda execution, view logs and troubleshoot errors.

## 🎯 Project Outcome

Implemented a serverless web application using AWS services with automated frontend deployment through GitHub Actions.

This project demonstrates practical knowledge of AWS cloud services, serverless architecture, REST APIs, Python, IAM, GitHub and CI/CD automation.

## 👩‍💻 Author

**Sakshi Sanas**

GitHub: [Add Your GitHub Profile URL](https://github.com/)
