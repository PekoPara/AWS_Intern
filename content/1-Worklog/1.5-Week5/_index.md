---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Understand automatic scaling and application availability.
* Monitor AWS infrastructure using Amazon CloudWatch.
* Explore DNS management with Amazon Route 53.
* Practice NoSQL database operations.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - **Lab 06: Deploying the FCAJ Management App with an Auto Scaling Group** <br>&emsp; + Create a Launch Template <br>&emsp; + Set up and test an Application Load Balancer <br>&emsp; + Create an Auto Scaling Group across multiple Availability Zones and test scaling <br>&emsp; + Clean up resources | 12/10/2026 | 12/10/2026      | <https://000006.awsfcaj.com/> |
| 3   | - **Lab 08: Amazon CloudWatch** (part 1) <br>&emsp; + Prepare 3 EC2 instances running a sample workload and the CloudWatch agent <br>&emsp; + CloudWatch Metrics: search expressions, math expressions, dynamic labels | 13/10/2026 | 13/10/2026      | <https://000008.awsfcaj.com/> |
| 4   | - **Lab 08: Amazon CloudWatch** (part 2) <br>&emsp; + CloudWatch Logs, Logs Insights queries, metric filters from error lines <br>&emsp; + CloudWatch Alarms with email via Amazon SNS <br>&emsp; + CloudWatch Dashboards <br>&emsp; + Clean up resources | 14/10/2026 | 14/10/2026      | <https://000008.awsfcaj.com/> |
| 5   | - **Lab 10: Hybrid DNS with Route 53 Resolver** <br>&emsp; + Connect to the RDGW (Remote Desktop Gateway) <br>&emsp; + Deploy Microsoft AD to simulate on-premises DNS <br>&emsp; + Configure Route 53 Resolver (inbound/outbound endpoints, forwarding rules) <br>&emsp; + Clean up resources | 15/10/2026 | 15/10/2026      | <https://000010.awsfcaj.com/> |
| 6   | - **Lab 60: Working with Amazon DynamoDB** <br>&emsp; + Learn tables, partition keys and sort keys <br>&emsp; + Use the AWS SDK for Python (boto3) to create a table and create, read, update, delete items <br>&emsp; + Clean up resources | 16/10/2026 | 16/10/2026      | <https://000060.awsfcaj.com/> |

### Week 5 Achievements:

* Deployed an application with a Launch Template, an Application Load Balancer, and an Auto Scaling Group; understood how they work together so the app scales with load and keeps running if an Availability Zone fails.
* Used Amazon CloudWatch to monitor infrastructure:
  * Viewed and combined metrics with search and math expressions.
  * Read logs, queried them with Logs Insights, and turned error lines into a metric.
  * Created an alarm that emails through SNS when errors spike.
  * Put the charts together on a dashboard.
* Understood Route 53 and Route 53 Resolver, and built a hybrid DNS setup that resolves names between an on-premises environment (Microsoft AD) and AWS.
* Performed basic DynamoDB operations from Python (boto3).
