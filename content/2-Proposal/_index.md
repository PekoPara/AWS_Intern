---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Community Incident Map
## A Real-Time Traffic Incident Reporting Website on AWS Serverless

**Team:** DongCamCongKho

| Member | Student ID |
| --- | --- |
| Lê Đức Gia Bảo | SE203495 |
| Huỳnh Quang Trí | SE203594 |

### 1. Executive Summary
Community Incident Map is a website where road users report incidents as they happen: flooding, traffic jams, accidents, or damaged roads. Each report has an incident type, a photo, and a location on the map. Anyone who opens the site sees nearby incidents and can vote on whether an incident is still there.

The system runs entirely on AWS serverless services in the Singapore region (`ap-southeast-1`). Photos are moderated automatically with Amazon Rekognition before they appear on the map, and reports expire after 24 hours so the map always reflects the current situation. At demo scale the estimated cost is about **20 USD/month**, and it costs almost nothing when nobody is using it.

### 2. Problem Statement
*What's the Problem?*
Road users usually only find out that the road ahead is flooded or jammed once they get there. Information on social media is scattered, hard to search by location, and nobody knows whether a post is still accurate.

Building such a system ourselves means solving these problems:
- Accept photos from strangers without making the storage public.
- Block inappropriate, off-topic, and spam images.
- Remove stale reports so the map stays accurate.
- Keep costs low while traffic is small and uneven.

*The Solution*
A static website is served through Amazon CloudFront over HTTPS, since browsers only allow camera and GPS access on HTTPS. Users submit reports through API Gateway and Lambda. Photos are uploaded straight from the browser to S3 with a presigned URL, so the bucket stays private. When a photo lands in S3, a Lambda function calls Amazon Rekognition to moderate it before it can appear on the map. The map and coordinate-to-address lookup use Amazon Location Service. EventBridge Scheduler regularly runs a cleanup Lambda to mark expired reports.

*Benefits*
- Road users get a location-based source of information, confirmed by the community.
- Automatic moderation reduces the moderator's workload: they only get an email when a photo is rejected.
- The serverless model is pay-per-use, so there are no idle servers to pay for.
- The team applies almost everything learned during the internship: IAM, S3, Lambda, DynamoDB, API Gateway, CloudFront, WAF, CloudWatch.

### 3. Solution Architecture

![Community Incident Map architecture](/images/2-Proposal/architecture.jpg)

*AWS Services Used*
- *Amazon CloudFront*: a single HTTPS domain for both the frontend and the API (`/api/*`).
- *AWS WAF*: Core rule set and per-IP rate limits against spam.
- *Amazon S3*: 2 private buckets, one for the frontend (accessed through OAC) and one for photos (deleted after 10 days).
- *Amazon API Gateway*: a REST API with 3 endpoints and throttling.
- *AWS Lambda*: 5 functions: view incidents, submit reports, vote, moderate, clean up.
- *Amazon DynamoDB*: `Incidents` and `Votes` tables in on-demand mode.
- *Amazon Rekognition*: image moderation without training a custom model.
- *Amazon Location Service*: map display and coordinate-to-address lookup (ReverseGeocode).
- *Amazon SNS*: emails to the moderator and error alerts.
- *Amazon EventBridge Scheduler*: runs the cleanup Lambda every 15 minutes.
- *Amazon CloudWatch*: logs and alarms.
- *AWS IAM, AWS Budgets*: least-privilege permissions for each Lambda and cost alerts.

*Main Flows*
1. **View the map:** the browser loads the frontend from CloudFront and calls `GET /api/incidents` to get approved incidents (with time-limited image links).
2. **Submit a report:** `POST /api/reports` → Lambda validates the input, looks up the address from the coordinates, saves the report as `PENDING`, and returns a presigned URL. The browser shrinks the photo, strips EXIF, and uploads it to S3.
3. **Moderation:** S3 invokes the moderation Lambda. Step 1 blocks inappropriate images; step 2 only accepts photos showing roads, vehicles, flooding, fire, or smoke. The result is `APPROVED` or `REJECTED`; rejected photos trigger an email.
4. **Voting:** `POST /api/votes` → Lambda records the vote and updates the counter in a single transaction. Each IP can vote once per incident, and the IP is hashed before it is stored.
5. **Expiry:** EventBridge Scheduler runs the cleanup Lambda, which moves reports older than 24 hours to `EXPIRED`.

*Data Model*
| Table | Key | Notes |
| --- | --- | --- |
| `Incidents` | `incidentId` | GSI `status-expiresAt-index` to fetch incidents by status and expiry time |
| `Votes` | `incidentId` + `voterId` | `voterId` is a SHA-256 hash of the IP plus a salt |

### 4. Technical Implementation
*Implementation Phases*
1. *Analysis and design*: define the problem and scope, draw the architecture, choose services, design the DynamoDB tables.
2. *Data and backend*: create tables, buckets, and the SNS topic; write 5 Lambda functions in Node.js; grant separate IAM permissions to each function.
3. *API and frontend*: API Gateway, CloudFront with 2 origins, a map frontend using MapLibre and Amazon Location.
4. *Moderation, voting, expiry*: Rekognition, DynamoDB transactions, EventBridge Scheduler.
5. *Protection, monitoring, documentation*: WAF, CloudWatch alarms, testing, a deployment guide, the cost estimate.

*Technical Requirements*
- Lambda functions use the Node.js 22.x runtime and AWS SDK v3.
- The frontend is plain HTML, CSS, and JavaScript with no build step.
- The demo is deployed with the AWS CLI (the `deploy.mjs` script), with a step-by-step Console guide so others can redeploy it.
- Security:
  - No bucket is public.
  - API Gateway only accepts requests that come through CloudFront (checked with the secret `X-Origin-Verify` header).
  - The map API key is restricted by permissions, domain, and expiry date.

*Scope*
- **In scope:** a browser-based website, one region, demo scale.
- **Out of scope:** user login, an admin page, a mobile app, verifying that incidents are real, blurring faces and license plates.

### 5. Timeline & Milestones
| Period | Work | Output |
| --- | --- | --- |
| Weeks 1–8 (14/09 – 06/11/2026) | Learn AWS fundamentals and complete FCJ labs | Knowledge of IAM, VPC, EC2, S3, DynamoDB, Lambda, CloudFront, monitoring, IaC, containers |
| Week 9 (09/11 – 13/11/2026) | Analysis, architecture design, data layer, and first Lambdas | Architecture diagram, DynamoDB tables, S3 buckets, 2 Lambdas |
| Week 10 (16/11 – 20/11/2026) | Finish the backend, API Gateway, CloudFront, map frontend | Report submission and viewing working end to end |
| Week 11 (23/11 – 27/11/2026) | EventBridge, WAF, CloudWatch, testing, documentation | Complete system, deployment guide, cost estimate |
| Week 12 (30/11 – 04/12/2026) | Project wrap-up, final report | Completed internship report |

### 6. Budget Estimation
See the details on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=7b25fde59849c2a661d36cfa0a6e7b4e5edd3e83).

![AWS Pricing Calculator estimate](/images/2-Proposal/pricing-calculator.png)

*Monthly demo-scale assumptions*: 1,000 report photos, 100,000 map tile loads, 100,000 API calls.

*Infrastructure Costs (USD/month)*
- AWS WAF: 8.12 (1 web ACL, 2 rules, 1 managed rule group).
- Amazon Location Service, maps: 4.00 (100,000 map tiles).
- Amazon Rekognition: 2.60 (1,000 moderated + 1,000 labeled images).
- Amazon CloudWatch: 0.55 (2 alarms, 0.5 GB of logs).
- Amazon API Gateway: 0.42 (100,000 requests).
- Amazon DynamoDB: 0.30 (on-demand, 1 GB).
- AWS Lambda: 0.19 (104,000 invocations, 256 MB).
- Amazon S3: 0.05 (1 GB).
- Amazon Location Service, ReverseGeocode: about 4 (1,000 calls, added by hand because the Calculator shows 0).

*Total*: about **20 USD/month** at demo scale, not including CloudFront, SNS, and EventBridge Scheduler (all very small at this scale). At small scale (10,000 photos, 1 million API calls), a rough estimate is 120–130 USD/month.

*Keeping costs low*
- Shrink photos to at most 1600 px on the long side, with a 3 MB limit.
- Only call `DetectLabels` after a photo passes the inappropriate-content check.
- DynamoDB on-demand, TTL, S3 lifecycle rules, 14-day log retention.
- Remove WAF and all resources when the demo ends.

### 7. Risk Assessment
*Risk Matrix*
| Risk | Impact | Likelihood |
| --- | --- | --- |
| Photo spam driving up costs | High | Medium |
| Wrong moderation: bad photos slip through or real ones are rejected | High | High |
| Vote manipulation by switching IPs | Medium | Medium |
| Photos showing faces or license plates | High | Medium |
| Map API key misused | Medium | Low |
| Moderation Lambda failing repeatedly | Medium | Low |

*Mitigation Strategies*
- Spam: WAF per-IP limits, API Gateway throttling, photo size limit, AWS Budgets alerts.
- Moderation: label lists and confidence thresholds are configurable through environment variables; the moderator can approve photos manually.
- Voting: accepted for the demo, with Amazon Cognito login as the next step.
- Privacy: EXIF is stripped before upload and photos are deleted after 10 days.
- API key: Maps permissions only, restricted to the site's domain, with an expiry date.
- Processing errors: a CloudWatch alarm emails the team when the moderation Lambda fails.

*Contingency Plans*
- If Rekognition rejects too many real photos, the moderator changes the status directly in DynamoDB.
- If costs spike, disable the CloudFront distribution and remove resources using the prepared cleanup procedure.

### 8. Expected Outcomes
*Technical Improvements*
- A working website with the full flow: report, moderate, display, vote, expire.
- No servers to manage; every private component is only reachable through CloudFront.
- A deployment guide and cleanup procedure complete enough for others to rebuild the system.

*Long-term Value*
- A base for further work: Cognito login, a moderation page, per-incident-type photo filters, a dead-letter queue, and infrastructure as code (CDK or CloudFormation).
- The same design can be reused for other community reporting problems, such as litter, broken street lights, or fallen trees.
