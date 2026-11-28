# Scalable Web Application on AWS

A highly available, scalable, and security-focused web application deployed on Amazon EC2 across two Availability Zones. The solution uses an Application Load Balancer, EC2 Auto Scaling, Amazon RDS Multi-AZ, Amazon CloudFront, AWS WAF, and supporting AWS services.

> **Project type:** AWS Solutions Architect Associate (SAA-C03) hands-on project  
> **Deployment approach:** AWS Management Console, supported by application and user-data scripts  
> **Application example:** Python Flask web application  
> **Status:** Architecture and repository scaffold. AWS resources have not yet been deployed.

## Table of contents

- [1. Solution overview](#1-solution-overview)
- [2. Business and technical objectives](#2-business-and-technical-objectives)
- [3. Solution architecture](#3-solution-architecture)
- [4. AWS services](#4-aws-services)
- [5. Network design](#5-network-design)
- [6. Security design](#6-security-design)
- [7. High availability and scalability](#7-high-availability-and-scalability)
- [8. Repository structure](#8-repository-structure)
- [9. Deployment guide](#9-deployment-guide)
- [10. Validation and testing](#10-validation-and-testing)
- [11. Cost considerations](#11-cost-considerations)
- [12. Cleanup](#12-cleanup)
- [13. Project status](#13-project-status)

## 1. Solution overview

This project demonstrates how to design and deploy a production-style web application on AWS. The application runs on EC2 instances in private subnets and is distributed across two Availability Zones for resilience.

Users access the application through Amazon CloudFront. CloudFront serves static assets from a private Amazon S3 bucket and forwards dynamic application requests to an internet-facing Application Load Balancer. The ALB routes requests to healthy EC2 instances managed by an Auto Scaling group.

The application stores relational data in Amazon RDS for MySQL configured for Multi-AZ deployment. AWS WAF protects the CloudFront distribution, while Systems Manager Session Manager provides administrative access without exposing SSH to the internet.

## 2. Business and technical objectives

The solution is designed to meet the following objectives:

- Maintain application availability across two Availability Zones.
- Scale the application tier based on demand.
- Keep application and database instances in private subnets.
- Distribute application requests through an Application Load Balancer.
- Cache static content at edge locations using CloudFront.
- Protect web traffic with AWS WAF managed rule groups.
- Provide secure instance administration through Systems Manager.
- Monitor infrastructure and application health with CloudWatch.
- Send operational notifications through Amazon SNS.

## 3. Solution architecture

### Architecture diagram

The diagram below represents the intended architecture. Replace or supplement it with the final exported draw.io diagram after implementation.

```mermaid
flowchart TB
    U[Users] --> R53[Amazon Route 53]
    R53 --> CF[Amazon CloudFront]
    WAF[AWS WAF] -. protects .-> CF

    CF -->|Dynamic requests| ALB[Application Load Balancer]
    CF -->|Static requests| S3[(Private S3 bucket<br/>Static assets)]

    subgraph VPC["Amazon VPC - 10.0.0.0/16"]
      IGW[Internet Gateway]
      subgraph AZA["Availability Zone A"]
        PUBA[Public subnet<br/>ALB / NAT Gateway]
        APPA[Private application subnet<br/>EC2 instance]
        DBA[Private database subnet]
        NATA[NAT Gateway A]
      end
      subgraph AZB["Availability Zone B"]
        PUBB[Public subnet<br/>ALB / NAT Gateway]
        APPB[Private application subnet<br/>EC2 instance]
        DBB[Private database subnet]
        NATB[NAT Gateway B]
      end
      ALB --> APPA
      ALB --> APPB
      APPA --> RDS[(RDS primary / standby)]
      APPB --> RDS
      APPA --> NATA
      APPB --> NATB
      NATA --> IGW
      NATB --> IGW
    end

    SSM[Systems Manager] -. secure management .-> APPA
    SSM -. secure management .-> APPB
    CW[CloudWatch] -. metrics and alarms .-> APPA
    CW -. metrics and alarms .-> APPB
    CW --> SNS[Amazon SNS notifications]
```

**Traffic flow**

1. Route 53 resolves the application domain to the CloudFront distribution.
2. CloudFront applies the associated AWS WAF web ACL.
3. Static asset requests are served from the private S3 origin using Origin Access Control (OAC).
4. Dynamic requests are forwarded to the ALB origin.
5. The ALB forwards requests to healthy EC2 instances in private application subnets.
6. EC2 instances access the RDS database using private network connectivity.
7. CloudWatch collects metrics and evaluates alarms; SNS delivers configured notifications.

### Important architecture notes

- The ALB is internet-facing and deployed across the two public subnets. The EC2 instances have no public IP addresses.
- The database uses private database subnets and is not publicly accessible.
- Use one NAT Gateway per Availability Zone for AZ-independent outbound connectivity. This improves resilience but increases cost.
- CloudFront uses separate origins and cache behaviors for the ALB and S3 bucket.
- Associate AWS WAF with the CloudFront distribution. For CloudFront, the WAF web ACL is created in **US East (N. Virginia), us-east-1**.
- Use CloudFront Origin Access Control for the S3 origin so the bucket does not need public access.
- For production hardening, restrict ALB origin access to CloudFront origin-facing traffic and use an origin-verification mechanism. Do not rely on an obscure origin URL alone.

## 4. AWS services

| AWS service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public and private subnets | Separate internet-facing and internal resources |
| Internet Gateway | Internet connectivity for public subnets |
| NAT Gateway | Outbound internet access from private subnets |
| Security Groups | Stateful traffic filtering for resources |
| Network ACLs | Subnet-level traffic filtering |
| Amazon EC2 | Hosts the web application |
| Launch Template | Defines EC2 launch configuration |
| EC2 Auto Scaling | Maintains and scales application capacity |
| Application Load Balancer | Layer 7 request distribution and health checks |
| AWS WAF | Web application protection |
| Amazon CloudFront | CDN and static content caching |
| Amazon S3 | Stores static assets |
| Amazon RDS for MySQL | Relational database |
| Amazon Route 53 | DNS and alias record management |
| AWS Systems Manager | Secure instance administration |
| Amazon CloudWatch | Metrics, logs, dashboards, and alarms |
| Amazon SNS | Alarm notifications |

## 5. Network design

Example addressing plan (adjust if it conflicts with an existing network):

| Subnet | Availability Zone | CIDR | Purpose |
|---|---|---|---|
| Public subnet A | AZ A | 10.0.1.0/24 | ALB nodes and NAT Gateway |
| Public subnet B | AZ B | 10.0.2.0/24 | ALB nodes and NAT Gateway |
| Private application A | AZ A | 10.0.11.0/24 | EC2 Auto Scaling |
| Private application B | AZ B | 10.0.12.0/24 | EC2 Auto Scaling |
| Private database A | AZ A | 10.0.21.0/24 | RDS subnet group |
| Private database B | AZ B | 10.0.22.0/24 | RDS subnet group |

### Routing summary

- Public route tables: VPC local route and `0.0.0.0/0` to the Internet Gateway.
- Private application route table A: VPC local route and `0.0.0.0/0` to NAT Gateway A.
- Private application route table B: VPC local route and `0.0.0.0/0` to NAT Gateway B.
- Database route tables: VPC local route only, unless a specific outbound requirement is identified.

## 6. Security design

### Security group intent

| Security group | Inbound traffic |
|---|---|
| ALB security group | HTTPS 443 from approved CloudFront origin-facing traffic; HTTP 80 only if redirecting to HTTPS |
| Application security group | Application port (example: 80 or 5000) from the ALB security group only |
| Database security group | MySQL 3306 from the application security group only |

Additional controls:

- Do not assign public IP addresses to application EC2 instances.
- Do not expose SSH (TCP 22) to the internet.
- Use Systems Manager Session Manager for administration.
- Attach an IAM instance profile with the permissions required for Systems Manager and application access.
- Store database credentials in AWS Secrets Manager or Systems Manager Parameter Store SecureString; do not hardcode secrets.
- Enable encryption at rest for EBS, RDS, and S3 where appropriate.
- Enable HTTPS using ACM certificates.
- Start WAF in count mode to evaluate managed rule matches, then move to blocking after reviewing false positives.
- Apply least-privilege IAM policies.

## 7. High availability and scalability

### Application tier

Initial Auto Scaling configuration:

| Setting | Initial value |
|---|---:|
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 4 |
| Availability Zones | 2 |
| Scaling policy | Target tracking |
| Example target metric | Average CPU utilization: 50% |

The values are starting points for the lab, not universal production recommendations. Tune them based on load testing and application behavior.

### Database tier

Use an Amazon RDS for MySQL DB instance with Multi-AZ deployment. The standby is maintained for failover and is not used as a read-scaling endpoint. Configure backups, a retention period, encryption, and a maintenance window.

## 8. Repository structure

```text
aws-scalable-web-application/
├── README.md
├── architecture/
│   ├── architecture.png
│   └── architecture.drawio
├── deployment/
│   ├── 01-network-setup.md
│   ├── 02-database-setup.md
│   ├── 03-application-setup.md
│   ├── 04-load-balancer-and-autoscaling.md
│   ├── 05-cloudfront-and-route53.md
│   ├── 06-security-configuration.md
│   └── 07-monitoring-and-alerting.md
├── source/
│   ├── README.md
│   ├── application/
│   │   ├── app.py
│   │   └── requirements.txt
│   └── scripts/
│       └── user-data.sh
├── screenshots/
│   ├── networking/
│   ├── compute/
│   ├── database/
│   ├── security/
│   └── monitoring/
├── testing/
│   └── test-plan.md
├── LICENSE
├── NOTICE
└── .gitignore
```

## 9. Deployment guide

Deploy and document the solution in this order:

1. **Network foundation:** Create the VPC, six subnets, route tables, Internet Gateway, and NAT Gateways.
2. **Database:** Create the DB subnet group, RDS MySQL Multi-AZ instance, and database security group.
3. **Application:** Prepare the Flask application, EC2 IAM role, Launch Template, and Auto Scaling group.
4. **Load balancing:** Create the ALB, target group, listeners, and health checks.
5. **Security:** Configure security groups, NACLs, Systems Manager, ACM, and AWS WAF.
6. **Content delivery:** Create the private S3 bucket, CloudFront origins and cache behaviors, and Route 53 alias record.
7. **Monitoring:** Configure CloudWatch dashboard, alarms, log collection, and SNS notifications.

See the individual guides in the `deployment/` directory. Record the actual console settings and screenshots as each phase is completed.

## 10. Validation and testing

Do not mark a test as passed until it has been performed and evidence has been captured.

| Test | Expected result | Status |
|---|---|---|
| Open application domain | Application responds over HTTPS | Not tested |
| Stop one application EC2 instance | Auto Scaling replaces the instance | Not tested |
| Scale out under load | Desired capacity increases | Not tested |
| Scale in after demand falls | Capacity returns toward baseline | Not tested |
| Check target group | Healthy instances receive traffic | Not tested |
| Access EC2 through Session Manager | Session opens without public SSH | Not tested |
| Attempt direct internet access to EC2 | No direct public access | Not tested |
| Request static asset repeatedly | CloudFront serves cached content | Not tested |
| Send a WAF test request | Matching rule action is observed | Not tested |
| Perform RDS failover test | Database endpoint reconnects after failover | Not tested |
| Trigger CloudWatch alarm | SNS notification is delivered | Not tested |

## 11. Cost considerations

This project uses resources that can incur charges even when application traffic is low. Pay particular attention to:

- NAT Gateway hourly and data processing charges.
- RDS Multi-AZ instance and storage charges.
- EC2 instance hours and EBS volumes.
- Application Load Balancer hourly and capacity-unit charges.
- CloudFront data transfer and request charges.
- AWS WAF web ACL and rule charges.
- Public IPv4 address charges where applicable.

Use a budget alert, select appropriately sized resources, and deploy only for the time needed. Check current regional pricing before starting. A lab environment is not automatically free-tier eligible.

## 12. Cleanup

After collecting evidence, remove resources in dependency-aware order:

1. Delete the Route 53 record if created specifically for this project.
2. Disable and delete the CloudFront distribution (deletion may require waiting for deployment).
3. Delete the WAF web ACL if it is dedicated to this project.
4. Delete the Auto Scaling group and its EC2 instances.
5. Delete the ALB and target groups.
6. Delete the RDS DB instance and DB subnet group after deciding whether to retain a final snapshot.
7. Empty and delete the S3 bucket.
8. Delete NAT Gateways and release their Elastic IP addresses.
9. Delete VPC endpoints, if created.
10. Delete subnets, route tables, Internet Gateway, and the VPC.
11. Remove unused CloudWatch alarms, log groups, dashboards, and SNS resources.

Check the AWS Billing console after cleanup to confirm that billable resources have been removed.

## 13. Project status

This repository is a project template until the AWS environment has been deployed and tested. Update this section as work progresses.

- [ ] Network infrastructure deployed
- [ ] RDS Multi-AZ configured
- [ ] Flask application deployed on EC2
- [ ] Auto Scaling configured
- [ ] Application Load Balancer configured
- [ ] AWS WAF configured
- [ ] CloudFront and S3 configured
- [ ] Route 53 configured
- [ ] Systems Manager access validated
- [ ] CloudWatch and SNS configured
- [ ] Availability, scaling, and security tests completed
- [ ] Screenshots and final architecture diagram added

## License

Choose and add a license before publishing. Do not copy the AWS reference repository's license or NOTICE file without checking its terms and adapting them to your own project.
