# AWS SAA-C03 | Modules 10-13 Review

**Date:** 24/12/2026  
**Course:** AWS Certified Solutions Architect - Associate (SAA-C03): Core Services  
**Learning activity:** Revision of previously covered modules 10-13 (theory review, not new labs)

## Module 10: EC2 Security Features (Revision)

- **SSH (port 22) and RDP (port 3389):** SSH is commonly used to administer Linux EC2 instances; RDP provides a graphical remote desktop for Windows instances. Restrict access using security groups and trusted sources.
- **Bastion hosts:** A hardened jump server in a public subnet can provide controlled access to private instances. Limit inbound connections and avoid unnecessary exposure.
- **EC2 Instance Connect:** Provides short-lived SSH public keys for supported Linux instances. The instance still needs appropriate connectivity and IAM authorization.
- **AWS Systems Manager Session Manager:** Manage instances without opening inbound SSH/RDP ports when the SSM Agent, IAM instance profile, and connectivity to SSM endpoints are configured.
- **Session Manager CLI:** Use the AWS CLI and Session Manager plugin to start authorized sessions.
- **IMDSv2:** Token-based instance metadata access that reduces risks from unrestricted metadata requests. Prefer requiring IMDSv2 for EC2 workloads.

**Exam recall:** Session Manager is often preferable when administrative access must avoid exposed inbound ports; IMDSv2 protects instance metadata, not the operating system by itself.

## Module 11: EC2 Networking and Performance Scenarios (Revision)

- **Elastic Network Interfaces (ENIs):** Logical network cards with private IP addresses and security groups; additional ENIs can separate management and application traffic. An ENI must attach to an instance in the same Availability Zone.
- **Elastic IPs:** Static public IPv4 addresses that can be reassociated; account for public IPv4 charges.
- **Dual-homed EC2:** Multiple ENIs connect one instance to different subnets, allowing different traffic paths and security rules.
- **Placement groups:** Cluster groups optimize close-proximity network performance; spread groups separate instances across hardware; partition groups isolate groups for distributed workloads.
- **Enhanced networking:** ENA and SR-IOV improve throughput, packets per second, and latency on supported instance types.
- **AWS Outposts:** Extends AWS infrastructure to on-premises sites for low-latency and local-processing needs.

**Exam recall:** Choose cluster for low latency, spread for small groups requiring hardware separation, and partition for distributed fault domains.

## Module 12: EC2 Price Optimizations (Revision)

- **On-Demand:** No long-term commitment; useful for short or unpredictable demand.
- **Reserved Instances:** One- or three-year pricing commitments; regional Reserved Instances provide discounts but do not reserve capacity by default.
- **On-Demand Capacity Reservations:** Reserve capacity in an Availability Zone independently of any pricing discount.
- **Savings Plans:** Commit to an hourly spend for discounted eligible compute usage; flexibility varies by plan.
- **Dedicated Instances and Dedicated Hosts:** Single-tenant hardware options for compliance or licensing; Dedicated Hosts provide host-level visibility and placement control.
- **Spot Instances:** Discounted spare capacity that can be interrupted; best for fault-tolerant batch or flexible workloads.
- **AWS Compute Optimizer:** Recommends resource sizing based on utilization and workload characteristics.

**Exam recall:** Separate the need for *discounted pricing* from the need for *guaranteed capacity*. Spot is not appropriate for workloads that cannot tolerate interruption.

## Module 13: Network Storage and Elastic File Systems (Revision)

- **Amazon EFS:** Managed elastic NFS file storage, suitable for shared Linux file access from multiple EC2 instances. Mount targets and security groups control network access.
- **EFS performance and throughput:** Review workload-driven throughput choices, latency, and scaling behavior.
- **EFS storage classes:** Standard and Infrequent Access/Archive options help manage costs based on access patterns and lifecycle policies.
- **Amazon FSx for Windows File Server:** Managed SMB file shares with Windows and Active Directory integration.
- **Amazon FSx for Lustre:** High-performance parallel file storage for HPC, analytics, and compute-intensive processing.
- **Amazon FSx for NetApp ONTAP:** Managed ONTAP storage for workloads using NetApp features and supported protocols.
- **Amazon FSx for OpenZFS:** Managed OpenZFS file systems for applications requiring ZFS features.

**Exam recall:** EFS is a common fit for shared Linux NFS; FSx for Windows is for SMB/Windows workloads; FSx for Lustre is designed for high-performance parallel file access.

## Revision Summary

- Revisited secure EC2 administration, metadata protection, and access methods.
- Compared EC2 networking features for availability and performance.
- Reviewed EC2 purchasing options, capacity guarantees, and cost optimization.
- Compared shared file storage choices based on operating system, protocol, and workload.

**Status:** Theory revision only; no new hands-on lab completion claimed.
