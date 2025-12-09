---
title: "Worklog Week 8"
date: 2025-10-27
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---


### Week 8 Learning Goals:

* Gain a clear understanding of the system architecture requirements.
* Strengthen skills in draw.io for creating technical diagrams.
* Deepen knowledge of how AWS services interact: Networking, Compute, Databases, CI/CD, Monitoring.
* Finish the **Network Architecture Diagram** and send it to mentors for review.

### Tasks Completed During the Week:

| Day | Task | Start Date | Completion Date | Reference |
| --- | ----- | ------------ | ---------------- | ---------- |
| 2 | - Collect architecture specifications from mentors <br> - Identify the components to include (VPC, subnets, routing, frontend, backend, DB, CI/CD…) | 2025-10-27 | 2025-10-27 | FCJ Internal |
| 3 | - Begin drafting the network diagram on draw.io <br> - Add VPC, subnets, IGW <br> - Integrate Route 53, CloudFront, S3 frontend bucket | 2025-10-28 | 2025-10-28 | AWS Docs |
| 4 | - Add API Gateway, EC2 instances, Security Groups <br> - Configure RDS inside private subnet <br> - Illustrate request flow: FE → CloudFront → API → EC2 → RDS | 2025-10-29 | 2025-10-29 | AWS Architecture Icons |
| 5 | - Add CI/CD pipeline (CodePipeline, CodeBuild, CloudFormation) <br> - Implement Cognito/Auth and finalize the security layer | 2025-10-30 | 2025-10-30 | aws.amazon.com |
| 6 | - Refine diagram layout, adjust colors/spacing <br> - Add flow numbering <br> - Export final version and send for mentor review | 2025-10-31 | 2025-10-31 | FCJ Internal |
| 7 | - Receive feedback from mentors: update subnet structure, API routing, security layers <br> - Apply requested changes | 2025-11-01 | 2025-11-01 | Discussion |
| Sun | - Summarize lessons learned from the architecture design process <br> - Complete weekly Worklog | 2025-11-02 | 2025-11-02 | |

### Week 8 Key Outcomes:

* Successfully created a complete **AWS Network Architecture Diagram** including:
  * Route 53, CloudFront, S3 bucket for frontend.
  * API Gateway → EC2 backend.
  * NAT Gateway & Internet Gateway setup.
  * RDS deployed in private subnet.
  * CI/CD components: CodePipeline, CodeBuild, CloudFormation.
  * Monitoring & security using CloudWatch, CloudTrail, IAM, Secrets Manager, SNS.

* Strengthened understanding of service interactions:
  * Frontend and backend request flow.
  * Separation of public and private layers in the network.
  * Secure outbound access via NAT Gateway.
  * Data flow chain: API Gateway → EC2 → RDS.

* Improved skills in designing AWS-standard architecture diagrams:
  * Correct use of AWS icons and service grouping.
  * Layered structure with ordered flow steps.

* Completed and submitted the final diagram for evaluation.
