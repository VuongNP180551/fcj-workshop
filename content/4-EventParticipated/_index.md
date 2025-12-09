---
title: "AWS Cloud Mastery Series #3: Well-Architected Security Pillar – Summary Report"
date: 2025-11-29
weight: 3
chapter: false
pre: "<b> 3. </b>"
---


## Event Overview
- **Event:** AWS Cloud Mastery Series #3 – Security Pillar
- **Organizer:** Kha Van
- **Location:** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City

## Key Highlights
- **Opening & Security Foundation**
    - Role of Security Pillar in AWS Well-Architected Framework
    - Core principles: Least Privilege, Zero Trust, Defense in Depth
    - Shared Responsibility Model
    - Top cloud threats in Vietnam

- **Pillar 1 – Identity & Access Management (IAM)**
    - Modern IAM Architecture: Users, Roles, Policies – avoid long-term credentials
    - IAM Identity Center: SSO, permission sets
    - SCP & permission boundaries for multi-account setups
    - MFA, credential rotation, Access Analyzer
    - Mini Demo: validate IAM policy and simulate access

- **Pillar 2 – Detection**
    - Continuous Monitoring: CloudTrail (org-level), GuardDuty, Security Hub
    - Logging at all layers: VPC Flow Logs, ALB/S3 logs
    - Alerting & automation with EventBridge
    - Detection-as-Code: infrastructure + rules

- **Pillar 3 – Infrastructure Protection**
    - Network & Workload Security
    - VPC segmentation, private vs public placement
    - Security Groups vs NACLs: recommended models
    - WAF, Shield, Network Firewall
    - Workload protection: EC2, ECS/EKS security basics

- **Pillar 4 – Data Protection**
    - Encryption, Keys & Secrets
    - KMS: key policies, grants, rotation
    - Encryption at-rest & in-transit: S3, EBS, RDS, DynamoDB
    - Secrets Manager & Parameter Store – rotation patterns
    - Data classification & access guardrails

- **Pillar 5 – Incident Response (IR)**
    - IR lifecycle following AWS guidelines
    - Playbook examples: compromised IAM key, S3 public exposure, EC2 malware detection
    - Snapshot, isolation, evidence collection
    - Auto-response via Lambda / Step Functions

- **Wrap-Up & Q&A**
    - Summary of the 5 pillars
    - Common pitfalls & real-world enterprise experiences in Vietnam
    - Security learning roadmap: Security Specialty, SA Pro

## Takeaways
- **Security Awareness:** Understand core principles, shared responsibility, and top cloud threats.
- **Modern IAM:** Manage users, roles, policies, SSO, MFA, rotation, and access analysis.
- **Detection & Monitoring:** CloudTrail, GuardDuty, Security Hub, multi-layer logging, EventBridge automation.
- **Infrastructure Protection:** VPC segmentation, Security Groups/NACLs, WAF/Shield, EC2/ECS/EKS security basics.
- **Data Protection:** Encryption at-rest & in-transit, KMS, Secrets Manager, Parameter Store, data classification.
- **Incident Response:** Playbooks, auto-response, snapshots, isolation, evidence collection.
- **Learning Path:** Follow AWS Security Specialty & SA Pro roadmap; apply best practices to real-world environments.
