# Serverless File Storage Application (Google Drive Clone)

This project builds a highly scalable, fully serverless file storage application (a Google Drive clone) using AWS best practices.

## Technical Architecture Overview

| Layer | Service | Purpose |
|---|---|---|
| Storage | **Amazon S3** | Secure file storage |
| Database | **Amazon DynamoDB** | Fast metadata lookups |
| Messaging | **Amazon SQS** | Decoupling storage events from processing |
| Compute | **AWS Lambda** | Serverless backend logic |
| Routing | **Amazon API Gateway** | RESTful API routing and rate-limiting |
| Frontend | **Amazon EC2** | Hosting a lightweight Python Flask web interface |

---

## 🎉 Congratulations, Cloud Architect!

You have successfully built a highly scalable File Storage (Drive Clone) application on AWS.

By leveraging event-driven architecture, you have deployed an application that scales automatically, securely decouples storage from database processing, and provides a lightweight web interface for users.

## What You Have Mastered

- **Object Storage** — You configured an Amazon S3 bucket with event notifications to trigger downstream processes.
- **Asynchronous Messaging** — You utilized Amazon SQS to decouple S3 upload events from your DynamoDB metadata updates, ensuring no events are lost.
- **Serverless Compute** — You deployed Python logic using AWS Lambda to process background SQS messages and handle real-time REST API requests.
- **API Management** — You secured your backend with API Gateway, utilizing API Keys and Usage Plans to prevent abuse.
- **Frontend Hosting** — You deployed a lightweight Python Flask application on an EC2 instance to serve as the user interface.
