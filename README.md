# AWS-VPC-Peering-Project
AWS VPC Peering and Private Network Connectivity
AWS VPC Peering Project – Private Network Connectivity

Project Overview

This project demonstrates how to establish private communication between two isolated Amazon Virtual Private Clouds (VPCs) using AWS VPC Peering.

The objective was to create two VPCs, deploy EC2 instances, configure route tables and security groups, and verify private communication using ICMP (Ping) and SSH.

Architecture

- VPC A: "10.10.0.0/16"
- VPC B: "10.20.0.0/16"
- VPC Peering: "ewb-a-b-peer"

Network Configuration

Resource| CIDR / Private IP
VPC A| 10.10.0.0/16
VPC B| 10.20.0.0/16
Public Subnet A| 10.10.1.0/24
Private Subnet A| 10.10.2.0/24
Private Subnet B| 10.20.1.0/24
Bastion Host| 10.10.1.10
App-A| 10.10.2.10
App-B| 10.20.1.10

AWS Services Used

1. Amazon VPC
2. Amazon EC2
3. VPC Peering
4. Route Tables
5. Security Groups
6. Internet Gateway
7. Amazon Linux 2023
8. EC2 Key Pairs

Implementation Steps

1. Created two separate VPCs with non-overlapping CIDR blocks.
2. Created public and private subnets.
3. Configured an Internet Gateway for VPC A.
4. Created and associated custom route tables.
5. Launched three EC2 instances: Bastion, App-A and App-B.
6. Configured security groups to allow required SSH and ICMP traffic.
7. Created and accepted the VPC Peering connection.
8. Added routes in both VPCs to enable private communication.
9. Connected to private EC2 instances through the Bastion Host using SSH ProxyJump.

Connectivity Testing

Successful Communication

Tested private communication between:

- App-A → App-B
- App-B → App-A

Used the Linux ping command:

ping -c 4 10.20.1.10

Controlled Failure Test

Temporarily removed the ICMP inbound rule from App-B's security group.

Result: Ping failed with 100% packet loss.

Restored the ICMP rule and tested connectivity again.

Result: Communication was restored.

Key Learnings

- Understanding AWS VPC architecture.
- Public and private subnet configuration.
- VPC Peering and private IP communication.
- Route table configuration and routing.
- Security group configuration.
- SSH access using a Bastion Host.
- Network troubleshooting and connectivity testing.

Project Status

Completed practical implementation and connectivity testing. EC2 instances were terminated after collecting project evidence.

Region

AWS Asia Pacific (Sydney) – "ap-southeast-2"

Conclusion

Successfully implemented private communication between two isolated AWS VPCs using VPC Peering, custom route tables and security groups.

This project provided practical experience in AWS networking, cloud infrastructure and network troubleshooting.
