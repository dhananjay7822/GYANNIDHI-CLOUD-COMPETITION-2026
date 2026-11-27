# 1 TASK WEB APPLICATION DEPLOYMENT WITH AMAZON RDS

## Participant details

- **Participant name:** To be added
- **Competition identifier:** To be added

## Deployment goal

Host a publicly accessible web application on an Ubuntu EC2 instance in a public subnet, and use a private Amazon RDS for MySQL database that accepts connections only from the application server.

## Required architecture

- Custom VPC: `10.0.0.0/16`
- Public subnet: `10.0.1.0/24`
- Private DB subnets in two different Availability Zones:
  - `10.0.2.0/24`
  - `10.0.3.0/24`
- Internet Gateway attached to the VPC; public route table has `0.0.0.0/0` routed to the gateway.
- Ubuntu EC2 instance in the public subnet, configured with the approved access method and an HTTP server.
- Amazon RDS for MySQL in a DB subnet group using both private subnets, with **Public access** disabled.
- RDS security group allows inbound TCP `3306` from the EC2 security group only.
- Web page displays the participant name and competition identifier.
- From EC2, create `company_db` and a `customers` table, and insert at least two records.

### Flow diagram

![Task 1 web and database flow](diagrams/task-1-web-rds.svg)

*Illustrative target architecture based on the requirements; it does not assert that every resource setting has been verified.*

## Evidence provided

### VPC resource map

The supplied AWS resource-map screenshot shows a VPC named `CustomVPC`, three subnets named `PublicSubnet`, `PrivateSubnet1`, and `PrivateSubnet2` across three Availability Zones, a public route table, and an Internet Gateway named `PublicIGW`.

![AWS VPC resource map](evidence/vpc-resource-map.png)

### MySQL database and customer records

The supplied terminal screenshot shows commands creating `company_db` and a `customers` table, inserting two records, and selecting the records. The terminal then reports that the remote connection was reset; the screenshot does not establish whether the database remained reachable afterward.

![MySQL database and customer records](evidence/mysql-database-records.png)

## Verification still needed

The screenshots alone do not verify the configured CIDR blocks, public route target, subnet associations, EC2 instance and web page, approved EC2 access method, RDS subnet group and public-access setting, security-group source restriction, or the database connectivity path. Capture console or command-line evidence for these settings and add it under `evidence/` before treating the deployment as complete.

## Finish the submission

1. Replace the participant and competition placeholders above.
2. Verify each architecture and security requirement in the AWS console.
3. Open the EC2 public address in a browser and confirm the customized page is reachable.
4. Confirm the RDS instance is private and its inbound MySQL rule references only the EC2 security group.
5. From EC2, verify the database and rows with `SELECT * FROM customers;`.
6. Add screenshots of the web page and any remaining verification evidence to `evidence/`, then link them here.

## Task 2 — Three-Tier Web Application

### Goal and required architecture

Extend the Task 1 VPC with three logical tiers: public web, private application, and private database. Public HTTP traffic should reach only the web tier. The application EC2 instance and RDS must not be directly accessible from the internet.

- Launch a second EC2 instance in a private application subnet. Manage it through the instructor-approved method, such as Systems Manager Session Manager or a controlled bastion host.
- Use separate security groups for the web, application, and database tiers.
- Allow web-to-application traffic only on the application port specified by the instructor. The port was not included in the provided task text and must be confirmed before configuring this rule.
- Allow MySQL TCP `3306` to the database only from the application-tier security group; remove any unnecessary web-tier access.
- Verify allowed tier-to-tier communication and demonstrate that direct or unauthorized access is blocked.
- If private instances need internet egress for installation, use only the instructor-approved NAT Gateway arrangement or preconfigured packages.

### Flow diagram

![Task 2 three-tier flow](diagrams/task-2-three-tier.svg)

*Illustrative target architecture. The application port and private subnet details still need confirmation from the instructor.*

### Evidence provided

The security-group list screenshot shows groups named `WEB-SG`, `APPTier-SG`, and `DBTier-Sg` in the same displayed VPC, along with other security groups.

![Task 2 security groups](evidence/task-2-security-groups.png)

The database-tier security-group screenshot shows an inbound MySQL/Aurora TCP `3306` rule whose source is the application-tier security group (`APPTier-SG`, `sg-0c2ea52f335472f02`).

![Database-tier inbound rule from application tier](evidence/task-2-db-security-group-rule.png)

### Verification still needed

These screenshots do not establish that the groups are attached to the intended EC2/RDS resources, that the web and application ingress rules are appropriately restricted, or that RDS has no web-tier rule. They also do not show the private application instance, its management method, web-to-application port rule, subnet placement, NAT arrangement, or successful/blocked connectivity tests. Capture evidence for those items before marking Task 2 complete.

## Task 3 — Highly Available AWS Infrastructure

### Goal and required architecture

Keep the booking application available across two Availability Zones. An internet-facing Application Load Balancer (ALB) in two public subnets distributes HTTP traffic to two application EC2 instances in private subnets. Keep RDS private and configure it for Multi-AZ resilience.

- Use two Availability Zones, with two public ALB subnets and two private application subnets.
- Run the same test application on two EC2 instances, one in each Availability Zone.
- Configure an ALB, an HTTP target group, and an application health-check path; register both instances.
- Allow public HTTP only to the ALB security group. Allow application traffic to EC2 only from the ALB security group.
- Configure RDS as Multi-AZ in a DB subnet group spanning the required Availability Zones, and keep it private.
- Test the ALB DNS name with both targets healthy. Stop the web service on only one instance and verify that the remaining healthy target continues serving requests.

### Flow diagram

![Task 3 highly available flow](diagrams/task-3-ha-alb.svg)

*Illustrative target architecture; verify actual subnet, RDS Multi-AZ, and failover settings against the AWS resources.*

### Evidence provided

The load-balancer list shows `AppLB` and `NewLoadB` active, internet-facing, and spanning two Availability Zones.

![Task 3 load balancers](evidence/task-3-load-balancers.png)

The `newtargetGroup` screenshot shows protocol HTTP on port `80` and two registered targets (`app` and `app2`) marked healthy. Their displayed Availability Zones are `ap-northeast-2a` and `ap-northeast-2b`.

![Task 3 target group with two healthy targets](evidence/task-3-targets-healthy.png)

The ALB security-group screenshot shows inbound HTTP TCP `80` from `0.0.0.0/0`. The application security-group screenshot shows inbound HTTP TCP `80` with the ALB security group as its source.

![Task 3 ALB security group](evidence/task-3-alb-security-group.png)

![Task 3 application security group](evidence/task-3-application-security-group.png)

The RDS screenshot shows a MySQL instance named `database-1` in `ap-northeast-2b`, with the console's Internet access gateway setting shown as disabled. It does not show the Multi-AZ setting or the DB subnet group.

![Task 3 RDS instance](evidence/task-3-rds-instance.png)

The final target-group screenshot shows both targets as **Unused**, with details indicating the targets are stopped. This is not evidence of the required single-instance failure test: stop only one instance's web service and capture results showing one target unhealthy and the other healthy while the ALB continues serving traffic.

![Task 3 target group with stopped targets](evidence/task-3-targets-stopped.png)

### Verification still needed

The supplied screenshots do not confirm the ALB DNS name was used successfully, the exact health-check path, the two public and two private subnet placements, the RDS Multi-AZ configuration or private-access setting, or a successful one-target failure/failover test. The final target screenshot shows both targets stopped, so restart them and repeat the test with only one web service stopped. Capture the ALB response during the test and the resulting target health states before marking Task 3 complete.
