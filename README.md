# AWS IAM – Identity and Access Management

## Project Overview

This project demonstrates hands-on implementation of AWS Identity and Access Management (IAM). It covers creating IAM users, groups, and roles, assigning permissions using AWS managed policies, and securing the AWS root account with Multi-Factor Authentication (MFA).

## Tasks Completed

### 1. IAM User Creation
- Created an IAM user named `dev-s3-reader`.
- Enabled AWS Management Console access.

### 2. IAM Group and Permissions
- Created an IAM group named `s3-read-only`.
- Attached the `AmazonS3ReadOnlyAccess` policy.
- Added the `dev-s3-reader` user to the group.

### 3. IAM Role Creation
- Created an IAM role named `ec2-s3-readonly-role`.
- Configured EC2 as the trusted entity.
- Attached the `AmazonS3ReadOnlyAccess` policy.

### 4. Root Account Security
- Enabled Multi-Factor Authentication (MFA) on the AWS root account.
- Configured a virtual MFA device using an authenticator app.

## Screenshots

### IAM User
![IAM User](screenshots/01-iam-user.png)

### IAM Group and Policy
![IAM Group and Policy](screenshots/02-iam-group-and-policy.png)

### EC2 IAM Role and Permissions
![EC2 IAM Role and Permissions](screenshots/03-iam-role-and-permission.png)

### Root Account MFA
![Root Account MFA](screenshots/04-root-mfa.png)

## AWS Services and Concepts Used

- AWS Identity and Access Management (IAM)
- IAM Users and Groups
- IAM Roles and Policies
- Amazon EC2
- Amazon S3
- Multi-Factor Authentication (MFA)

## Key Learnings

- Learned to create and manage IAM users, groups, and roles.
- Practised assigning permissions using AWS managed policies.
- Understood how IAM roles provide permissions to EC2 instances.
- Learned how MFA improves AWS account security.
- Gained practical experience with AWS access management.

## Project Status

Completed – Hands-on AWS IAM practical exercise.
