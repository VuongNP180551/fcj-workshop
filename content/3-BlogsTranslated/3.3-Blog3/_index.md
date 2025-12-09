---
title: "Containers: Building Multi-Architecture Containers with GitHub Actions on AWS"
date: 2025-12-09
weight: 1
chapter: false
pre: "<b> AWS Developer Tools Blog </b>"
---

## Containers: Building Multi-Architecture Containers with GitHub Actions on AWS
**Translated by:** [Nguyen Phuc Vuong]


This blog is written by Zakiya Randall, Technical Account Manager, co-authored with Muru Bhaskaran, Senior Solutions Architect.

## Introduction

As the computing landscape continues to evolve, there is increasing emphasis on supporting diverse computing architectures. This shift is driven by the need for flexibility, efficiency, and performance optimization across different hardware platforms. As a result, building container images compatible with multiple architectures (multi-architecture) is becoming increasingly important for developers and organizations.

AWS CodeBuild is a fully managed CI service and now supports managed GitHub Actions runners, allowing users to configure their CodeBuild projects to receive events from GitHub Actions workflows. This post presents a solution using GitHub, GitHub Actions workflows, and CodeBuild to build native container images for both x86 and AWS Graviton-based computing. Once completed, the multi-architecture images are pushed to Amazon Elastic Container Registry (Amazon ECR).

## Solution Overview

Architecture overview:

- Committing a change to the GitHub repository triggers the workflow.
- CodeBuild runners for both architectures start to build the container images.
- Code is checked out from the GitHub repository.
- Credentials are configured to access the AWS account.
- A role is used to log in to Amazon ECR.
- The multi-architecture image is built with image variants for both architectures.

## Prerequisites

To complete this solution, you need:

- An AWS account
- Amazon Command Line Interface (AWS CLI)
- A GitHub repository

## Instructions

### Create GitHub Repository Files

You need a GitHub repository to store the Dockerfile, index.html, and GitHub Actions workflow YAML file. These files should be committed to the root of the repository.

**index.html**: A simple HTML file displaying a message about containers.

**Dockerfile**: Uses the nginx image from public ECR, copies index.html into the container, exposes port 8080, and runs nginx.

### Create Two CodeBuild Projects

Create two CodeBuild projects for x86 and arm64 architectures with the naming convention `<project-name>-x86` and `<project-name>-arm64`. Use OAuth authentication to connect to your GitHub repository and select a suitable environment image for each architecture. CodeBuild will override the Buildspec to use runner setup commands.

### Create Amazon ECR Repository

Create an Amazon ECR repository to store the x86 and arm64 container images using the AWS CLI:


### Create IAM Role and Policy

1. Create a policy with `AllowPushPull` and `AllowLogin` permissions for the ECR repository.
2. Create an Identity Provider with OpenID Connect for GitHub Actions.
3. Create a Web Identity role, attach the policy, specify your GitHub organization, and your repository.

### Configure GitHub Actions Secrets

In your GitHub repository, create secrets:

- `AWS_ROLE_ARN` – ARN of the AWS role created
- `AWS_REGION` – AWS region of your resources

### Prepare GitHub Actions Workflow

Create a YAML file under `.github/workflows` defining the build jobs:

- Use a matrix with `arch: [arm64, x86]`
- `runs-on` references the corresponding CodeBuild project
- Checkout the repository, configure AWS credentials, log in to Amazon ECR
- Extract Docker metadata, build and push Docker images
- Create a multi-architecture manifest from the x86 and arm64 images

### Test the Solution

- Modify the message in `index.html` and commit to the main branch.
- GitHub Actions workflows will trigger, and CodeBuild runners will execute jobs for both architectures.
- Check the build status on GitHub Actions and CodeBuild.
- Check your Amazon ECR repository, and the x86 and arm64 images will be updated.

### Cleanup

To avoid incurring costs:

- Delete the CodeBuild projects:
    * `aws codebuild delete-project --name <project-name>-x86`
    * `aws codebuild delete-project --name <project-name>-arm64`
- Delete the ECR repository:
    * `aws ecr delete-repository --repository-name <repository-name> --force`

## Conclusion

This post demonstrates how to integrate GitHub Actions with AWS CodeBuild to build multi-architecture images and store them in Amazon ECR. The images can be pulled by x86 machines or Amazon EC2 AWS Graviton. CodeBuild provides resources and detailed guidance to deploy runners, helping improve CI/CD pipelines.

For more information about Graviton computing, you can visit the AWS website.
