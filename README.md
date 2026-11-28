# Secure Private EC2 Access with AWS SSM Session Manager & VPC Endpoints

This Terraform project provisions a secure AWS network architecture that enables shell access to EC2 instances in private subnets without using Bastion Hosts, public IP addresses, open SSH ports (port 22), or NAT Gateways.

## Architecture Overview

![Architecture Diagram](./architecture-diagram.png)

### Key Components
- **VPC & Subnets (`fe-vpc.tf`):** Custom VPC (`10.0.0.0/16`) with DNS hostnames enabled and isolated private subnets across 3 Availability Zones (`ap-southeast-1`).
- **IAM Least Privilege (`session-manager.tf`):** Dedicated EC2 IAM Role and Instance Profile attached with the AWS-managed `AmazonSSMManagedInstanceCore` policy.
- **VPC Interface Endpoints (`session-manager.tf`):** PrivateLink endpoints for `ssm`, `ssmmessages`, and `ec2messages` to keep all Session Manager traffic within the AWS internal network.
- **Security Groups (`session-manager.tf`):** Granular ingress/egress rules restricting HTTPS (port 443) traffic strictly between the private EC2 instances and the VPC endpoints.
- **Private Compute (`fe-private-instances.tf`):** Three Ubuntu EC2 instances deployed in private subnets with no public IP assignment.

## Architectural Trade-offs

- **Benefits:**
  - **Zero Public Exposure:** Eliminates inbound attack surfaces (no Internet Gateway, NAT Gateway, or port 22).
  - **No SSH Key Management:** Access is governed entirely through IAM permissions rather than static `.pem` key pairs.
  - **Full Auditability:** All sessions and commands can be logged to AWS CloudTrail and CloudWatch Logs.
- **Weaknesses / Considerations:**
  - **Endpoint Cost at Small Scale:** Running 3 Interface Endpoints across 3 AZs incurs fixed hourly ENI charges, making it more cost-effective at medium-to-large scale than for a single dev instance.
  - **No Outbound Internet Access:** Without a NAT Gateway, private instances cannot pull external OS packages directly from the internet.

---

## Prerequisites

Before deploying this project, ensure you have:
1. **Terraform** (`>= 1.5.0`) installed.
2. **AWS CLI** configured with valid credentials (`aws configure`).
3. **AWS Session Manager Plugin** installed on your local machine (required to start CLI sessions).
   - *macOS (Apple Silicon / ARM64) quick install:*
     ```bash
     curl "[https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg](https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg)" -o "session-manager-plugin.pkg"
     sudo installer -pkg session-manager-plugin.pkg -target /
     sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
     rm -rf session-manager-plugin.pkg
     ```

---

## Deployment & Usage

### 1. Initialize and Validate
Initialize the working directory and verify the Terraform configuration syntax:
```bash
terraform init
terraform validate
```

### 2. Review Execution Plan
Preview the AWS resources that Terraform will create:
```bash
terraform plan
```

### 3. Deploy Infrastructure
Provision the VPC, private subnets, IAM roles, VPC endpoints, and private EC2 instances:
```bash
terraform apply --auto-approve
```
> **Note:** After deployment completes, wait **2–3 minutes** for the EC2 instances to boot and register with AWS Systems Manager (Fleet Manager ping status: `Online`).

---

## Testing & Verification

Once deployed, follow these steps to verify private connectivity without SSH keys or public IPs:

1. **Retrieve the Session Manager Commands:**
   Terraform outputs ready-to-use CLI commands for each private instance (`instance01`, `instance02`, `instance03`):
   ```bash
   terraform output session_manager_commands
   ```

2. **Connect to a Private EC2 Instance:**
   Run the command for `instance01` (specify `--region ap-southeast-1` if your local CLI default region differs):
   ```bash
   aws ssm start-session --target <INSTANCE_01_ID> --region ap-southeast-1
   ```

3. **Verify Network Isolation Inside the Instance:**
   Once inside the `$` shell prompt, run these commands to confirm you are on the private subnet and isolated from the public internet:
   ```bash
   # Check private IP address (should be within 10.0.253.0/24)
   hostname -I

   # Verify current user is ssm-user (no SSH key used)
   whoami

   # Confirm outbound internet is blocked (should time out / fail)
   curl -I --connect-timeout 5 [https://www.google.com](https://www.google.com)
   ```

4. **Exit the Session:**
   ```bash
   exit
   ```

---

## Clean Up (Destroy Resources)

VPC Interface Endpoints and EC2 instances incur hourly AWS charges. Destroy all provisioned resources once testing is complete:
```bash
terraform destroy --auto-approve
```