# AWS VPC Peering – Secure Cross-VPC Communication

A hands-on AWS networking project demonstrating secure communication between two isolated Virtual Private Clouds (VPCs) using **VPC Peering, private subnets, route tables, security groups, and a Bastion Host**.

The project validates private network connectivity between EC2 instances in separate VPCs and demonstrates controlled connectivity failure and recovery through security group modifications.

## Project Overview

The objective was to establish private communication between two VPCs without exposing the application instances directly to the public internet.

The architecture uses a Bastion Host in the public subnet of VPC-A to provide secure SSH access to private EC2 instances. VPC Peering enables communication between the private networks of VPC-A and VPC-B.

## AWS Architecture

**Region:** Asia Pacific (Sydney) – `ap-southeast-2`

### Network Configuration

| Component | Configuration |
|---|---|
| VPC-A | `10.10.0.0/16` |
| VPC-B | `10.20.0.0/16` |
| Public Subnet A | `10.10.1.0/24` |
| Private Subnet A | `10.10.2.0/24` |
| Private Subnet B | `10.20.1.0/24` |
| Bastion Host | `10.10.1.250` |
| Application EC2 – A | `10.10.2.93` |
| Application EC2 – B | `10.20.1.58` |

### AWS Services Used

- Amazon VPC
- VPC Peering
- Amazon EC2
- Internet Gateway
- Route Tables
- Security Groups
- Amazon Linux 2023
- SSH

## Architecture Design

### VPC-A – `10.10.0.0/16`

- Public Subnet A – `10.10.1.0/24`
- Private Subnet A – `10.10.2.0/24`
- Internet Gateway attached to VPC-A
- Bastion Host deployed in the public subnet
- Application EC2 instance deployed in the private subnet

### VPC-B – `10.20.0.0/16`

- Private Subnet B – `10.20.1.0/24`
- Application EC2 instance deployed in the private subnet
- Connected to VPC-A through VPC Peering

## Implementation Steps

1. Created two isolated VPCs with non-overlapping CIDR blocks.
2. Created public and private subnets.
3. Attached an Internet Gateway to VPC-A.
4. Configured public and private route tables.
5. Established a VPC Peering connection between VPC-A and VPC-B.
6. Added appropriate routes to enable cross-VPC communication.
7. Configured security groups to control inbound and outbound traffic.
8. Launched three EC2 instances using Amazon Linux 2023.
9. Configured SSH access to private instances through the Bastion Host.
10. Tested private connectivity between application instances.
11. Demonstrated controlled failure by temporarily removing the required ICMP permission.
12. Restored the security group rule and verified connectivity recovery.

## Connectivity Validation

Cross-VPC communication was successfully verified using ICMP ping tests.

**App-A to App-B**

```bash
ping -c 4 10.20.1.58
```

**App-B to App-A**

```bash
ping -c 4 10.10.2.93
```

Both directions were tested successfully.

### Controlled Failure and Recovery

To demonstrate the impact of security group rules:

- Temporarily removed the required inbound ICMP permission.
- Verified that ping connectivity failed.
- Restored the ICMP permission.
- Repeated the ping test and confirmed connectivity recovery.

This demonstrated how security groups control network communication between resources.

## Project Evidence

The repository includes screenshots documenting the implementation and testing process.

| Folder | Evidence |
|---|---|
| `01-VPC-Configuration` | VPC configuration |
| `02-Subnet-Configuration` | Subnet configuration |
| `03-Internet-Gateway` | Internet Gateway |
| `04-VPC-Peering` | Active VPC Peering |
| `05-Route-Tables` | Public and private routes |
| `06-Security-Groups` | Security group rules |
| `07-SSH-Connectivity` | SSH connectivity |
| `08-Ping-Tests` | Cross-VPC ping tests |
| `09-Controlled-Failure` | Connectivity failure and recovery |

**Detailed Project Report:** `Sunil_J_S_EWB_VPC_Peering (1).pdf`

## Key Learnings

- Understanding AWS VPC networking and subnet architecture.
- Configuring public and private route tables.
- Establishing VPC Peering connections.
- Managing network traffic using security groups.
- Accessing private EC2 instances through a Bastion Host.
- Troubleshooting SSH and ICMP connectivity.
- Understanding controlled network failures and recovery.

## Security Considerations

- Application instances were deployed in private subnets.
- SSH access to private instances was routed through the Bastion Host.
- Security groups were used to restrict network traffic.
- Private SSH keys and AWS credentials are excluded from the repository.

## Cleanup

After completing the practical implementation and capturing the evidence, the EC2 instances and associated AWS networking resources were deleted to avoid unnecessary ongoing charges.

## Author

**Sunil J S**

B.E. – Computer Science and Engineering | 2025 Graduate

GitHub: [@Sunilgowda2003](https://github.com/Sunilgowda2003)

---

*This project was developed as a hands-on AWS cloud networking exercise to understand secure communication between isolated VPCs.*