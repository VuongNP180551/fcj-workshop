---
title: "AWS Cloud Mastery Series #3: Well-Architected Security Pillar – Summary Report"
date: 2025-11-29
weight: 3
chapter: false
pre: "<b> 3. </b>"
---



## Tổng quan sự kiện
- **Sự kiện:** AWS Cloud Mastery Series #3 – Security Pillar
- **Người tổ chức:** Kha Van
- **Địa điểm:** AWS Vietnam Office, Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh

## Nội dung chính
- **Opening & Security Foundation**
    - Vai trò của Security Pillar trong AWS Well-Architected Framework
    - Nguyên tắc cốt lõi: Least Privilege, Zero Trust, Defense in Depth
    - Shared Responsibility Model
    - Các mối đe dọa hàng đầu trong môi trường cloud tại Việt Nam

- **Pillar 1 – Identity & Access Management (IAM)**
    - Modern IAM Architecture: Users, Roles, Policies – tránh long-term credentials
    - IAM Identity Center: SSO, permission sets
    - SCP & permission boundaries cho multi-account
    - MFA, credential rotation, Access Analyzer
    - Mini Demo: validate IAM policy và simulate access

- **Pillar 2 – Detection**
    - Continuous Monitoring: CloudTrail (org-level), GuardDuty, Security Hub
    - Logging tại mọi tầng: VPC Flow Logs, ALB/S3 logs
    - Alerting & automation với EventBridge
    - Detection-as-Code: infrastructure + rules

- **Pillar 3 – Infrastructure Protection**
    - Network & Workload Security
    - VPC segmentation, private vs public placement
    - Security Groups vs NACLs: mô hình áp dụng
    - WAF, Shield, Network Firewall
    - Workload protection: EC2, ECS/EKS security basics

- **Pillar 4 – Data Protection**
    - Encryption, Keys & Secrets
    - KMS: key policies, grants, rotation
    - Encryption at-rest & in-transit: S3, EBS, RDS, DynamoDB
    - Secrets Manager & Parameter Store – patterns rotation
    - Data classification & access guardrails

- **Pillar 5 – Incident Response (IR)**
    - IR lifecycle theo AWS
    - Playbook ví dụ: compromised IAM key, S3 public exposure, EC2 malware detection
    - Snapshot, isolation, evidence collection
    - Auto-response bằng Lambda/Step Functions



## Takeaways chính
- **Nhận thức Security:** Hiểu các nguyên tắc cốt lõi, shared responsibility và top threats trên cloud.
- **IAM hiện đại:** Quản lý user, role, policy, SSO, MFA, rotation, access analyzer.
- **Giám sát & detection:** CloudTrail, GuardDuty, Security Hub, logging đa tầng, automation với EventBridge.
- **Bảo vệ hạ tầng:** VPC segmentation, Security Groups/NACLs, WAF/Shield, cơ bản bảo mật EC2/ECS/EKS.
- **Bảo vệ dữ liệu:** Encryption at-rest & in-transit, KMS, Secrets Manager, Parameter Store, data classification.
- **Incident Response:** Playbook, auto-response, snapshot, isolation, evidence collection.
- **Định hướng học tập:** Roadmap AWS Security Specialty, SA Pro; áp dụng best practices cho môi trường doanh nghiệp Việt Nam.
