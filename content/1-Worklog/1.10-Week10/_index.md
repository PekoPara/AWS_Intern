---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Finish the project backend: voting, image moderation, and cleanup of expired incidents.
* Apply least-privilege IAM permissions to each Lambda function.
* Expose the API securely through API Gateway and CloudFront.
* Build the map frontend and get the report-and-view flow working end to end.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Write the `map-vote` Lambda: one vote per IP per incident (IP hashed with SHA-256 plus a salt), writing the vote and incrementing the counter in one DynamoDB transaction <br> - Write the `map-cleanup` Lambda: mark overdue incidents as EXPIRED | 16/11/2026 | 16/11/2026      | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html> |
| 3   | - Write the `map-moderation` Lambda with Amazon Rekognition (DetectModerationLabels) to block inappropriate images <br> - Email the moderator through SNS when an image is rejected <br> - Configure an S3 Event Notification to invoke the Lambda on new images | 17/11/2026 | 17/11/2026      | <https://docs.aws.amazon.com/rekognition/latest/dg/moderation.html> |
| 4   | - Write a separate inline IAM policy for each Lambda, granting only the actions and resources it needs <br> - Create a REST API in API Gateway: `GET /api/incidents`, `POST /api/reports`, `POST /api/votes`, with Lambda proxy integration <br> - Deploy the `prod` stage and set throttling | 18/11/2026 | 18/11/2026      | <https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html> |
| 5   | - Configure CloudFront with 2 origins: <br>&emsp; + The frontend S3 bucket through Origin Access Control (OAC) <br>&emsp; + API Gateway for the `/api/*` path, with a secret `X-Origin-Verify` header so the API cannot be called directly <br> - Configure CORS on the image bucket | 19/11/2026 | 19/11/2026      | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html> |
| 6   | - Build the map web frontend with MapLibre and Amazon Location Service (API key restricted by permissions and domain) <br> - Resize images and strip EXIF with Canvas before upload <br> - Upload the frontend to S3 and test the flow: submit report → moderation → shown on the map | 20/11/2026 | 20/11/2026      | <https://docs.aws.amazon.com/location/latest/developerguide/what-is.html> |

### Week 10 Achievements:

* Completed all 5 backend Lambda functions: view incidents, submit reports, vote, moderate, clean up.
* Automated image moderation with Rekognition: blocks inappropriate images and notifies the moderator by email.
* Used a DynamoDB transaction to prevent duplicate votes without corrupting the counter.
* Each Lambda has only the permissions it needs (least privilege).
* The website and API share one CloudFront domain over HTTPS; the S3 buckets and API Gateway cannot be reached directly from outside.
* Got the main flow working end to end: open the map, submit a report with a photo, the photo is approved and appears on the map.
