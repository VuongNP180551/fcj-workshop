---
title: "Worklog Week 5"
date: 2025-10-06
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Work with AWS Security Hub and analyze security findings.
* Configure and operate VPC, EC2, and Lambda using Web-hooks and resource Tagging.
* Create and manage IAM Users, Policies, Roles, and practice using Switch Role across regions.
* Experiment with permission boundaries and access limitations for IAM users.
* Use CloudTrail, Athena, and S3 encryption for monitoring and data analysis.
* Deploy and manage EC2 instances, S3 buckets, IAM roles, and access keys.

### Tasks to be completed this week:
| Day | Task | Start Date | End Date | Reference |
| --- | ---- | ---------- | -------- | --------- |
| Mon | - Activate AWS Security Hub (Module 05-Lab18-02) <br> - Review scoring for each control (Module 05-Lab18-03) <br> - Remove Security Hub configurations (Module 05-Lab18-04) | 06/10/2025 | 06/10/2025 | <https://000018.awsstudygroup.com/> |
| Tue | - Build VPC, Security Group, and EC2 (Module 05-Lab22-2.1 to 2.3) <br> - Set up Slack Incoming Web-hooks (Module 05-Lab22-2.4) <br> - Tag compute resources (Module 05-Lab22-3) <br> - Assign Role to Lambda (Module 05-Lab22-4) <br> - Configure Stop/Start automation & verify logs (Module 05-Lab22-5.1 to 6) <br> - Remove test environment (Module 05-Lab22-7) | 07/10/2025 | 07/10/2025 | <https://000022.awsstudygroup.com/> |
| Wed | - Apply and manage Tags on EC2 & related AWS services (Module 05-Lab27-2.1.1 to 2.2) <br> - Build Resource Group (Module 05-Lab27-3) <br> - Clean up Tag-based resources (Module 05-Lab27-4) | 08/10/2025 | 08/10/2025 | <https://000027.awsstudygroup.com/> |
| Thu | - Add IAM Users, Policies, and Roles (Module 05-Lab28-2.1 to 4) <br> - Use Switch Role and test multi-region EC2 access (Module 05-Lab28-5.1 to 5.2.5) <br> - Remove IAM configurations (Module 05-Lab28-6) | 09/10/2025 | 09/10/2025 | <https://000028.awsstudygroup.com/> |
| Fri | - Create restricted IAM User with limited permissions & test boundaries (Module 05-Lab30-3 to 5) <br> - Cleanup environment (Module 05-Lab30-6) | 10/10/2025 | 10/10/2025 | <https://000030.awsstudygroup.com/> |
| Sat | - Build IAM Policy, Role, Group, User, configure KMS, S3, CloudTrail, Athena, and work with encrypted data (Module 05-Lab33-2.1 to 6) <br> - Remove KMS & related resources (Module 05-Lab33-7) | 11/10/2025 | 11/10/2025 | <https://000033.awsstudygroup.com/> |
| Sun | - Manage IAM Groups, Users, Admin Roles, Switch Role, and apply time/IP restrictions (Module 05-Lab44) <br> - Deploy EC2, S3, and IAM Role/Key, then clean up (Module 05-Lab48) | 12/10/2025 | 12/10/2025 | <https://000044.awsstudygroup.com/> <br> <https://000048.awsstudygroup.com/> |

### Week 5 Results:

* **AWS Security Hub:**
  * Successfully enabled Security Hub, analyzed controls, and removed all test findings.

* **VPC, EC2 & Lambda:**
  * Created a complete environment using VPC, EC2, and Lambda.
  * Integrated Slack Web-hooks for event notifications.
  * Used Tags and Resource Groups for easier resource management.

* **IAM Management:**
  * Built IAM Users, Groups, Policies, and Roles.
  * Practiced Switch Role between multiple regions.
  * Implemented restricted users with IP and time-based access rules.

* **CloudTrail, Athena & S3:**
  * Activated S3 bucket with encryption, enabled CloudTrail logging, and queried logs using Athena.

* **Resource Management:**
  * Ensured all resources were fully removed after testing to avoid charges.

* **Self-evaluation:**
  * Improved understanding of AWS security, IAM permissions, and automation workflows.
  * Gained confidence in handling access controls, auditing tools, and serverless integrations.
