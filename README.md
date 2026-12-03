# AWS VPC Peering — Cross-VPC Connectivity

A hands-on AWS networking project demonstrating connectivity between two Virtual Private Clouds (VPCs) using **VPC Peering**, route table configuration, security group rules, and EC2 connectivity testing.

The project explores how resources in separate VPCs can communicate using their VPC-assigned IP addresses through a peering connection.

**Project:** EWB AWS Internship  
**Cloud Platform:** Amazon Web Services (AWS)  
**Region:** US East (Ohio) — `us-east-2`  
**Services:** Amazon VPC, VPC Peering, Amazon EC2, Route Tables, Security Groups

This repository is a project report and evidence archive, not an infrastructure deployment package. Console states and connectivity results below describe the lab when it was performed; they do not indicate that AWS resources are still deployed or active.

## Contents

- [Architecture](#architecture)
- [Project overview](#project-overview)
- [Network configuration](#network-configuration)
- [Implementation](#implementation)
- [Connectivity testing and results](#connectivity-testing-and-results)
- [Evidence gallery](#evidence-gallery)
- [Complete evidence index](#complete-evidence-index)
- [Troubleshooting notes](#troubleshooting-notes)
- [Security considerations](#security-considerations)
- [Repository structure](#repository-structure)
- [References](#references)

---

## Architecture

The original [target architecture diagram](02_Architecture/AWS_VPC_Peering_Target_Architecture.png) is available in the repository and below.

![AWS VPC Peering Architecture](02_Architecture/AWS_VPC_Peering_Target_Architecture.png)

[View full-size architecture diagram](02_Architecture/AWS_VPC_Peering_Target_Architecture.png)

[Read the detailed project report (PDF)](01_Report/AWS-VPC-Peering-Report.pdf)

The diagram is labelled as a problem/target architecture, not an exact inventory of the captured lab. For example, it illustrates an additional EC2 application server in VPC 1 and example host addresses; the lab evidence documents one EC2 instance in each VPC. Use the report and evidence screenshots for observed lab details.

## Project Overview

Amazon VPC provides isolated virtual networks for deploying AWS resources. By default, resources in separate VPCs cannot communicate directly.

This project demonstrates how to establish connectivity between two VPCs using an AWS VPC Peering connection.

The lab involved:

- Creating two VPCs with separate IPv4 CIDR blocks.
- Deploying EC2 instances in the VPCs.
- Establishing a VPC Peering connection.
- Configuring route tables on both sides.
- Configuring security groups for SSH and ICMP traffic.
- Establishing SSH access to EC2 instances.
- Testing connectivity between instances using their VPC-assigned IP addresses.
- Troubleshooting failed connectivity and verifying successful communication.

## Objectives

- Understand AWS VPC architecture and CIDR addressing.
- Configure connectivity between two separate VPCs.
- Create and activate a VPC Peering connection.
- Configure routes for communication between the VPC networks.
- Understand security group rules for SSH and ICMP.
- Access EC2 instances using SSH.
- Explore SSH proxy-based access to an instance without a public IPv4 address.
- Validate network connectivity and document troubleshooting evidence.

## Network Configuration

| Component | Lab configuration |
|---|---|
| AWS Region | US East (Ohio), `us-east-2` |
| VPC 1 | `EWB_AWS_Internship_VPC1` — `28.0.0.0/16` |
| VPC 2 | `EWB_AWS_Internship_VPC2` — `28.200.0.0/16` |
| EC2 instances | `EWB_VPC1_EC2` in VPC 1; `EWB_VPC2_EC2` in VPC 2 |
| VPC Peering connection | `EWB_VPC_Peering`; shown as **Active** in the lab evidence |
| Route tables | VPC 1 route table has a route to `28.200.0.0/16`; VPC 2 route table has a route to `28.0.0.0/16` |
| Security groups | Rules include SSH over TCP port `22` and ICMP for the documented tests |
| VPC 2 instance public IPv4 | None shown in the supplied instance evidence |

### CIDR Addressing Note

The lab uses `28.0.0.0/16` and `28.200.0.0/16`. Both are outside the private IPv4 ranges specified by RFC 1918; they are public IPv4 address space, not RFC 1918 private ranges. Using public address space for a VPC can conflict with destinations on the public internet.

The original lab ranges are retained here to accurately document the exercise. For new environments, AWS recommends choosing non-overlapping RFC 1918 ranges, after checking for conflicts with connected networks. Examples include:

- `10.0.0.0/16`
- `172.16.0.0/16`
- `192.168.0.0/20`

## Implementation

### Step 1 — Create and Configure VPCs

Created two separate VPCs in the `us-east-2` region with distinct IPv4 CIDR blocks.

- VPC 1: `28.0.0.0/16`
- VPC 2: `28.200.0.0/16`

The networks were configured with separate subnets and EC2 resources for connectivity testing.

### Step 2 — Deploy EC2 Instances

Created the EC2 instances used in the lab:

- `EWB_VPC1_EC2`
- `EWB_VPC2_EC2`

The first instance had a public IPv4 address during the SSH testing phase. The second instance did not have a public IPv4 address in the supplied evidence.

### Step 3 — Create the VPC Peering Connection

Created a VPC Peering connection named `EWB_VPC_Peering` between the two VPCs.

The connection was established and its status was verified as **Active** in the AWS Management Console.

### Step 4 — Configure Route Tables

Configured routes on both sides so that traffic destined for the other VPC's CIDR block could use the peering connection.

| Route table | Destination | Target |
|---|---|---|
| VPC 1 route table | `28.200.0.0/16` | VPC Peering connection |
| VPC 2 route table | `28.0.0.0/16` | VPC Peering connection |

The route tables also retain their respective local routes. The VPC 1 public route table includes an internet gateway default route as shown in the evidence.

**Important:** Creating a peering connection alone does not configure routing. Appropriate routes must be added to the route tables used by the communicating subnets.

### Step 5 — Configure Security Groups

Configured the EC2 security groups to permit the traffic required for testing.

The project evidence includes:

- SSH access using TCP port `22`.
- ICMP rules for ping-based connectivity testing.
- SSH rules scoped to single IPv4 addresses with `/32` masks in the captured rules.

Security group rules should follow the principle of least privilege. Restrict SSH access to trusted sources and avoid unnecessarily exposing management ports to the internet.

### Step 6 — Establish SSH Connectivity

Used Windows PowerShell and OpenSSH to access the first EC2 instance through its public IPv4 address.

A proxy-based SSH connection using `ProxyCommand` (`-W %h:%p`) then reached the second instance through the first. The second instance had no public IPv4 address in the supplied evidence; its private key remained on the client machine and is not included in this repository.

Private SSH keys should remain outside the repository and must never be committed to GitHub.

## Connectivity Testing and Results

Connectivity was tested using PowerShell and Linux terminal commands.

| Test | Observed result |
|---|---|
| TCP connectivity from the client to the first EC2 instance on port 22 | Successful |
| SSH access to the first EC2 instance | Successful |
| SSH proxy access through the first instance to the second EC2 instance | Successful |
| Ping from VPC 1 to VPC 2 | Successful in later evidence (4 replies received) |
| Ping from VPC 2 to VPC 1 | Successful (4 replies received) |
| Earlier ICMP test | Failed (100% packet loss); a later test succeeded after troubleshooting |

The screenshots show the failed test and later successful tests, but do not establish a definitive cause for the initial packet loss. The report also notes that no pre-peering ping or SSH baseline was captured. Results are observations from the lab, not a live connectivity check.

A successful ping confirms ICMP reachability at the time of testing. It does not independently verify every application protocol or service.

## Evidence Gallery

### 1. VPC Peering Connection

![Active VPC Peering Connection](03_Evidence_Screenshots/01_VPC_Peering_Active.png)

### 2. Route Table Configuration

**VPC 1 route table**

![VPC 1 Route Table](03_Evidence_Screenshots/02_VPC1_Route_Table.png)

**VPC 2 route table**

![VPC 2 Route Table](03_Evidence_Screenshots/03_VPC2_Route_Table.png)

### 3. Connectivity Verification

**Forward-direction ping**

![Forward Ping Success](03_Evidence_Screenshots/10_Forward_Ping_Success.png)

**Reverse-direction ping**

![Reverse Ping Success](03_Evidence_Screenshots/11_Reverse_Ping_Success.png)

### 4. SSH Access

![Private SSH Access](03_Evidence_Screenshots/12_Private_SSH_Access.png)

### 5. Troubleshooting and Recovery

**Controlled ICMP failure**

![Controlled ICMP Failure](03_Evidence_Screenshots/13_Controlled_ICMP_Failure.png)

**Successful connectivity after troubleshooting**

![ICMP Recovery Success](03_Evidence_Screenshots/16_ICMP_Recovery_Success.png)

## Complete Evidence Index

All 17 evidence screenshots are maintained in `03_Evidence_Screenshots/`.

| No. | Evidence file | Description |
|---:|---|---|
| 01 | [01_VPC_Peering_Active.png](03_Evidence_Screenshots/01_VPC_Peering_Active.png) | Active VPC Peering connection |
| 02 | [02_VPC1_Route_Table.png](03_Evidence_Screenshots/02_VPC1_Route_Table.png) | VPC 1 route table |
| 03 | [03_VPC2_Route_Table.png](03_Evidence_Screenshots/03_VPC2_Route_Table.png) | VPC 2 route table |
| 04 | [04_Third_Route_Table.png](03_Evidence_Screenshots/04_Third_Route_Table.png) | Additional capture of the VPC 1 public route table |
| 05 | [05_VPC1_Security_Group.png](03_Evidence_Screenshots/05_VPC1_Security_Group.png) | VPC 1 security group |
| 06 | [06_VPC2_Security_Group.png](03_Evidence_Screenshots/06_VPC2_Security_Group.png) | VPC 2 security group |
| 07 | [07_VPC2_Security_Group_SSH_Rule.png](03_Evidence_Screenshots/07_VPC2_Security_Group_SSH_Rule.png) | VPC 2 SSH rule |
| 08 | [08_EC2_Resource_Details_VPC1.png](03_Evidence_Screenshots/08_EC2_Resource_Details_VPC1.png) | VPC 1 EC2 resource details |
| 09 | [09_EC2_Resource_Details_VPC2.png](03_Evidence_Screenshots/09_EC2_Resource_Details_VPC2.png) | VPC 2 EC2 resource details |
| 10 | [10_Forward_Ping_Success.png](03_Evidence_Screenshots/10_Forward_Ping_Success.png) | Forward ICMP test |
| 11 | [11_Reverse_Ping_Success.png](03_Evidence_Screenshots/11_Reverse_Ping_Success.png) | Reverse ICMP test |
| 12 | [12_Private_SSH_Access.png](03_Evidence_Screenshots/12_Private_SSH_Access.png) | Private SSH access |
| 13 | [13_Controlled_ICMP_Failure.png](03_Evidence_Screenshots/13_Controlled_ICMP_Failure.png) | Initial ICMP failure |
| 14 | [14_Available_Before_Cleanup.png](03_Evidence_Screenshots/14_Available_Before_Cleanup.png) | EC2 resources before cleanup |
| 15 | [15_Cleanup_Evidence.png](03_Evidence_Screenshots/15_Cleanup_Evidence.png) | Manually redacted cleanup evidence |
| 16 | [16_ICMP_Recovery_Success.png](03_Evidence_Screenshots/16_ICMP_Recovery_Success.png) | Successful ICMP test after troubleshooting |
| 17 | [17_Architecture_and_Resource_Inventory.png](03_Evidence_Screenshots/17_Architecture_and_Resource_Inventory.png) | Architecture and resource inventory |

## Troubleshooting Notes

When connectivity between the VPCs does not work, verify the following:

1. The VPC Peering connection is active.
2. The VPC CIDR blocks do not overlap.
3. Both relevant route tables contain routes to the peer VPC.
4. Security groups permit the required source, protocol, and port.
5. Network ACLs allow the required inbound and outbound traffic.
6. The destination instance and its operating system permit the test traffic.
7. SSH usernames, private key permissions, and proxy settings are correct.

A failed ping does not necessarily indicate a broken peering connection. ICMP traffic may be blocked by a security group, network ACL, or operating-system firewall.

## Key Learning Outcomes

Through this project, I practised:

- AWS VPC architecture and IPv4 CIDR planning.
- VPC Peering connection configuration.
- Route table configuration for communication between VPCs.
- EC2 instance access using SSH.
- Proxy-based SSH connectivity.
- Security group configuration for SSH and ICMP.
- Connectivity testing using PowerShell and Linux terminal commands.
- Troubleshooting network reachability.
- Documenting cloud infrastructure and implementation evidence.

## Security Considerations

- Keep SSH private keys and credentials outside the repository.
- Restrict SSH inbound rules to trusted source addresses.
- Permit only the protocols and ports required for the task.
- Review security group and network ACL rules before deployment.
- AWS account-owner IDs visible in screenshots 01–07 have been redacted; the original image dimensions are preserved. No other screenshot content was changed. The cleanup evidence screenshot is identified as manually redacted in the original project.
- The report PDF and architecture diagram are unchanged.

## Limitations and Future Improvements

This project was created as a hands-on learning exercise and is not intended as a production-ready network design.

Possible improvements include:

- Use non-overlapping RFC 1918 CIDR ranges for future deployments.
- Use AWS Systems Manager Session Manager for instance access.
- Apply more restrictive security group rules.
- Introduce centralized logging and network monitoring.
- Automate resource provisioning with AWS CloudFormation or Terraform.
- Add automated connectivity validation.

## Repository Structure

```text
EWB-AWS-Internship/
│
├── 01_Report/
│   └── AWS-VPC-Peering-Report.pdf
│
├── 02_Architecture/
│   └── AWS_VPC_Peering_Target_Architecture.png
│
├── 03_Evidence_Screenshots/
│   ├── 01_VPC_Peering_Active.png
│   ├── 02_VPC1_Route_Table.png
│   ├── 03_VPC2_Route_Table.png
│   ├── 04_Third_Route_Table.png
│   ├── 05_VPC1_Security_Group.png
│   ├── 06_VPC2_Security_Group.png
│   ├── 07_VPC2_Security_Group_SSH_Rule.png
│   ├── 08_EC2_Resource_Details_VPC1.png
│   ├── 09_EC2_Resource_Details_VPC2.png
│   ├── 10_Forward_Ping_Success.png
│   ├── 11_Reverse_Ping_Success.png
│   ├── 12_Private_SSH_Access.png
│   ├── 13_Controlled_ICMP_Failure.png
│   ├── 14_Available_Before_Cleanup.png
│   ├── 15_Cleanup_Evidence.png
│   ├── 16_ICMP_Recovery_Success.png
│   └── 17_Architecture_and_Resource_Inventory.png
│
└── README.md
```

## Conclusion

This project provided practical experience in connecting two separate AWS VPCs using VPC Peering.

By configuring route tables, security groups, EC2 access, and connectivity tests, I gained hands-on experience with AWS networking fundamentals and cloud infrastructure troubleshooting.

The project strengthened my understanding of VPC architecture, routing, access control, SSH connectivity, and network validation.

## References

- [Amazon VPC CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
- [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)
- [VPC peering connection routing](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html)

---

**Project completed as part of the EWB AWS Internship.**
