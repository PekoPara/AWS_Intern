---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Complete automatic incident expiry.
* Protect the system from spam and monitor errors.
* Test the whole system and fix bugs.
* Write documentation, the cost estimate, and the resource teardown procedure.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Create an EventBridge Scheduler schedule that runs `map-cleanup` every 15 minutes <br> - Test expiry: edit `expiresAt` in DynamoDB, run the function, confirm the incident becomes EXPIRED | 23/11/2026 | 23/11/2026      | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html> |
| 3   | - Create an AWS WAF web ACL attached to CloudFront: <br>&emsp; + Core rule set managed rule <br>&emsp; + Rate limit of 500 requests / 5 minutes per IP <br>&emsp; + Stricter limit (20 requests / 5 minutes) for `/api/reports` | 24/11/2026 | 24/11/2026      | <https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based.html> |
| 4   | - CloudWatch: set 14-day retention on the Lambda log groups <br> - Create alarms on `map-moderation` `Errors` and the API's `5XXError`, sent to the SNS topic | 25/11/2026 | 25/11/2026      | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html> |
| 5   | - Test against the checklist: direct S3 and execute-api calls return 403, submitting reports, voting twice, expiry <br> - Fix the issues found: <br>&emsp; + Presigned URL did not sign the content type → added `signableHeaders` <br>&emsp; + The SDK could add a checksum that breaks browser uploads → set `requestChecksumCalculation: 'WHEN_REQUIRED'` <br>&emsp; + A keyboard photo was still approved → added a second step with `DetectLabels`, accepting only roads, vehicles, flooding, fire, or smoke | 26/11/2026 | 26/11/2026      | [Workshop 5.5](../../5-workshop/5.5-testing/) |
| 6   | - Write a step-by-step deployment guide and a troubleshooting table <br> - Finalize the proposal, risk table, and cost estimate <br> - Write an ordered teardown procedure to avoid ongoing costs | 27/11/2026 | 27/11/2026      | <https://calculator.aws/> |

### Week 11 Achievements:

* Incidents expire automatically after 24 hours through EventBridge Scheduler and the cleanup Lambda, so stale data does not distort the map.
* The system is protected by WAF and API Gateway throttling, limiting image spam that would drive up costs.
* Logging and email error alerts are in place; can use CloudWatch Logs to find the cause when the API returns 403, 500, or 502.
* The main test scenarios pass and the bugs above were fixed. One case is still open: a photo with a car is approved when "Flooding" is selected, recorded as future work.
* Documentation is complete enough for others to redeploy the system, along with a cost estimate and cleanup procedure.
* Identified the demo's limits (no login, no face or license-plate blurring, no dead-letter queue yet) and the next improvements.
