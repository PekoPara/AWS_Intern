---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Develop knowledge of serverless operational automation.
* Understand resource tagging and organization strategies.
* Learn centralized infrastructure management.
* Understand secure remote access using Session Manager.
* Develop foundational Infrastructure as Code skills.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - **Lab 22: Optimizing EC2 Costs with Lambda** <br>&emsp; + Tag EC2 instances <br>&emsp; + Create an IAM Role for Lambda <br>&emsp; + Write a Lambda function that starts/stops instances by tag <br>&emsp; + Test the results and clean up resources | 26/10/2026 | 26/10/2026      | <https://000022.awsfcaj.com/> |
| 3   | - **Lab 27: Managing Resources with Tags and Resource Groups** <br>&emsp; + Tag resources and filter resources by tag <br>&emsp; + Create a tag-based Resource Group <br>&emsp; + Clean up resources | 27/10/2026 | 27/10/2026      | <https://000027.awsfcaj.com/> |
| 4   | - **Lab 31: Managing Patches and Running Commands on Multiple Servers with AWS Systems Manager** <br>&emsp; + Use Patch Manager to patch many instances at once <br>&emsp; + Use Run Command to run commands across instances <br>&emsp; + Clean up resources | 28/10/2026 | 28/10/2026      | <https://000031.awsfcaj.com/> |
| 5   | - **Lab 58: Systems Manager Session Manager** <br>&emsp; + Connect to EC2 in public and private subnets without SSH keys or opening port 22 <br>&emsp; + Manage session logs <br>&emsp; + Port forwarding <br>&emsp; + Clean up resources | 29/10/2026 | 29/10/2026      | <https://000058.awsfcaj.com/> |
| 6   | - **Lab 37: AWS CloudFormation** <br>&emsp; + Write a basic template and create a stack <br>&emsp; + Advanced CloudFormation <br>&emsp; + Clean up resources | 30/10/2026 | 30/10/2026      | <https://000037.awsfcaj.com/> |

### Week 7 Achievements:

* Used Lambda to start/stop EC2 automatically by tag, cutting costs for servers that only need to run a few hours a day.
* Understood the role of tags in organizing, filtering, and tracking the cost of resources; created a Resource Group to manage related resources together.
* Managed many servers from one place with Systems Manager: OS patching with Patch Manager and bulk commands with Run Command.
* Accessed EC2, including instances in private subnets, through Session Manager without opening the SSH port; can store session logs and use port forwarding.
* Wrote CloudFormation templates to create infrastructure as code instead of clicking through the Console.
