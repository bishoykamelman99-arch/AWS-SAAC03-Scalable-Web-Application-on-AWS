# Scalable Web Application on AWS

A highly available, scalable, and secure web application architecture built using Amazon Web Services.

## Project Overview

This project demonstrates how to deploy a scalable web application on AWS using Amazon EC2, Application Load Balancer, Auto Scaling, Amazon RDS, and Amazon CloudFront.

The architecture is designed to provide high availability across multiple Availability Zones, automatic scaling, secure network segmentation, and centralized monitoring.

## Architecture

![AWS Architecture Diagram](architecture/aws-architecture.png)

## AWS Services

| Category | AWS Services |
|---|---|
| Networking | Amazon VPC, Subnets, Route Tables, NAT Gateway |
| Compute | Amazon EC2, Launch Template, Auto Scaling |
| Load Balancing | Application Load Balancer |
| Database | Amazon RDS Multi-AZ |
| Content Delivery | Amazon CloudFront, Amazon S3 |
| Security | AWS WAF, Security Groups, Network ACLs, IAM |
| DNS | Amazon Route 53 |
| Management | AWS Systems Manager |
| Monitoring | Amazon CloudWatch, Amazon SNS |

## Architecture Design

- A custom VPC spanning two Availability Zones.
- Public subnets hosting the Application Load Balancer.
- Private application subnets hosting EC2 instances managed by an Auto Scaling Group.
- Private database subnets hosting an Amazon RDS Multi-AZ database.
- NAT Gateways providing outbound internet access for private resources.
- CloudFront distributing application content and caching static assets from S3.
- AWS WAF protecting the application against common web exploits.
- Systems Manager Session Manager providing secure instance access without a bastion host.
- CloudWatch and SNS providing monitoring and notifications.

## Repository Structure

```text
.
├── architecture/
├── deployment/
├── source/
├── screenshots/
├── testing/
├── README.md
├── LICENSE
└── NOTICE
```

## Deployment Guide

The implementation is divided into the following phases:

1. Network infrastructure and VPC configuration.
2. Amazon RDS database deployment.
3. Application deployment on EC2.
4. Application Load Balancer and Auto Scaling configuration.
5. CloudFront and Route 53 configuration.
6. Security configuration using AWS WAF, IAM, and security groups.
7. Monitoring and alerting using CloudWatch and SNS.

Detailed deployment instructions will be documented in the `deployment/` directory.

## Testing

The project will include tests for:

- Application availability through the load balancer.
- Auto Scaling behavior.
- Load balancer health checks.
- Multi-AZ database availability.
- CloudFront content delivery.
- AWS WAF protection.
- CloudWatch alarms and notifications.

## Project Status

**In Progress** — Architecture and documentation are being prepared. AWS deployment and testing will be documented as they are completed.

## Learning Objectives

- Design highly available AWS architectures.
- Implement secure VPC network segmentation.
- Configure EC2 Auto Scaling.
- Deploy Multi-AZ Amazon RDS.
- Secure applications using AWS WAF.
- Monitor AWS infrastructure using CloudWatch.
- Apply AWS security and operational best practices.
