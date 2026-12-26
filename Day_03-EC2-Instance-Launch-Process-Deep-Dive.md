# Day 03 – EC2 Instance Launch Process: Deep Dive

**Certification:** AWS Certified CloudOps Engineer – Associate (SOA-C03)  
**Project:** Project Newt  
**Chapter status:** In progress

> These notes explain the EC2 launch process, the components involved, what AWS does during launch, and how to troubleshoot common problems.

---

## 1. What is Amazon EC2?

Amazon Elastic Compute Cloud (EC2) is an AWS service that provides virtual servers in the cloud.

We use EC2 to:
- Host websites and applications.
- Run Linux or Windows workloads.
- Run application services and background jobs.
- Host workloads that need compute, memory, storage, and networking.

**Project Newt example:** Project Newt needs a Linux server to run its backend application. Instead of buying a physical server, we launch an EC2 instance in AWS.

## 2. Important EC2 components

| Component | Meaning | Why it is needed |
|---|---|---|
| Region | Geographical AWS area | Selects where resources are deployed |
| Availability Zone (AZ) | Isolated location within a Region | Helps design for availability |
| AMI | Amazon Machine Image | Template used to launch an instance |
| Instance type | Compute configuration | Determines vCPU, memory, and other capabilities |
| Key pair | Public/private key pair | Commonly used for SSH access to Linux |
| VPC | Virtual Private Cloud | Provides an isolated virtual network |
| Subnet | IP range within a VPC | Places the instance in a particular AZ |
| Security Group | Stateful virtual firewall | Controls allowed inbound and outbound traffic |
| EBS | Elastic Block Store | Persistent block storage for EC2 |
| IAM role / instance profile | AWS identity provided to the instance | Allows applications on EC2 to call AWS services |
| User Data | Startup configuration | Runs bootstrapping commands on the instance |
| Tags | Key-value labels | Helps identify, organize, and manage resources |

### 2.1 Region and Availability Zone

A **Region** is a separate geographical area where AWS operates infrastructure. An **Availability Zone** is an isolated location within a Region.

Example:
- `ap-south-1` – Mumbai Region
- `ap-south-2` – Hyderabad Region

An EC2 instance is launched into a specific Availability Zone, normally by selecting a subnet in that AZ.

**Exam points**
- EC2 instances and many other resources are Region-specific.
- EBS volumes are Availability-Zone-specific.
- A subnet belongs to one Availability Zone.
- Deploying across multiple AZs can improve application availability.

### 2.2 AMI – Amazon Machine Image

An AMI is a template used to create an EC2 instance. It includes information such as the operating system image and block-device mappings.

Examples:
- Amazon Linux
- Ubuntu Server
- Red Hat Enterprise Linux
- Windows Server
- A custom AMI created by an organization

**Remember:** An AMI is the template; the EC2 instance is the virtual server created from that template.

An AMI is Region-specific. To use an AMI in another Region, copy it to that Region or select an available AMI there.

### 2.3 Instance type

The instance type defines the compute resources and capabilities available to the instance, including vCPU, memory, networking, and supported storage characteristics.

Common families:
- **T:** Burstable general purpose
- **M:** General purpose
- **C:** Compute optimized
- **R:** Memory optimized

Examples include `t3.micro`, `t3.medium`, `m7i.large`, `c7i.large`, and `r7i.large`.

**Exam point:** If a question asks what determines an EC2 instance's vCPU and memory configuration, think **instance type**.

### 2.4 Key pair

An EC2 key pair consists of a public key and a private key.
- AWS places the public key on supported instances during launch.
- The user keeps the private key secure.
- The private key is commonly used to connect to Linux instances through SSH.

Example:

```bash
ssh -i project-newt.pem ec2-user@<PUBLIC_IP>
```

Do not share or commit private keys to source control. Windows login and other operating-system access methods can differ from Linux SSH.

### 2.5 VPC and subnet

A VPC is a logically isolated virtual network in AWS. A subnet is a range of IP addresses inside a VPC.

Example network:

```text
VPC: 10.0.0.0/16

Public subnet:  10.0.1.0/24
Private subnet: 10.0.2.0/24
```

A subnet is associated with one Availability Zone.

A subnet is considered public when its route table has a route to an Internet Gateway. A private subnet does not have a direct route to an Internet Gateway.

### 2.6 Security Group

A Security Group is a stateful virtual firewall associated with an EC2 network interface.

Example rules:

| Protocol | Port | Example source | Purpose |
|---|---:|---|---|
| SSH | 22 | Administrator's public IP `/32` | Linux administration |
| HTTP | 80 | Load balancer security group | Web traffic |
| HTTPS | 443 | Load balancer security group | Secure web traffic |
| Custom TCP | 8080 | Approved application security group | Application traffic |

Important points:
- Security Groups are **stateful**.
- They contain allow rules; they do not support explicit deny rules.
- Return traffic for an allowed connection is automatically permitted.
- Multiple Security Groups can be associated with a network interface.

Avoid opening SSH or RDP to the whole internet unless there is a specific, controlled reason.

### 2.7 EBS – Elastic Block Store

EBS provides persistent block storage for EC2 instances. Think of an EBS volume as a disk attached to a virtual server.

Common volume types:
- `gp3`: General-purpose SSD.
- `io2`: Provisioned IOPS SSD.
- `st1`: Throughput-optimized HDD.
- `sc1`: Cold HDD.

Important concepts:
- **Root volume:** Usually contains the operating system and boot files.
- **Data volume:** Additional storage for application data.
- **Snapshot:** Point-in-time backup of an EBS volume.
- **Encryption:** Protects data at rest.
- **DeleteOnTermination:** Controls whether a volume is deleted when the instance is terminated.

**Exam scenario:** An instance will be terminated, but its data volume must remain. Set that volume's `DeleteOnTermination` attribute to `false`, and maintain appropriate backups.

### 2.8 IAM role and instance profile

If an application running on EC2 needs to access AWS services, attach an IAM role to the instance through an instance profile.

**Project Newt example:** The EC2 application needs to read files from an S3 bucket. Give the instance role only the required S3 permissions.

Best practice:
- Prefer IAM roles and temporary credentials.
- Avoid storing long-lived AWS access keys on the server.
- Follow least privilege: grant only the permissions required.

### 2.9 User Data

User Data is commonly used to pass startup instructions to an EC2 instance. On Linux, shell scripts are commonly used.

Example:

```bash
#!/bin/bash

dnf update -y
dnf install nginx -y

systemctl enable nginx
systemctl start nginx

echo "Welcome to Project Newt" > /usr/share/nginx/html/index.html
```

This script updates packages, installs Nginx, enables and starts the service, and writes a simple web page.

Important points:
- On Linux, User Data scripts commonly run during the first boot by default.
- User Data is useful for bootstrapping.
- Do not put passwords, private keys, or long-lived secrets in User Data.
- For complex or repeatable configuration, consider tools such as Systems Manager, cloud-init, or configuration management.

---

## 3. EC2 instance launch process

The EC2 launch API is called `RunInstances`. The launch wizard and automation tools ultimately submit an EC2 launch request with the selected configuration.

### 3.1 Launch sequence

1. Select the AWS Region.
2. Select an AMI.
3. Select an instance type.
4. Configure a key pair, if required.
5. Select the VPC and subnet.
6. Configure the Security Group.
7. Configure EBS storage.
8. Configure the IAM instance profile and User Data, if needed.
9. Review and launch the instance.
10. AWS validates the request and provisions the instance.
11. The instance moves through `pending` to `running`.
12. The operating system boots and performs initialization.

### 3.2 What happens behind the scenes?

At a high level:
1. AWS receives the launch request.
2. AWS validates the requested configuration, permissions, quotas, image access, and capacity.
3. AWS allocates the required compute capacity.
4. AWS configures the instance's networking and storage.
5. The instance enters the `pending` state.
6. The instance transitions to `running`.
7. The operating system boots.
8. Startup configuration, such as User Data, may run.
9. The administrator verifies operating-system and application readiness.

**Important:** `running` means the instance has entered the running state. It does not guarantee that the operating system, application, or health checks are ready.

---

## 4. Networking during EC2 launch

### 4.1 Elastic Network Interface (ENI)

An Elastic Network Interface is a virtual network interface in a VPC. It can have:
- Private IPv4 addresses.
- Security Group associations.
- A MAC address.
- Optional public IPv4 or IPv6 configuration, as applicable.

An EC2 instance has a primary network interface. Its device index is `0`.

**Exam scenario:** You need to understand or preserve an instance's network interface configuration. Investigate the ENI and its attachment and compatibility requirements.

### 4.2 Public subnet and private subnet

| Public subnet | Private subnet |
|---|---|
| Route table has a route to an Internet Gateway | No direct route to an Internet Gateway |
| Can host internet-facing resources | Commonly hosts internal application and database resources |
| Instance needs a public IP or other suitable public addressing for direct IPv4 internet communication | NAT Gateway may provide outbound IPv4 internet access |

**Important exam trap:** Launching an instance in a public subnet does not automatically guarantee internet connectivity.

For direct IPv4 internet connectivity, check:
- A route to an Internet Gateway in the subnet's route table.
- A public IPv4 address or Elastic IP on the instance.
- Security Group rules.
- Network ACL rules.
- Operating-system firewall and service configuration.

### 4.3 Related networking components

| Component | Responsibility |
|---|---|
| Internet Gateway (IGW) | Enables internet connectivity for appropriately routed VPC resources |
| NAT Gateway | Allows private IPv4 resources to initiate outbound internet connections |
| Route table | Determines where network traffic is sent |
| Security Group | Stateful filtering at the network-interface level |
| Network ACL | Stateless filtering at the subnet level |

---

## 5. Storage during EC2 launch

An AMI contains block-device mapping information that helps determine the storage devices available to the launched instance.

Example for Project Newt:

```text
EC2: newt-web-01
|
|-- Root EBS volume: 30 GiB
|   |-- Operating system
|   |-- Boot files
|
|-- Data EBS volume: 100 GiB
    |-- Application data
    |-- Logs or other persistent files
```

These sizes are illustrative, not required defaults.

### 5.1 EBS lifecycle points

- Stopping an instance does not normally delete its EBS volumes.
- EBS storage can continue to incur charges while the instance is stopped.
- Terminating an instance may delete attached volumes if `DeleteOnTermination` is enabled.
- A volume can be detached and attached to another compatible instance, subject to AWS restrictions.
- Snapshots provide point-in-time backup capability.

---

## 6. EC2 instance states

| State | Meaning |
|---|---|
| `pending` | Instance is launching |
| `running` | Instance is running |
| `stopping` | Instance is in the process of stopping |
| `stopped` | Instance is powered off |
| `shutting-down` | Instance is in the process of terminating |
| `terminated` | Instance has been permanently terminated |

Key differences:
- **Stop:** The instance can normally be started again.
- **Reboot:** Restarts the operating system.
- **Terminate:** Permanently deletes the instance.
- **Hibernate:** Saves supported instance memory contents to the EBS root volume and stops the instance.

Cost reminders:
- Stopped instances generally do not incur instance compute charges.
- EBS volumes can still incur storage charges.
- Public IPv4 addresses, Elastic IPs, and other associated resources may have separate charges.
- Terminating an instance does not necessarily remove every related resource.

---

## 7. EC2 troubleshooting

| Problem | What to investigate |
|---|---|
| Insufficient capacity | Try another supported instance type or Availability Zone |
| Instance limit exceeded | Check EC2 service quotas |
| AMI launch failure | Check AMI ID, Region, permissions, and availability |
| Cannot connect through SSH | Check key, username, Security Group, NACL, routes, public IP, and OS firewall |
| No internet connectivity | Check route table, IGW, public IP, Security Group, and NACL |
| Disk full | Check `df -h`, volume size, partitions, and file systems |
| Application not running | Check service status, application logs, and User Data execution |
| Instance fails status checks | Identify whether the system or instance check failed |

### 7.1 EC2 status checks

Two important checks are:

1. **System status check:** Looks for problems with the underlying AWS infrastructure supporting the instance.
2. **Instance status check:** Looks for problems affecting the instance's operating system or network reachability.

AWS also reports scheduled events that may affect an instance.

If a system status check fails, investigate underlying AWS infrastructure issues. If an instance status check fails, investigate the guest operating system and instance configuration. Choose recovery actions based on the specific failure.

---

## 8. Project Newt hands-on lab

### 8.1 Lab objective

Launch a small Linux EC2 instance and verify that Nginx is running.

| Setting | Example value |
|---|---|
| Project | Project Newt |
| Region | Mumbai (`ap-south-1`) |
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro`, if available and suitable |
| Subnet | Project Newt public subnet |
| Root volume | 8 GiB gp3 (example) |
| Security Group | SSH 22 from your own public IP |
| Name tag | `newt-web-01` |
| User Data | Install and start Nginx |

Check current pricing and account eligibility before launching. Use a controlled lab environment and terminate resources when finished if they are no longer needed.

### 8.2 User Data script

```bash
#!/bin/bash

dnf update -y
dnf install nginx -y

systemctl enable nginx
systemctl start nginx

cat > /usr/share/nginx/html/index.html <<'EOF'
<h1>Welcome to Project Newt</h1>
<h2>AWS SOA-C03 Practical Lab</h2>
EOF
```

### 8.3 Verify on the instance

```bash
# Check operating system
cat /etc/os-release

# Check hostname
hostnamectl

# Check IP addresses
hostname -I

# Check disk space
df -h

# Check memory
free -h

# Check CPU
lscpu

# Check Nginx
systemctl status nginx

# Test local HTTP response
curl -I http://localhost
```

### 8.4 AWS CLI launch example

This is a learning template. Replace placeholders with real values and review the configuration before running it.

```bash
aws ec2 run-instances \
  --image-id <AMI_ID> \
  --instance-type t3.micro \
  --key-name <KEY_PAIR_NAME> \
  --subnet-id <SUBNET_ID> \
  --security-group-ids <SECURITY_GROUP_ID> \
  --count 1 \
  --tag-specifications \
  'ResourceType=instance,Tags=[{Key=Name,Value=newt-web-01}]'
```

For a complete production-ready command, also account for the required IAM instance profile, User Data, storage mappings, network configuration, and other security requirements.

---

## 9. SOA-C03 practice questions

These are original practice questions for revision, not actual exam questions.

### Question 1
Which component defines the operating system image used when launching an EC2 instance?

A. Instance type  
B. AMI  
C. Security Group  
D. Key pair  

**Answer: B – AMI.** An AMI is the template used to launch the instance.

### Question 2
Which setting determines the vCPU and memory configuration of an EC2 instance?

A. AMI  
B. Instance type  
C. Security Group  
D. Key pair  

**Answer: B – Instance type.**

### Question 3
An EC2 instance is in a public subnet but cannot access the internet. What should you investigate?

A. IAM group  
B. Instance tags  
C. Internet Gateway route, public IP, and network rules  
D. EBS snapshot  

**Answer: C.** A public subnet alone does not guarantee internet connectivity.

### Question 4
An EC2 application needs to read objects from S3. What is the recommended approach?

A. Hardcode access keys  
B. Attach an IAM role through an instance profile  
C. Use the AWS root account  
D. Disable the Security Group  

**Answer: B.** Use an IAM role and grant only the permissions required.

### Question 5
You will terminate an EC2 instance, but its data volume must remain. What should you configure?

A. `DeleteOnTermination = true`  
B. `DeleteOnTermination = false`  
C. Disable encryption  
D. Delete the volume first  

**Answer: B.** The volume should be configured not to be deleted when the instance is terminated.

### Question 6
Which status check looks for issues with the underlying AWS infrastructure?

A. Instance status check  
B. System status check  
C. Application health check  
D. Billing check  

**Answer: B – System status check.**

---

## 10. Quick revision sheet

| Topic | Remember |
|---|---|
| AMI | Operating-system and software image template |
| Instance type | vCPU, memory, and instance capabilities |
| Key pair | Public/private key authentication |
| VPC | Virtual network |
| Subnet | IP range in one AZ |
| Security Group | Stateful virtual firewall |
| EBS | Persistent block storage |
| IAM role | Permissions for workloads |
| User Data | Instance bootstrapping |
| ENI | Virtual network interface |
| `RunInstances` | EC2 launch API |
| `pending` | Launch in progress |
| `running` | Instance is running |
| IGW | Internet connectivity for appropriately routed resources |
| NAT Gateway | Outbound IPv4 internet access for private resources |

**Key takeaway:** EC2 launch requires an image, compute configuration, networking, security, and storage. After launch, verify both instance health and application readiness.

---

## 11. Official AWS references

Use official AWS documentation to verify service behavior and exam-relevant details.

- [Launch an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/LaunchingAndUsingInstances.html)
- [EC2 instance types](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html)
- [Amazon Machine Images (AMIs)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [EC2 instance metadata and User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html)
- [EC2 instance lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [EC2 RunInstances API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RunInstances.html)
- [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)

---

## 12. Day 03 completion checklist

- [ ] Understand EC2 and its use cases.
- [ ] Understand Region and Availability Zone.
- [ ] Understand AMI and instance types.
- [ ] Understand key pairs and IAM instance profiles.
- [ ] Understand VPC, subnet, Security Group, and ENI.
- [ ] Understand EBS and instance storage lifecycle.
- [ ] Explain the EC2 launch sequence.
- [ ] Understand instance states and status checks.
- [ ] Complete the Project Newt hands-on lab.
- [ ] Review troubleshooting scenarios.
- [ ] Answer practice questions and revise incorrect answers.

**Progress:** Keep Day 03 marked as *In Progress* until the study and practical work are complete.

![Day 03 – AWS EC2 Launch Process Cheat Sheet](images/Day-03-AWS%20EC2%20Launch%20Process%20Cheat%20Sheet.png)
