---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand Docker and containerization.
* Practice container orchestration using Amazon ECS.
* Explore serverless container deployment.
* Learn Infrastructure as Code using AWS CDK.
* Develop foundational CI/CD skills.

### Tasks this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - **Lab 15: Deploying an Application on Docker** <br>&emsp; + Run the app locally <br>&emsp; + Launch an RDS instance, configure EC2 <br>&emsp; + Deploy with a Docker image and with Docker Compose <br>&emsp; + Push the image to a registry <br>&emsp; + Clean up resources | 02/11/2026 | 02/11/2026      | <https://000015.awsfcaj.com/> |
| 3   | - **Lab 16: Deploying Applications on Amazon ECS** <br>&emsp; + Register a namespace in AWS Cloud Map <br>&emsp; + Create an ECS Cluster and Task Definition <br>&emsp; + Configure an Application Load Balancer, create an ECS Service <br>&emsp; + Test the result and clean up resources | 03/11/2026 | 03/11/2026      | <https://000016.awsfcaj.com/> |
| 4   | - **Lab 67: Monolith to Microservices with Docker, ECS, and AWS Fargate** <br>&emsp; + Containerize a monolithic application <br>&emsp; + Deploy the container with AWS Fargate (no servers to manage) <br>&emsp; + Configure the ALB and ECS Service <br>&emsp; + Split into microservices running on Fargate <br>&emsp; + Clean up resources | 04/11/2026 | 04/11/2026      | <https://000067.awsfcaj.com/> |
| 5   | - **Lab 38: AWS CDK Basics** <br>&emsp; + Learn CDK and how it relates to CloudFormation <br>&emsp; + Create and deploy a CDK template <br>&emsp; + Update the CDK template <br>&emsp; + Clean up resources | 05/11/2026 | 05/11/2026      | <https://000038.awsfcaj.com/> |
| 6   | - **Lab 17: CI/CD for Applications on Amazon ECS** <br>&emsp; + Build CI/CD pipelines with GitLab, GitHub Actions, and AWS CodeBuild <br>&emsp; + Monitor the app with Container Insights (CloudWatch) <br>&emsp; + Route logs with FireLens <br>&emsp; + Clean up resources | 06/11/2026 | 06/11/2026      | <https://000017.awsfcaj.com/> |

### Week 8 Achievements:

* Understood what containers are and how they compare to virtual machines; packaged and ran an app with Docker and Docker Compose and pushed the image to a registry.
* Deployed an application on Amazon ECS: cluster, task definition, service, load balancer, and service discovery with Cloud Map.
* Ran containers on AWS Fargate without managing EC2, and split a monolithic application into microservices.
* Wrote infrastructure as code with AWS CDK and understood that CDK generates CloudFormation templates under the hood.
* Built a CI/CD pipeline that automatically builds and deploys to ECS, with monitoring through Container Insights and log collection through FireLens.
