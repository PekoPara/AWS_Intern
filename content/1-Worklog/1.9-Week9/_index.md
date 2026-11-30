---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Kick off the team project **Community Incident Map on AWS Serverless**: a website where people report traffic incidents (flooding, congestion, accidents, damaged roads) with a photo and location.
* Analyze the problem, define the scope, and design a serverless architecture.
* Design the data model and estimate costs.
* Build the storage and data layer and the first Lambda functions.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Team meeting: analyze the problem and target users <br> - Define completion criteria: submit reports with photo and location, image moderation, voting, auto-expiry after 24 hours <br> - Agree on scope: no login, admin page, or mobile app for now | 09/11/2026 | 09/11/2026      | |
| 3   | - Design the serverless architecture and draw the diagram <br> - Choose services: CloudFront, WAF, S3, API Gateway, Lambda, DynamoDB, Rekognition, SNS, EventBridge, Amazon Location Service, CloudWatch <br> - Describe the data flows: view map, submit report, moderation, voting, expiry | 10/11/2026 | 10/11/2026      | <https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html> |
| 4   | - Design the DynamoDB data model: <br>&emsp; + `Incidents` table with the `status-expiresAt-index` GSI <br>&emsp; + `Votes` table (key `incidentId` + `voterId`) <br>&emsp; + Status lifecycle: PENDING → APPROVED / REJECTED → EXPIRED <br> - Estimate costs with the AWS Pricing Calculator | 11/11/2026 | 11/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html> <br> <https://calculator.aws/> |
| 5   | - Prepare the account: enable MFA, create an AWS Budgets alert <br> - Create 2 DynamoDB tables (on-demand, TTL enabled) <br> - Create 2 S3 buckets (frontend and images), keep Block all public access, lifecycle rule deleting images after 10 days <br> - Create the `map-moderation` SNS topic that emails the moderator | 12/11/2026 | 12/11/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html> |
| 6   | - Write the `map-api` Lambda: query approved incidents through the GSI and return presigned URLs for the images <br> - Write the `map-report` Lambda: validate input, turn coordinates into an address with Amazon Location (ReverseGeocode), save as PENDING, return a presigned upload URL | 13/11/2026 | 13/11/2026      | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html> |

### Week 9 Achievements:

* The team agreed on the problem, scope, and completion criteria for the project.
* Finished the serverless architecture diagram and can justify the choice of each service.
* Designed a DynamoDB data model that uses a GSI to fetch incidents by status and expiry time, with a demo-scale cost estimate.
* Built the data and storage layer: 2 DynamoDB tables, 2 private S3 buckets with lifecycle rules, an SNS topic, and a cost alert.
* Wrote the first 2 Lambda functions. Images go straight from the browser to S3 through presigned URLs, so the bucket never has to be public.
