# Serverless File Storage Application (Google Drive Clone)

A scalable file-storage web application built on AWS serverless services: users upload and manage files through a lightweight Flask interface, files land in Amazon S3, and metadata is processed asynchronously so uploads never block on database writes.

![Application Screenshot](Screenshot%20From%202026-09-09%2017-36-24.png)

## Architecture

```
Browser --> Flask UI (EC2) --> API Gateway --> Lambda --> S3 (files)
                                                    |
                                          S3 event notification
                                                    |
                                                    v
                                              Amazon SQS
                                                    |
                                                    v
                                          Lambda --> DynamoDB (metadata)
```

| Layer | Service | Purpose |
|---|---|---|
| Frontend | **Amazon EC2** | Hosts the Python Flask web interface |
| API | **Amazon API Gateway** | REST routing, secured with API keys and usage plans |
| Compute | **AWS Lambda** | Handles API requests and background processing |
| Storage | **Amazon S3** | Durable file storage with event notifications on upload |
| Messaging | **Amazon SQS** | Decouples upload events from metadata processing so no event is lost |
| Database | **Amazon DynamoDB** | Fast file-metadata lookups |

## How it works

1. A user uploads a file through the Flask interface; the request goes through API Gateway (API key + usage plan protect the backend from abuse) to Lambda, which stores the file in S3.
2. S3 fires an event notification into an SQS queue.
3. A second Lambda consumes the queue and writes the file's metadata to DynamoDB — asynchronously, so a slow database write never delays or loses an upload.
4. Listing and retrieving files reads metadata from DynamoDB and the objects from S3.

## Key concepts demonstrated

- **Event-driven decoupling** — S3 events → SQS → Lambda, so storage and metadata processing scale and fail independently
- **Serverless backend** — Lambda for both synchronous API handling and asynchronous background work
- **API protection** — API Gateway API keys and usage plans for rate limiting
- **Right tool per layer** — S3 for objects, DynamoDB for metadata, EC2 only where a persistent web UI is needed

## Skills demonstrated

Amazon S3, AWS Lambda, Amazon SQS, Amazon DynamoDB, Amazon API Gateway, Amazon EC2, Python/Flask, and event-driven architecture design.

---
*Built as a hands-on AWS project. Part of my AWS Solutions Architect Associate (SAA-C03) preparation and cloud portfolio.*
