AWS EC2 and Storage – Learning Notes
Day 1: Amazon EC2, AMIs, Instance Types, EBS, and EC2 Security

Today I learned about Amazon EC2, its configuration options, storage services, and security features. These notes cover the important concepts and practical knowledge gained.

1. Amazon EC2 (Elastic Compute Cloud)

Amazon EC2 is an AWS service that provides resizable virtual servers (called instances) in the cloud.

Key Features
Launch virtual servers within minutes.
Choose CPU, memory, networking, and storage configurations.
Scale instances according to application requirements.
Pay for the resources you use.
Configure security using Security Groups and IAM roles.
Common Use Cases
Hosting websites and applications.
Running backend services.
Hosting databases.
Development and testing environments.
Running enterprise applications. 2. Amazon Machine Images (AMIs)

An AMI is a template used to launch EC2 instances.

It contains the information required to launch an instance, including:

Operating system.
Application server and installed software.
Application configurations.
Storage volume mappings and block device configuration.
Types of AMIs
AWS-provided AMIs: Official images provided by AWS.
Marketplace AMIs: Images provided by third-party vendors.
Community AMIs: Images shared publicly by other AWS users.
Custom AMIs: Images created from existing EC2 instances.
Important Points
An AMI can be reused to launch multiple EC2 instances.
Custom AMIs help maintain consistent server configurations.
AMIs are specific to an AWS Region, although they can be copied between Regions. 3. EC2 Instance Types and Sizes

EC2 instances come in different families based on workload requirements.

Major Instance Categories
Instance Type Purpose
General Purpose Balanced CPU, memory, and networking
Compute Optimized CPU-intensive applications
Memory Optimized Memory-intensive workloads
Storage Optimized High-performance storage workloads
Accelerated Computing GPU and specialized hardware workloads
Instance Naming Example

t3.medium

t: Instance family.
3: Instance generation.
medium: Instance size.
Common Instance Families
T series – Burstable general-purpose workloads.
M series – General-purpose workloads.
C series – Compute-intensive workloads.
R series – Memory-intensive workloads.
I series – Storage-intensive workloads.
P and G series – Accelerated computing workloads. 4. EC2 User Data

EC2 User Data allows us to execute scripts automatically when launching an EC2 instance.

It is commonly used for bootstrapping and automating initial server configuration.

Example: Install Apache on Amazon Linux
bash
#!/bin/bash

dnf update -y
dnf install -y httpd

systemctl start httpd
systemctl enable httpd

echo "Hello from my EC2 instance!" > /var/www/html/index.html

Use Cases
Installing software packages.
Configuring web servers.
Creating users.
Running startup scripts.
Automating initial server setup.
Important Points
User Data scripts typically run during the first boot.
By default, User Data scripts run with root privileges on Linux.
User Data should not contain passwords, API keys, or other secrets. 5. EC2 Hibernate

EC2 Hibernate allows an instance to pause its execution while preserving the contents of its RAM in the root EBS volume.

When the instance starts again, it can resume from its previous state.

Hibernate vs Stop vs Terminate
Feature Hibernate Stop Terminate
RAM State Preserved Lost Lost
EBS Data Preserved Preserved Depends on configuration
Instance Can restart Can restart Permanently terminated
Use Case Resume previous session Temporarily shut down Delete instance
Important Points
Hibernation requires a supported instance type and operating system.
The root EBS volume must be encrypted.
The root volume must have sufficient space to store RAM contents.
Hibernation must be enabled when launching the instance. 6. EC2 Storage

EC2 instances use different storage options depending on performance, persistence, and workload requirements.

The two major storage options are:

Amazon EBS (Elastic Block Store)
EC2 Instance Store 7. Amazon EBS (Elastic Block Store)

Amazon EBS provides persistent block-level storage volumes for EC2 instances.

An EBS volume behaves like a virtual hard drive that can be attached to an EC2 instance.

Features
Persistent storage.
Supports encryption.
Can be backed up using snapshots.
Volumes can be resized.
Can be detached and attached to compatible instances.
Common Use Cases
Operating system storage.
Application data.
Database storage.
File systems.
Persistent application storage. 8. EBS Volume Types

AWS provides different EBS volume types depending on workload requirements.

Volume Type Description
gp3 General-purpose SSD
gp2 Previous-generation general-purpose SSD
io2 High-performance Provisioned IOPS SSD
io1 Previous-generation Provisioned IOPS SSD
st1 Throughput-optimized HDD
sc1 Cold HDD
Quick Understanding
gp3: Suitable for most general-purpose workloads.
io2: Suitable for critical applications requiring high IOPS and durability.
st1: Suitable for frequently accessed, throughput-intensive workloads.
sc1: Suitable for infrequently accessed, throughput-oriented workloads.

Note: HDD volume types are not bootable volumes.

9. Encryption of EBS Volumes

EBS encryption protects data stored on EBS volumes.

It uses AWS Key Management Service (AWS KMS) to manage encryption keys.

What Does EBS Encryption Protect?
Data at rest inside EBS volumes.
Data moving between an EC2 instance and its attached EBS volume.
EBS snapshots.
Volumes created from encrypted snapshots.
Important Points
EBS encryption is supported using AWS KMS keys.
Encrypted snapshots remain encrypted.
Volumes created from encrypted snapshots are encrypted.
Encryption can be enabled by default for new EBS volumes in an AWS Region. 10. EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

Snapshots are stored in Amazon S3-managed infrastructure.

Features
Used for backup and recovery.
Can create new EBS volumes.
Can be copied across AWS Regions.
Support incremental backups.
Can be shared with other AWS accounts, subject to permissions.
Important Concept: Incremental Snapshots

The first snapshot captures the data on the volume.

Subsequent snapshots save only the blocks that have changed since the previous snapshot.

Use Cases
Disaster recovery.
Data backup.
Creating duplicate environments.
Migrating storage between Regions.
Recovering deleted or corrupted data. 11. EC2 Instance Store

Instance Store provides temporary block-level storage physically attached to the host computer.

Features
Very high storage performance.
Suitable for temporary data.
Data is lost when the instance is stopped, hibernated, or terminated.
Storage is tied to the underlying host.
Use Cases
Temporary files.
Caches.
Buffers.
Scratch data.
Temporary processing workloads.
EBS vs Instance Store
Feature EBS Instance Store
Storage Type Network-attached Physically attached to host
Persistence Persistent Ephemeral
Detachable Yes, where supported No
Snapshots Supported Not directly supported
Data after stop Preserved Lost
Typical Use Persistent data Temporary data 12. EC2 Security Features

Security is an important part of managing EC2 instances.

AWS provides different methods to securely connect to and manage EC2 instances.

The topics covered include:

Bastion Hosts
SSH
RDP
Deploying a Bastion Host
AWS Systems Manager Session Manager
Instance Metadata Service Version 2 (IMDSv2) 13. Bastion Hosts

A Bastion Host is a specially configured server used to securely access instances in private subnets.

It acts as an entry point into a private network.

How It Works
A Bastion Host is deployed in a public subnet.
Private EC2 instances are deployed in private subnets.
Administrators connect to the Bastion Host.
From there, they can securely access private instances.
Benefits
Centralized access point.
Reduces direct exposure of private instances.
Allows controlled administrative access.
Can be monitored and secured using security controls.
Important Security Practices
Restrict SSH access to trusted IP addresses.
Avoid exposing private instances directly to the internet.
Use strong authentication.
Keep the Bastion Host updated.
Monitor access logs. 14. Connecting to EC2 Using SSH

SSH (Secure Shell) is used to connect securely to Linux EC2 instances.

Basic SSH Command
bash
ssh -i my-key.pem ec2-user@<PUBLIC-IP>

Explanation:

ssh: SSH client.
-i: Specifies the private key file.
my-key.pem: EC2 private key.
ec2-user: Default username for many Amazon Linux AMIs.
<PUBLIC-IP>: Public IP address of the instance.
Common Default Usernames
Operating System Username
Amazon Linux ec2-user
Ubuntu ubuntu
Debian admin or debian
RHEL ec2-user
Security Considerations
Restrict inbound SSH traffic on port 22.
Never share private key files.
Use appropriate file permissions.
Prefer Session Manager where possible. 15. Connecting to EC2 Using RDP

RDP (Remote Desktop Protocol) is used to connect to Windows EC2 instances through a graphical desktop interface.

Important Points
Default RDP port: 3389.
Windows EC2 instances commonly use the Administrator account.
The administrator password is retrieved using the EC2 key pair.
A Remote Desktop client is used to establish the connection.
Security Considerations
Restrict port 3389 to trusted IP addresses.
Avoid exposing RDP directly to the public internet.
Consider using a Bastion Host or Session Manager. 16. Deploying a Bastion Host

A Bastion Host provides controlled access to EC2 instances in private subnets.

Basic Architecture
text
Internet
|
|
Internet Gateway
|
|
Public Subnet
|
|
Bastion Host
|
|
Private Subnet
|
----------------
| |
EC2 Linux EC2 Windows
Instance Instance

Basic Deployment Steps
Create a VPC.
Create a public subnet.
Create a private subnet.
Attach an Internet Gateway to the VPC.
Configure the public subnet's route table.
Launch a Bastion Host in the public subnet.
Assign a public IP address to the Bastion Host.
Configure its Security Group to allow SSH or RDP only from trusted IP addresses.
Launch private EC2 instances in the private subnet.
Configure private instance Security Groups to allow administrative access only from the Bastion Host's Security Group.
Connect to the Bastion Host and then access the private instances. 17. Connecting to EC2 Using AWS Systems Manager Session Manager

AWS Systems Manager Session Manager allows administrators to connect to EC2 instances without requiring SSH keys, bastion hosts, or open inbound management ports.

Features
Browser-based shell access.
No need for a public IP address.
No need to open inbound SSH or RDP ports.
Centralized access management through IAM.
Session logging and auditing options.
Requirements
SSM Agent must be installed and running.
The EC2 instance must have an appropriate IAM instance profile.
The instance must be able to communicate with Systems Manager endpoints.
The user must have the necessary IAM permissions.
Connection Steps
Open the AWS Management Console.
Navigate to EC2.
Select the EC2 instance.
Choose Connect.
Select Session Manager.
Click Connect.

A browser-based terminal session will open.

Benefits
Improved security.
No need to manage SSH keys.
No requirement for a Bastion Host.
Better centralized access control.
Supports auditing through configured logging integrations. 18. EC2 Instance Metadata Service Version 2 (IMDSv2)

Instance Metadata Service provides information about an EC2 instance from within that instance.

It can provide information such as:

Instance ID.
Instance type.
Availability Zone.
Private IP address.
IAM role credentials.
Network configuration.
IMDSv1 vs IMDSv2
Feature IMDSv1 IMDSv2
Request Type Simple HTTP GET Session-oriented
Authentication No token required Token required
Security Less protection against certain SSRF attacks Additional protection against SSRF attacks
Recommended No Yes
How IMDSv2 Works

IMDSv2 uses a session token.

First, request a token:

bash
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

Then retrieve the instance ID:

bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/instance-id

Benefits of IMDSv2
Requires a session token.
Provides additional protection against SSRF vulnerabilities.
Helps secure access to instance metadata.
Supports configurable token expiration.
Important Security Practice

Prefer enforcing IMDSv2 on EC2 instances by configuring the metadata options to require tokens.

19. Important AWS Concepts – Quick Revision
    Concept Key Takeaway
    EC2 Virtual servers in AWS
    AMI Template used to launch EC2 instances
    Instance Types Define CPU, memory, storage, and networking capabilities
    User Data Automates initial instance configuration
    Hibernate Saves RAM state to the root EBS volume
    EBS Persistent block storage
    EBS Volume Types Different storage performance options
    EBS Encryption Protects stored data using encryption
    EBS Snapshots Point-in-time backups
    Instance Store Temporary storage physically attached to the host
    Bastion Host Controlled entry point to private instances
    SSH Secure remote access to Linux
    RDP Remote desktop access to Windows
    Session Manager Secure EC2 access without inbound SSH/RDP
    IMDSv2 Token-based access to EC2 metadata
20. Hands-On Practice Checklist

The following practical exercises can help reinforce these concepts.

Launch an EC2 instance using an Amazon Linux AMI.
Explore different EC2 instance families and sizes.
Create a custom AMI from an existing EC2 instance.
Use EC2 User Data to install and configure Apache.
Enable and test EC2 Hibernate.
Create and attach an additional EBS volume.
Explore different EBS volume types.
Enable EBS encryption.
Create an EBS snapshot and restore a volume.
Compare EBS and Instance Store.
Connect to a Linux EC2 instance using SSH.
Connect to a Windows EC2 instance using RDP.
Deploy a Bastion Host and access a private EC2 instance.
Connect to an EC2 instance using Session Manager.
Retrieve instance metadata using IMDSv2.
Conclusion

Today I learned the fundamentals of Amazon EC2, AMIs, instance types, User Data, hibernation, and EC2 storage options.

I also explored EBS volumes, volume types, encryption, snapshots, and Instance Store.

Finally, I learned how to securely access and manage EC2 instances using SSH, RDP, Bastion Hosts, AWS Systems Manager Session Manager, and IMDSv2.

These concepts form an important foundation for learning AWS Cloud Infrastructure, EC2 administration, storage management, and cloud security.

Next Goal: Practice these concepts through hands-on AWS labs and build a small project using EC2, EBS, VPC, and IAM.
