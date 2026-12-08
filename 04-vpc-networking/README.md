
# Amazon VPC – Network Design and EC2 Connectivity

## 1. Project Overview
This project demonstrates the creation of a custom Amazon Virtual Private Cloud (VPC), subnet configuration, routing, and EC2 connectivity.

## 2. Project Objectives
- Create a custom VPC.
- Create public and private subnets.
- Create and attach an Internet Gateway.
- Configure route tables.
- Launch an EC2 instance inside the custom VPC.
- Test network connectivity.

## 3. AWS Services Used
- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- Route Tables
- Amazon EC2
- Security Groups

## 4. Implementation Details

### 4.1 VPC Creation
Created a custom VPC named cloud-engineer-vpc with IPv4 CIDR block 10.0.0.0/16.

### 4.2 Subnet Configuration
Created two subnets:
- Public subnet: 10.0.1.0/24
- Private subnet: 10.0.2.0/24

### 4.3 Internet Gateway
Created an Internet Gateway and attached it to the custom VPC.

### 4.4 Route Table Configuration
Configured the public route table with a default route (0.0.0.0/0) pointing to the Internet Gateway.

### 4.5 EC2 Connectivity
Launched an EC2 instance in the custom VPC and configured its network access through a security group.

### 4.6 Network Testing
Tested network connectivity using ping commands to external destinations.

## 5. Learning Outcomes
- Understanding VPC architecture.
- Creating public and private subnets.
- Configuring Internet Gateway connectivity.
- Understanding route tables.
- Deploying EC2 inside a custom VPC.
- Performing basic network connectivity tests.

## 6. Conclusion
This project provided practical experience in AWS VPC creation, subnet design, routing configuration, and EC2 network connectivity.

## 7. Project Scope Note
The documentation demonstrates public routing and basic connectivity testing. Private subnet outbound internet connectivity through a NAT Gateway is not demonstrated.
