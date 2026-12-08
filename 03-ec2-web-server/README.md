
# Amazon EC2 – Web Server Deployment

## 1. Project Overview
This project demonstrates launching an Amazon EC2 instance and deploying a basic web server using Amazon Linux 2023.

## 2. Project Objectives
- Launch an EC2 instance.
- Configure security group rules.
- Connect to the instance using SSH.
- Install and configure Apache HTTP Server.
- Host and access a basic web page.

## 3. AWS Services and Technologies Used
- Amazon EC2
- Amazon Linux 2023
- Security Groups
- SSH
- Apache HTTP Server

## 4. Implementation Details

### 4.1 EC2 Instance Creation
Launched an EC2 instance using Amazon Linux 2023 with the t3.micro instance type.

### 4.2 Security Group Configuration
Configured inbound rules:
- SSH – TCP port 22 (My IP)
- HTTP – TCP port 80 (Anywhere IPv4)

### 4.3 Instance Connection
Connected to the EC2 instance using SSH.

### 4.4 Apache Installation
Installed the Apache HTTP Server on the EC2 instance.

### 4.5 Website Deployment
Hosted a basic web page and accessed it through a web browser.

### 4.6 Monitoring
Observed EC2 monitoring metrics, including CPU utilization and network activity.

## 5. Learning Outcomes
- Understanding EC2 instance deployment.
- Configuring security groups.
- Connecting to Linux instances using SSH.
- Installing and running Apache.
- Hosting a basic website on EC2.
- Observing instance monitoring metrics.

## 6. Conclusion
This project provided hands-on experience in launching an EC2 instance, configuring network access, deploying an Apache web server, and monitoring cloud infrastructure.
