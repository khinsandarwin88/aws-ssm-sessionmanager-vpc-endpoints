# Secure Private EC2 Access with AWS SSM Session Manager & VPC Endpoints

This Terraform project provisions a secure AWS network architecture that enables shell access to EC2 instances in private subnets without using Bastion Hosts, public IP addresses, open SSH ports (port 22), or NAT Gateways.

## Architecture Overview

![Architecture Diagram](./architecture-diagram.png)

### Key Components
* **VPC & Subnets (`fe-vpc.tf`):** Custom VPC (`10.0.0.0/16`) with DNS hostnames enabled and isolated private subnets across 3 Availability Zones (`ap-southeast-1`).
* **IAM Least Privilege (`session-manager.tf`):** Dedicated EC2 IAM Role and Instance Profile attached with the AWS-managed `AmazonSSMManagedInstanceCore` policy.
* **VPC Interface Endpoints (`session-manager.tf`):** PrivateLink endpoints for `ssm`, `ssmmessages`, and `ec2messages` to keep all Session Manager traffic within the AWS internal network.
* **Security Groups (`session-manager.tf`):** Granular ingress/egress rules restricting HTTPS (port 443) traffic strictly between the private EC2 instances and the VPC endpoints.
* **Private Compute (`fe-private-instances.tf`):** Three Ubuntu EC2 instances deployed in private subnets with no public IP assignment.

## Architectural Trade-offs

* **Benefits:**
  * **Zero Public Exposure:** Eliminates inbound attack surfaces (no Internet Gateway, NAT Gateway, or port 22).
  * **No SSH Key Management:** Access is governed entirely through IAM permissions rather than static `.pem` key pairs.
  * **Full Auditability:** All sessions and commands can be logged to AWS CloudTrail and CloudWatch Logs.
* **Weaknesses / Considerations:**
  * **Endpoint Cost at Small Scale:** Running 3 Interface Endpoints across 3 AZs incurs fixed hourly ENI charges, making it more cost-effective at medium-to-large scale than for a single dev instance.
  * **No Outbound Internet Access:** Without a NAT Gateway, private instances cannot pull external OS packages directly from the internet.

## Deployment & Usage

1. **Initialize and validate Terraform:**
   ```bash
   terraform init
   terraform validate