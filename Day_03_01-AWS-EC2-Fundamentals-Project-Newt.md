# Day 3 – AWS EC2 Fundamentals
**AWS Certified CloudOps Engineer – Associate (SOA-C03)**  
**Hands-on project:** Project Newt

> Simple notes with deeper explanations, practical examples, exam tips, and a hands-on lab.

---

## 1. What is Amazon EC2?

**EC2 stands for Elastic Compute Cloud.**

Amazon EC2 is an AWS service that allows us to create and manage virtual servers in the cloud.

Instead of purchasing a physical server, installing an operating system, and maintaining hardware, we can create a virtual server using AWS. That virtual server is called an **EC2 instance**.

### Project Newt example

Imagine we are developing an e-commerce application called Project Newt. We need:
- One server to host the website.
- One server to run the backend application.
- One server to manage background jobs.

Instead of purchasing three physical servers, we can launch three EC2 instances.

### Why do we use EC2?

| Benefit | Explanation |
|---|---|
| Elasticity | Increase or decrease computing resources when needed. |
| Scalability | Add or remove instances based on demand. |
| Pay-as-you-go | Pay for the resources you consume. |
| Flexibility | Choose operating systems and instance sizes. |
| High availability | Deploy instances across multiple Availability Zones. |
| Control | Manage OS, applications, and configurations. |

**Important:** EC2 is an Infrastructure as a Service (IaaS) offering.

---

## 2. What is an EC2 Instance?

An EC2 instance is a virtual machine running on AWS infrastructure. It provides the computing resources needed to run applications.

Every EC2 instance has four major resources:

| Component | Meaning |
|---|---|
| vCPU | Processing power |
| RAM | Temporary working memory |
| Storage | Space to store the OS and application data |
| Network | Communication with other systems and the internet |

### Example

Suppose we launch an EC2 instance with:
- 2 vCPUs
- 4 GB RAM
- 30 GB EBS storage
- Ubuntu Linux

AWS provides a virtual server with those allocated resources.

We can install Nginx, Apache, Docker, Kubernetes components, Java, Python, and monitoring agents.

**Remember:** EC2 provides the virtual infrastructure. You are generally responsible for managing the guest operating system and applications.

---

## 3. What is an AMI?

**AMI stands for Amazon Machine Image.**

An AMI is a template used to launch EC2 instances. Think of an AMI as a ready-made operating system image.

Examples:
- Ubuntu Server AMI
- Amazon Linux AMI
- Red Hat Enterprise Linux AMI
- Windows Server AMI

### How it works

1. Choose an AMI during the EC2 launch process.
2. AWS uses the AMI as the template to create the instance.
3. The instance boots using the operating system and root-volume template provided by the AMI.

### What does an AMI contain?

1. Operating system information.
2. Software configuration and root volume template.
3. Launch permissions.
4. Block device mapping.

**Exam points:**
- One AMI can be used to launch multiple EC2 instances.
- An AMI is specific to an AWS Region.
- You can copy an AMI to another Region.

---

## 4. What are EC2 Instance Types?

Instance types define the hardware resources allocated to your virtual server, such as CPU, memory, storage, and network capacity.

AWS provides different instance families for different workloads.

| Family | Purpose | Example workload |
|---|---|---|
| General purpose | Balanced CPU and RAM | Web servers |
| Compute optimized | High CPU | Batch processing |
| Memory optimized | High RAM | Databases, in-memory applications |
| Storage optimized | High local storage performance | Data-intensive workloads |
| Accelerated computing | GPU or specialized hardware | Machine learning |

### Common examples

| Instance | Family |
|---|---|
| t3.micro | General purpose |
| m7i.large | General purpose |
| c7i.large | Compute optimized |
| r7i.large | Memory optimized |
| i4i.large | Storage optimized |
| p5 | Accelerated computing |

**Exam tip:** Select the instance family based on the application's workload, not simply the biggest instance.

---

## 5. What is an EC2 Key Pair?

A Key Pair is used to securely connect to an EC2 instance. It consists of two keys:

| Key | Purpose |
|---|---|
| Public key | Stored on the EC2 instance |
| Private key | Kept securely by the user |

### How does it work?

1. Create or select an EC2 Key Pair.
2. AWS places the public key on the instance.
3. You download and securely store the private key.
4. Use the private key to authenticate through SSH.

Example for Ubuntu:

```bash
chmod 400 project-newt.pem
ssh -i project-newt.pem ubuntu@<EC2-PUBLIC-IP>
```

For Amazon Linux, the default SSH username is usually `ec2-user`. For Ubuntu, it is usually `ubuntu`.

**Important exam points:**
- Never share your private key.
- AWS does not let you download the same private key again after creation.
- Linux instances commonly use SSH key authentication.
- Windows EC2 instances commonly use a key pair to decrypt the initial Administrator password.

---

## 6. What is a Security Group?

A Security Group is a virtual firewall that controls incoming and outgoing traffic for an EC2 instance.

Think of it as a security guard standing at the entrance of your server.

### Project Newt example

Suppose your website runs on an EC2 instance. You need the following traffic:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH access |
| 80 | TCP | HTTP website |
| 443 | TCP | HTTPS website |
| 8080 | TCP | Application access, if required |

### Inbound rules

Inbound rules control traffic coming into your EC2 instance.

Example:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Your trusted IP |
| HTTP | 80 | `0.0.0.0/0` |
| HTTPS | 443 | `0.0.0.0/0` |

### Outbound rules

Outbound rules control traffic leaving your EC2 instance.

Examples:
- Downloading software packages.
- Connecting to an external API.
- Downloading Docker images.
- Connecting to another server.

### Important Security Group concepts

1. Security Groups are **stateful**.
2. They allow traffic; they do not have explicit deny rules.
3. They support inbound and outbound rules.
4. Multiple Security Groups can be associated with an EC2 network interface.
5. Rules from all associated Security Groups are combined.

**Important exam question:** If inbound traffic is allowed and the instance responds to that connection, response traffic is automatically allowed by the stateful Security Group. You do not need to create a separate inbound rule for the response.

---

## 7. What is EBS?

**EBS stands for Elastic Block Store.**

EBS provides persistent block-level storage for EC2 instances.

In simple words: EC2 is your server, and EBS is the hard disk attached to that server.

### Example

Suppose Project Newt has an EC2 instance:

| Resource | Configuration |
|---|---|
| Instance | t3.medium |
| Operating system | Ubuntu |
| Root volume | 30 GB |
| Additional volume | 100 GB |

- The 30 GB volume stores the operating system.
- The 100 GB volume can store application files, logs, and other data.

### Important EBS concepts

**1. Root volume**  
The root volume contains the operating system.

**2. Additional EBS volume**  
You can attach additional storage volumes to an EC2 instance.

**3. Snapshots**  
A snapshot is a point-in-time backup of an EBS volume.

Example: You have a 100 GB EBS volume. You take a snapshot before making major application changes. If something goes wrong, you can create a new volume from the snapshot.

**4. Persistence**
- Stop EC2 → EBS data remains.
- Start EC2 → EBS data is available again.
- Terminate EC2 → Root-volume deletion depends on its `DeleteOnTermination` setting; additional volumes also depend on their configuration.

### EBS vs Instance Store

| Feature | EBS | Instance Store |
|---|---|---|
| Storage type | Network-attached block storage | Physically attached host storage |
| Persistence | Persistent | Temporary |
| Stop/start | Data retained | Data generally lost when instance is stopped |
| Use case | OS, application data | Cache, temporary data |

**Exam tip:** If you need persistent storage independent of an EC2 instance's running state, EBS is usually the right choice.

---

## 8. EC2 Instance Lifecycle

An EC2 instance moves through different states during its lifetime.

| State | Explanation |
|---|---|
| Pending | AWS is preparing the instance |
| Running | Instance is active |
| Stopping | AWS is stopping the instance |
| Stopped | Instance is shut down |
| Shutting-down | Instance is being terminated |
| Terminated | Instance is permanently deleted |

### Example lifecycle

Suppose you start an EC2 instance in the morning and stop it after working hours.

```text
Stopped
   |
   v
Pending
   |
   v
Running
   |
   v
Stopping
   |
   v
Stopped
```

### Important exam points

- You generally don't pay for stopped-instance compute usage.
- EBS storage charges continue while the instance is stopped.
- Public IPv4 addresses may change when an instance is stopped and started if using an automatically assigned public IPv4 address.
- An Elastic IP can provide a persistent public IPv4 address, subject to AWS charges and allocation conditions.
- Terminated instances cannot be restarted.

---

## 9. EC2 Pricing and Purchasing Options

AWS offers different purchasing models depending on how long and how consistently you need computing capacity.

| Option | Best use |
|---|---|
| On-Demand | Short-term or unpredictable workloads |
| Reserved Instances | Predictable, long-term usage |
| Savings Plans | Flexible commitment-based savings |
| Spot Instances | Fault-tolerant workloads |
| Dedicated Hosts | Dedicated physical server requirements |
| Dedicated Instances | Hardware dedicated to a single customer |

### On-Demand

Pay for compute capacity based on actual usage without a long-term commitment.

Example: A temporary testing server.

### Reserved Instances

Commit to a one-year or three-year term for a discount on eligible EC2 usage. Useful for predictable workloads.

### Savings Plans

Commit to a consistent amount of eligible compute usage (measured in USD per hour) for one or three years. Useful when you need flexibility across eligible compute usage.

### Spot Instances

Use spare AWS capacity at discounted rates. However, AWS can interrupt Spot Instances when capacity is needed back.

Examples:
- Batch processing.
- Data analysis.
- Fault-tolerant background jobs.

**Exam tip:** If an application can tolerate interruption, Spot Instances can be a cost-effective option.

---

## 10. EC2 User Data

User Data allows you to execute startup scripts when launching an EC2 instance. It is commonly used for bootstrapping and initial configuration.

### Example – Install Nginx automatically

When launching an Ubuntu instance, enter:

```bash
#!/bin/bash

apt-get update -y
apt-get install nginx -y
systemctl enable nginx
systemctl start nginx
```

### What happens?

1. EC2 instance launches.
2. The operating system starts.
3. The User Data script executes.
4. Nginx gets installed.
5. Nginx service starts.

You can use User Data to:
- Install Docker.
- Install Nginx.
- Configure application dependencies.
- Download deployment scripts.
- Start application services.

**Important:** By default, Linux EC2 User Data scripts run as root and normally execute only during the first boot. Re-running them requires additional configuration or manual execution.

---

## 11. EC2 Instance Metadata

Instance Metadata Service (IMDS) provides information about the running EC2 instance from within that instance.

For example:
- Instance ID.
- Private IP address.
- Instance type.
- Availability Zone.
- IAM role credentials (when an instance profile is attached).

### Example – Retrieve the instance ID using IMDSv2

Run this from inside the EC2 instance:

```bash
TOKEN=$(curl -X PUT \
  "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

curl -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

This retrieves the EC2 instance ID using IMDSv2.

### IMDSv1 vs IMDSv2

| IMDSv1 | IMDSv2 |
|---|---|
| Request-based | Session-oriented |
| No token required | Requires a token |
| Less protection against certain SSRF attacks | Provides additional protection against certain SSRF attacks |

**Exam tip:** IMDSv2 is the recommended approach. Understand how token-based access works.

---

## 12. Elastic IP Address

An Elastic IP (EIP) is a static public IPv4 address that you can allocate to your AWS account and associate with an EC2 instance or network interface.

### Why do we need it?

Normally, when an EC2 instance is stopped and started, its automatically assigned public IPv4 address can change. Sometimes we need a fixed IP address.

### Project Newt example

```text
Domain: projectnewt.example
         |
         v
Elastic IP: 13.x.x.x
         |
         v
EC2 Instance
         |
         v
Nginx Web Server
```

Even if you stop and start the instance, the Elastic IP remains allocated to your account.

**Exam points:**
- Elastic IP is a static public IPv4 address.
- You can remap it to another instance.
- Charges may apply, including for idle allocations.
- AWS recommends considering DNS and load balancers instead of relying on EIPs for every application.

---

## 13. EC2 Placement Groups

Placement Groups control how EC2 instances are placed on the underlying AWS infrastructure.

There are three important types:

| Type | Purpose | Example |
|---|---|---|
| Cluster | Place instances close together | High-performance computing |
| Spread | Keep instances on distinct hardware | Critical applications |
| Partition | Separate instances into partitions | Large distributed systems |

### Cluster Placement Group

Instances are placed close together to achieve low-latency, high-throughput networking.

### Spread Placement Group

Instances are placed on distinct underlying hardware to reduce correlated failures.

### Partition Placement Group

Instances are divided into logical partitions, with each partition using separate sets of hardware.

Useful for distributed applications such as large Hadoop or Kafka clusters.

**Memory trick:**
- Cluster = Close together.
- Spread = Separate hardware.
- Partition = Groups of hardware.

---

## 14. EC2 Monitoring

AWS provides monitoring capabilities to help administrators understand EC2 performance and health.

The main service is **Amazon CloudWatch**.

CloudWatch monitors metrics such as:

| Metric | Meaning |
|---|---|
| CPUUtilization | CPU usage |
| NetworkIn | Incoming network traffic |
| NetworkOut | Outgoing network traffic |
| DiskReadOps | Disk read operations |
| DiskWriteOps | Disk write operations |
| StatusCheckFailed | Instance or system status check failures |

### Basic monitoring vs Detailed monitoring

| Basic monitoring | Detailed monitoring |
|---|---|
| Generally 5-minute intervals | 1-minute intervals |
| Included at no additional charge for EC2 metrics | Additional charges apply |

**Important:** Standard EC2 metrics do not automatically provide guest operating system memory utilization or filesystem disk utilization. You generally need the CloudWatch Agent for those metrics.

---

## 15. Important EC2 Terms – Quick Revision

| Term | Simple meaning |
|---|---|
| EC2 | Virtual server |
| AMI | Server template |
| Instance Type | CPU and RAM configuration |
| Key Pair | Authentication keys |
| Security Group | Virtual firewall |
| EBS | Persistent block storage |
| Snapshot | Point-in-time EBS backup |
| Elastic IP | Static public IPv4 |
| User Data | Startup automation script |
| Metadata | Instance information |
| Placement Group | Controls instance placement |
| CloudWatch | Monitoring service |
| Auto Scaling | Automatically adjusts instance capacity |

---

## 16. EC2 Practical Lab – Project Newt

**Objective:** Launch a Linux EC2 instance and host a basic web page.

### Practical workflow

1. Open AWS Management Console.
2. Navigate to **EC2 → Launch Instance**.
3. Enter instance name: `Project-Newt-WebServer`.
4. Select Ubuntu Server AMI.
5. Select an appropriate instance type, such as `t3.micro` if eligible for your account's pricing benefits.
6. Create or select a Key Pair.
7. Configure Security Group with SSH (22) restricted to your IP and HTTP (80) for website access.
8. Configure EBS storage.
9. Launch the instance.
10. Connect through SSH and install Nginx.

### Install Nginx

```bash
sudo apt update -y
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check the service:

```bash
sudo systemctl status nginx
```

Then open this URL in your browser:

```text
http://<EC2-PUBLIC-IP>
```

You should see the Nginx welcome page.

**Cost reminder:** Stop or terminate the instance after your lab if you don't need it. Check EBS volumes, Elastic IPs, and other resources for ongoing charges.

---

## 17. SOA-C03 Exam Practice

Try answering these questions without looking at the notes.

### Q1. Which AWS service provides virtual servers?

A. Amazon S3  
B. Amazon EC2  
C. Amazon RDS  
D. Amazon VPC

**Answer: B – Amazon EC2.** EC2 provides resizable virtual computing capacity in AWS.

### Q2. Which component acts as a virtual firewall for EC2?

A. AMI  
B. EBS  
C. Security Group  
D. Key Pair

**Answer: C – Security Group.** Security Groups control inbound and outbound network traffic.

### Q3. Which storage option provides persistent block storage?

A. Instance Store  
B. EBS  
C. RAM  
D. Instance Metadata

**Answer: B – EBS.** EBS volumes persist independently of the running state of an EC2 instance.

### Q4. Which purchasing option is best suited for interruptible workloads?

A. On-Demand  
B. Spot Instances  
C. Dedicated Hosts  
D. Reserved Instances

**Answer: B – Spot Instances.** Spot Instances use spare AWS capacity and can be interrupted.

### Q5. Which EC2 placement group is designed to reduce correlated hardware failures?

A. Cluster  
B. Spread  
C. Partition  
D. Default

**Answer: B – Spread.** Spread placement groups keep instances on distinct underlying hardware.

### Q6. Which service provides EC2 CPU utilization metrics?

A. CloudTrail  
B. CloudWatch  
C. IAM  
D. Route 53

**Answer: B – CloudWatch.** CloudWatch collects and monitors EC2 performance metrics.

---

## 18. Day 3 – Notes Completion Checklist

- [ ] EC2 fundamentals
- [ ] AMI and instance types
- [ ] Key pairs and Security Groups
- [ ] EBS and Instance Store
- [ ] EC2 lifecycle
- [ ] Pricing and purchasing options
- [ ] User Data and Metadata
- [ ] Elastic IP and Placement Groups
- [ ] CloudWatch monitoring
- [ ] Project Newt hands-on lab
- [ ] SOA-C03 practice questions

**Completion rule:** Mark Day 3 completed only after reviewing the concepts, attempting the practice questions, and completing the hands-on lab.

---

## Quick Exam Revision – Remember These

1. **EC2** = Virtual server.
2. **AMI** = Template used to launch an instance.
3. **Security Group** = Stateful virtual firewall.
4. **EBS** = Persistent block storage.
5. **Spot** = Discounted spare capacity; can be interrupted.
6. **User Data** = Instance bootstrap script.
7. **IMDSv2** = Token-based instance metadata access.
8. **Elastic IP** = Static public IPv4 address.
9. **Spread Placement Group** = Separate underlying hardware.
10. **CloudWatch** = Monitoring and metrics.

**Next study step:** Complete the Project Newt EC2 launch lab and review any incorrect quiz answers before moving to Day 4.
