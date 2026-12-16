---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Build event-driven compute functions with AWS Lambda.
* Expose serverless backends as REST/HTTP APIs using Amazon API Gateway.
* Decouple microservices reliably using Amazon SQS, SNS, and Step Functions.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | - Learn Serverless concepts & AWS Lambda (Execution Role, Triggers, Cold Start, Layers) <br> - **Practice:** Write a Python/Node.js Lambda function triggered by S3 upload events | 11/16/2026 | 11/16/2026 | <https://cloudjourney.awsfcaj.com/> |
| 2 | - Learn Amazon API Gateway (REST API vs HTTP API, CORS, Authorizers) <br> - **Practice:** Build a CRUD serverless API connecting API Gateway, Lambda, and DynamoDB | 11/17/2026 | 11/17/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Learn Amazon SQS (Standard vs FIFO, Dead-Letter Queue) & Amazon SNS (Pub/Sub) <br> - **Practice:** Implement the fan-out pattern (SNS -> SQS -> Lambda) | 11/18/2026 | 11/18/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Learn AWS Step Functions for workflow orchestration <br> - **Practice:** Design a simple state machine chaining multiple Lambda functions | 11/19/2026 | 11/19/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Learn Amazon Cognito for user authentication in serverless apps <br> - Test and debug serverless logs via CloudWatch | 11/20/2026 | 11/20/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 8 Achievements:

* Built a fully functional serverless CRUD API using API Gateway, AWS Lambda, and DynamoDB.
* Implemented asynchronous decoupling with SQS, SNS, and Dead-Letter Queues.
* Orchestrated multi-step serverless workflows using AWS Step Functions.
