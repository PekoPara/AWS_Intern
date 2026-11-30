---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Develop practical AWS networking skills.
* Understand content delivery using Amazon CloudFront.
* Explore highly available application architectures.
* Practice connecting multiple VPC environments.
* Monitor network traffic using VPC Flow Logs.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - **Lab 92: AWS Networking and Content Delivery** <br>&emsp; + VPC components deep dive <br>&emsp; + Route 53 DNS endpoints and internal hosted zones <br>&emsp; + VPC Endpoints for AWS services and VPC Endpoint Services <br>&emsp; + Clean up resources | 19/10/2026 | 19/10/2026      | <https://000092.awsfcaj.com/> |
| 3   | - **Lab 94: CloudFront with S3 Bucket Origin** <br>&emsp; + Create an S3 bucket, upload index.html <br>&emsp; + Configure Amazon CloudFront to serve static content from S3 <br>&emsp; + Clean up resources | 20/10/2026 | 20/10/2026      | <https://000094.awsfcaj.com/> |
| 4   | - Learn highly available architectures: <br>&emsp; + The Reliability pillar of the AWS Well-Architected Framework <br>&emsp; + Deploying across multiple Availability Zones <br>&emsp; + Application Load Balancer with an Auto Scaling Group <br>&emsp; + RDS Multi-AZ | 21/10/2026 | 21/10/2026      | <https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html> |
| 5   | - **Lab 19: VPC Peering** <br>&emsp; + Update the Network ACL, create a Peering Connection <br>&emsp; + Update route tables, configure cross-peer DNS <br> - **Lab 20: AWS Transit Gateway** <br>&emsp; + Create a Transit Gateway connecting 4 VPCs <br>&emsp; + Create Transit Gateway route tables and add routes to the VPC route tables <br>&emsp; + Clean up resources | 22/10/2026 | 22/10/2026      | <https://000019.awsfcaj.com/> <br> <https://000020.awsfcaj.com/> |
| 6   | - **Lab 74: Monitoring Network Infrastructure with VPC Flow Logs** <br>&emsp; + Create and enable VPC Flow Logs, send them to CloudWatch Logs <br>&emsp; + Read and analyze ACCEPT / REJECT records <br>&emsp; + Clean up resources | 23/10/2026 | 23/10/2026      | <https://000074.awsfcaj.com/> |

### Week 6 Achievements:

* Gained a deeper understanding of VPC components; can use VPC Endpoints to reach AWS services without going over the Internet, and Route 53 internal hosted zones for private DNS.
* Hosted a static website on S3 and served it through CloudFront; understood how CloudFront caches content at edge locations to cut latency.
* Know the main high-availability design principles: multiple AZs, load balancing and Auto Scaling, Multi-AZ databases.
* Connected VPCs with both VPC Peering and Transit Gateway; understood that Peering suits a few VPCs while Transit Gateway suits many interconnected VPCs.
* Enabled and read VPC Flow Logs to see accepted and rejected traffic, useful for troubleshooting network issues.
