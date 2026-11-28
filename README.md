Architecure:
<img width="1376" height="768" alt="Architecture" src="https://github.com/user-attachments/assets/aa1e2ca7-720a-4cdd-acaf-959365891e86" />

Complete description for the design architecture:

1. Edge, DNS, and Edge Security Layer
•	Amazon Route 53: Hosts the public domain (e.g., shop.example.com) using an Alias record pointing to the distribution/load balancer endpoint so DNS queries avoid CNAME flattening delays and incur no extra query cost for Alias-to-AWS targets. Route 53 health checks monitor endpoint availability so traffic can be shifted or alerted if the primary path becomes unhealthy.
•	Amazon CloudFront: Acts as a global Content Delivery Network (CDN) that caches static assets (product photos, CSS, JavaScript, fonts) at edge locations close to shoppers. This lowers latency for international users and reduces repetitive static-asset load on the origin infrastructure during traffic spikes.
•	AWS WAF: Protects the application against OWASP Top 10 threats—such as SQL injection (SQLi), cross-site scripting (XSS), bad bots, and volumetric/abusive bursts—using AWS Managed Rules, custom rules, and rate-based rules. Malicious requests are blocked with HTTP 403 before reaching application compute, while valid shopping requests pass through.

2. VPC, Subnet, and Routing Topology
•	VPC (10.0.0.0/16) Across Two Availability Zones (AZ A & AZ B): Isolates all application resources inside a dedicated virtual network split across two Availability Zones for high availability.
•	Public Subnets (AZ A & AZ B): Host internet-facing edge components that require public IP addresses or internet routing, including the Application Load Balancer (ALB) and NAT Gateways. Their route table sends 0.0.0.0/0 to the Internet Gateway (IGW) and keeps 10.0.0.0/16 local.
•	Private Application Subnets (AZ A & AZ B): Host all EC2 application instances and EBS volumes. There is no direct route to the Internet Gateway (0.0.0.0/0 points to the NAT Gateway in the respective AZ), preventing direct inbound access from the internet while allowing instances to reach external endpoints for OS updates, dependencies, and outbound APIs.
•	Private Database Subnets (AZ A & AZ B): Host the Multi-AZ RDS primary and standby database nodes. Route tables contain only the local VPC route (10.0.0.0/16), ensuring database subnets have no route to the Internet Gateway or NAT Gateway.
•	Security Groups & Network ACLs (NACLs):
o	Security Groups (Stateful): Chained by role—the ALB Security Group allows HTTP/HTTPS (80/443) from allowed sources; the EC2 Security Group allows application traffic only from the ALB Security Group; the RDS Security Group allows the database port (e.g., 3306 for MySQL or 5432 for PostgreSQL) only from the EC2 Security Group.
o	NACLs (Stateless): Provide a subnet-level security boundary across public, private app, and private DB subnets, ensuring ephemeral ports (1024–65535) are accounted for in stateless rules.

3. Compute, Load Balancing, and Auto Scaling Layer
•	Application Load Balancer (ALB): Operates at Layer 7 (HTTP/HTTPS) across AZ A and AZ B, inspecting host/path rules and routing dynamic requests (browsing, cart updates, checkout) to healthy EC2 targets. Target group health checks continuously verify application responsiveness and pull unhealthy instances out of rotation.
•	Launch Template & Auto Scaling Group (ASG): The Launch Template defines the AMI, instance type, EBS root/data volume settings, IAM instance profile, and Security Group. During a flash sale, an ASG target tracking policy (e.g., targeting ~50–60% average CPU utilization or request count per target) automatically launches new EC2 instances across both AZs to absorb peak checkout load and scales back in once traffic normalizes.

4. Data, Encryption, and Bastion-Free Operations Layer
•	Amazon RDS Multi-AZ (MySQL / PostgreSQL): Provisions a Primary DB instance in one AZ and a Synchronous Standby replica in the second AZ. Every write is synchronously replicated to the standby before commit, enabling automated failover to the standby instance with minimal disruption if an AZ or primary node fails.
•	AWS KMS: Centralizes encryption key management and access policies for encrypting EBS volumes, RDS storage/snapshots, and other supported data stores at rest.
•	AWS Systems Manager (Session Manager): Enables administrators and developers to open interactive shell sessions to private EC2 instances via the AWS Console or CLI using IAM permissions and the SSM Agent. This eliminates the need for a bastion host, public IP addresses on EC2 instances, or inbound SSH (22) / RDP (3389) ports.

5. Monitoring and Alerting Layer
•	Amazon CloudWatch: Aggregates metrics and logs from the ALB (request count, target response time, 4XX/5XX errors), ASG & EC2 (CPU utilization, group capacity, status checks), and RDS (CPU, freeable memory, read/write latency, database connections) onto a unified CloudWatch Dashboard.
•	CloudWatch Alarms & Amazon SNS: Threshold alarms (such as elevated ALB 5XX errors, sustained high CPU/latency, or RDS failover/storage warnings) publish notifications to an Amazon SNS topic, which delivers alerts via email, SMS, or webhook to the on-call team for rapid response.


End-to-End Request & Operations Walkthrough
1.	Shopper Browses & Loads Assets: A shopper resolves the domain via Route 53 (Alias + health check). Static product media is served quickly from CloudFront edge caches, while dynamic requests head to the ALB.
2.	Malicious Traffic Is Filtered: Bots sending SQL injection or XSS payloads are intercepted and blocked by AWS WAF rules before reaching the application tier; valid requests pass to the ALB.
3.	Traffic Scales & Balances Across AZs: The ALB distributes valid requests across healthy EC2 instances in the private application subnets in AZ A and AZ B. As flash-sale orders surge, the ASG scales out instances from the Launch Template using target tracking, with outbound internet access routed through NAT Gateways.
4.	Orders Persist Safely: Checkout transactions write to the RDS Multi-AZ Primary in the private DB subnet with synchronous replication to the Standby in the other AZ, protected by KMS encryption and strict Security Groups.
5.	Engineers Troubleshoot & Receive Alerts: If a checkout error spike occurs, CloudWatch Alarms notify the team through Amazon SNS, while engineers use SSM Session Manager for secure, bastion-free instance diagnostics.


Scenario: Flash Sale & Traffic Spike on an E-Commerce Web App

Imagine an online store launching a flash sale at 9:00 PM. Thousands of shoppers browse product pages, add items to their carts, and check out—while automated bots simultaneously send malformed SQL/XSS payloads, and an on-call engineer needs to inspect an instance.
Step-by-Step Flow Through the Architecture

1.	DNS & Edge Caching (Route 53 + CloudFront)
o	Users resolve shop.example.com via a Route 53 Alias record (backed by health checks).
o	CloudFront serves static assets (product images, CSS, JS) directly from edge locations to reduce latency and offload origin load, while dynamic API/checkout requests go to the ALB.

2.	OWASP Top 10 Filtering (AWS WAF)
o	Requests hitting the ALB are inspected by AWS WAF rules (such as SQL injection, XSS, and rate-based rules). Malicious attack traffic is blocked at the edge/ALB, while legitimate shopping traffic proceeds.

3.	Layer 7 Routing & Auto Scaling (ALB + Launch Template + ASG)
o	The ALB performs health checks on target EC2 instances and routes traffic across Availability Zone A and Availability Zone B.
o	As CPU utilization or request count rises during the flash sale, the Auto Scaling Group (ASG) launches new EC2 instances from the Launch Template inside private application subnets (with EBS volumes) and scales back in once traffic subsides.

4.	Database Writes & Failover Protection (RDS Multi-AZ)
o	Checkout and order writes go to the Primary RDS instance (MySQL/PostgreSQL) in the private database subnet, with synchronous replication to the RDS Standby in the other AZ. If an AZ or primary DB issue occurs, RDS automatically fails over without manual intervention.

5.	Outbound Access & Bastion-Free Operations (NAT Gateway + SSM Session Manager)
o	Private EC2 instances reach external endpoints (OS patches, package updates, external APIs) through NAT Gateways in the public subnets, with encryption keys managed via AWS KMS.
o	If an engineer needs shell access to troubleshoot a checkout bug, they connect via AWS Systems Manager (Session Manager) using IAM roles—no public IPs on EC2 and no bastion host or open SSH port 22.

6.	Observability & Incident Alerts (CloudWatch + SNS)
o	CloudWatch tracks ALB 5XX/latency, ASG capacity, EC2 CPU, and RDS connections on a central dashboard.
o	When a CloudWatch Alarm triggers (for example, elevated HTTP 5xx errors or high RDS latency), it publishes to an Amazon SNS topic to notify the on-call team immediately.

