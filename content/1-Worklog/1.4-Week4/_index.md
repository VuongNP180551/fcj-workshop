---
title: "Worklog Week 4"
date: 2025-09-29
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---


### Week 4 Objectives :

* Practice advanced AWS Backup deployment and configure notification services.
* Perform full VM migration from On-Premises to AWS through AMI creation.
* Strengthen skills in S3, Storage Gateway, and File Share operations.
* Deploy Multi-AZ File Systems using SSD & HDD, monitor system metrics, and manage user access.
* Manage static S3 hosting, CloudFront delivery, versioning, replication, and proper cleanup procedures.

### Work plan for the week:
| Day | Task | Start | End | Resources |
| --- | ----- | ------ | ---- | ---------- |
| Mon | - Create S3 Bucket (Module 04-Lab13-02.1) <br> - Deploy Backup infrastructure (Module 04-Lab13-02.2) <br> - Set up Backup Plan (Module 04-Lab13-03) <br> - Configure Backup notifications (Module 04-Lab13-04) | 29/09/2025 | 29/09/2025 | 000013, 000014 |
| Tue | - Perform data restore test (Module 04-Lab13-05) <br> - Remove all Backup-related resources (Module 04-Lab13-06) | 30/09/2025 | 30/09/2025 | 000013, 000014 |
| Wed | - Work with VMWare Workstation (Module 04-Lab14-01) <br> - Export On-Prem VM (Module 04-Lab14-02.1) <br> - Upload VM to AWS (Module 04-Lab14-02.2) <br> - Import VM into AWS (Module 04-Lab14-02.3) <br> - Launch EC2 Instance using AMI (Module 04-Lab14-02.4) | 01/10/2025 | 01/10/2025 | 000024, 000025 |
| Thu | - Configure S3 Bucket ACL (Module 04-Lab14-03.1) <br> - Export VM from EC2 Instance (Module 04-Lab14-03.2) <br> - Clean up AWS VM resources (Module 04-Lab14-05) | 02/10/2025 | 02/10/2025 | 000024, 000025 |
| Fri | - Set up Storage Gateway (Module 04-Lab24-2.1) <br> - Configure File Shares (Module 04-Lab24-2.2) <br> - Mount File Shares on On-Prem system (Module 04-Lab24-2.3) <br> - Cleanup tasks (Module 04-Lab24-3) | 03/10/2025 | 03/10/2025 | 000024 |
| Sat | - Deploy Multi-AZ SSD & HDD File System (Module 04-Lab25-2.2 & 2.3) <br> - Create File Shares, run performance tests, and monitor system activity (Module 04-Lab25-3–5) <br> - Enable deduplication, shadow copies, manage sessions & quotas, scale throughput & storage (Module 04-Lab25-6–12) | 04/10/2025 | 04/10/2025 | 000024 |
| Sun | - Clean the Multi-AZ environment (Module 04-Lab25-13) <br> - Build S3 website, upload files, configure CloudFront, apply versioning & replication, and finalize cleanup (Module 04-Lab57-2.1–11) | 05/10/2025 | 05/10/2025 | 000057 |

### Week 4 Achievements:

* **Advanced AWS Backup:**
  * Deployed a complete Backup Plan, enabled email notifications, and validated restore capability.
  * Successfully removed all Backup-related components afterward.

* **Virtual Machine & AMI operations:**
  * Completed the process of exporting, uploading, and importing On-Prem VM into AWS.
  * Launched an EC2 instance from AMI and configured S3 ACL permissions.
  * Cleaned up VM images and related resources.

* **Storage Gateway & Multi-AZ File System:**
  * Set up Storage Gateway, created File Shares, and mounted them on On-Prem devices.
  * Built a Multi-AZ File System using SSD/HDD, executed performance tests, and monitored real-time metrics.
  * Enabled advanced management features: deduplication, shadow copies, user control, quotas, and scaling.

* **S3 & CloudFront:**
  * Deployed static S3 website, integrated with CloudFront for global delivery.
  * Practiced versioning, cross-region replication, and resource cleanup.

* **Self-assessment:**
  * Strengthened knowledge of Backup, Storage Gateway, Multi-AZ File Systems, AMI migration, and S3/CloudFront.
  * Maintained good cost-control habits through consistent cleanup processes.
  * Prepared for next week’s modules on IAM, security, and optimization.
