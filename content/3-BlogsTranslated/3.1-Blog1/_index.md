---
title: "Choosing the Right Execution Option for Your SaaS Product in AWS Marketplace"
date: 2025-03-28
weight: 1
chapter: false
---

# Choosing the Right Execution Option for Your SaaS Product in AWS Marketplace
**Author:**  
Pawan Kumar, Technical Account Manager at Amazon Web Services

**Translated by:** [Nguyen Phuc Vuong]

**Date:** March 28, 2025

AWS Marketplace sellers, independent software vendors (ISVs), and consulting partners (CPs) need to provide execution options when launching Software-as-a-Service (SaaS) products in AWS Marketplace. Choosing the right execution option is critical. It affects how customers access your product and can significantly impact their experience. Let's explore the available execution options to help you make an informed choice for your SaaS offering.

## Prerequisites

Before selecting an execution option, you must be registered as an AWS Marketplace seller. For more information, see [Register as an AWS Marketplace Seller](#) in the AWS Marketplace Seller Guide.

## Execution Options

AWS Marketplace allows you to choose from two execution options when listing a SaaS product. The execution option determines the experience your customers have after subscribing to your product in AWS Marketplace.

### Default Execution URL
This option allows you to design and manage the entire onboarding experience. It works well for SaaS products that do not require additional resources in the customer's AWS account. Key details include:

- Customers are redirected to your product registration website after subscribing.
- You, as the seller, control the entire registration experience and provide steps for customers to access the product.

### SaaS Quick Launch
This option works well if your SaaS product requires AWS resources deployed in the customer's account. For example, sellers deploying AWS Identity and Access Management roles, databases, or agents in the customer's AWS account can simplify the onboarding experience. Key details include:

- SaaS Quick Launch uses AWS CloudFormation stack integration to deploy resources with minimal context switching for customers.
- Deployment secrets can be stored in the customer's AWS Secrets Manager and used by AWS CloudFormation during deployment, avoiding the need for customers to copy and paste deployment parameters.
- It provides step-by-step guidance including integrated entitlement verification to ensure customers have the necessary AWS credentials.
- Products using SaaS Quick Launch display a Quick Launch badge in their description.

For more information, see [Enable SaaS Quick Launch](#).

## Conclusion and Next Steps

This post discussed the two available execution options for SaaS products in AWS Marketplace. After selecting the execution option that fits your requirements, you can proceed with listing your SaaS product in AWS Marketplace. The following resources may be helpful:

- [Hands-on: Create a SaaS Listing](#)
- [Hands-on: Integrate Your SaaS](#)
- [Hands-on: Enable SaaS Quick Launch](#)
- [Verify Your SaaS Listing in AWS Marketplace](#)
- [Update Product Visibility](#)

## About the Author

Pawan Kumar is a Technical Account Manager at Amazon Web Services, specializing in AWS Marketplace solutions and serverless architectures. He develops innovative strategies to address complex customer challenges and promotes cloud adoption across industries. Outside of work, Pawan enjoys playing cricket and following international tournaments.

**TAGS:** AWS Marketplace, Best Practices, Foundational (100), SaaS, Software
