---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# GUARDDUTY VS. DETECTIVE: WHAT'S THE DIFFERENCE?

**Original post:** [published in the AWS Study Group VN group](https://www.facebook.com/share/p/19uLqWrtN4/) (in Vietnamese)

These two services are often confused because both belong to AWS's threat detection and investigation area, but they do different jobs: one detects, the other investigates.

### 1. Amazon GuardDuty: the gatekeeper

Amazon GuardDuty is a continuous threat detection service. It watches your AWS environment and raises an alarm when it sees suspicious behavior.

* Analyzes CloudTrail, VPC Flow Logs, DNS logs, and other sources.
* Uses threat intelligence and machine learning to spot anomalies.
* Produces findings (alerts) with a severity level.
* Works as soon as it is enabled, with no agents to install and no architecture changes.

**Example:** GuardDuty reports that an EC2 instance is talking to an IP address on a known-malicious list, or that an access key is being used from an unusual country.

### 2. Amazon Detective: the investigator

Amazon Detective takes that alert and helps you dig deeper to understand the whole story.

* Automatically links data from CloudTrail, VPC Flow Logs, and GuardDuty findings.
* Builds graphs of the relationships between accounts, IPs, and resources over time.
* Helps determine the scope of impact and the root cause.

**Example:** After a GuardDuty alert, you open Detective to see which APIs that access key called, from which IPs, and which other resources it touched.

### 3. Quick comparison

| | Amazon GuardDuty | Amazon Detective |
| --- | --- | --- |
| Role | Threat detection | Investigation and root-cause analysis |
| Question it answers | "Is anything suspicious going on?" | "What is it, where did it start, how far did it spread?" |
| Output | Findings (alerts) | Graphs and activity timelines |
| When it is used | Continuously, 24/7 | After an alert or suspicion |

### 4. How they fit together

Detective does not replace GuardDuty; it comes after it. A typical workflow:

1. GuardDuty detects unusual behavior and creates a finding.
2. You open the finding and pivot to Detective to see the context.
3. Based on the investigation, you respond to the incident (revoke the key, isolate the instance...).

{{% notice note %}}
Detective needs GuardDuty to be enabled, because it uses GuardDuty findings as one of its data sources. According to the AWS documentation, an account should have GuardDuty enabled for some time before enabling Detective.
{{% /notice %}}

### 5. Key takeaway

* **GuardDuty** detects: "Something is wrong!"
* **Detective** investigates: "How is it wrong, and why?"

Think of a security camera and a detective: the camera spots the intruder, and the detective reviews the footage to find out who they are and what they did.
