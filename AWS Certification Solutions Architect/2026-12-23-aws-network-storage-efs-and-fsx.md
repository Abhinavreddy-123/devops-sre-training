# AWS Learning Notes — 23 December 2026

## Network Storage and Elastic File Systems

### 1. What Is Amazon Elastic File System (EFS)?
- Amazon EFS is a managed, elastic file storage service for Linux-based workloads.
- It provides a shared file system that multiple EC2 instances and supported compute services can access concurrently through the Network File System (NFS) protocol.
- EFS automatically grows and shrinks as files are added or removed, so capacity does not need to be provisioned in advance.
- It is designed for shared application data, content management, web serving, development environments, and workloads that need a common file system.
- EFS is regional and can provide mount targets in multiple Availability Zones. Applications should use the appropriate mount target and security-group rules to connect.

### 2. EFS Performance
EFS performance depends on the file-system performance mode, throughput mode, workload characteristics, and storage class.

#### Performance modes
- **General Purpose:** Recommended for most workloads. It is designed to provide low latency and is suitable for latency-sensitive applications.
- **Max I/O:** Designed for highly parallelized workloads that need high aggregate throughput and can tolerate higher per-operation latency. Check current AWS guidance when selecting a mode, as service capabilities and recommendations can evolve.

#### Throughput modes
- **Elastic Throughput:** Automatically scales throughput to match workload activity and is useful when throughput requirements are variable or difficult to predict.
- **Provisioned Throughput:** Lets you specify the throughput independently of the amount of data stored. Useful when a workload needs a predictable throughput level.
- **Bursting Throughput:** Throughput scales with the amount of data stored, with the ability to burst above the baseline when burst credits are available.

- Monitor throughput, latency, I/O patterns, and burst-credit behavior where applicable. Select a mode based on measured workload needs and cost.

### 3. EFS Storage Classes
EFS offers storage classes designed for different access patterns.

- **EFS Standard:** For frequently accessed files that need low-latency access.
- **EFS Standard-Infrequent Access (Standard-IA):** Lower-cost storage for files accessed less frequently, with access charges when data is read.
- **EFS Archive:** Lower-cost storage for long-lived data that is rarely accessed, with different access characteristics and retrieval costs.
- **Lifecycle management** can automatically transition files between eligible storage classes based on access patterns and configured policies.
- **EFS One Zone** storage classes store data in a single Availability Zone and can cost less than Regional storage, but have different availability and resilience characteristics. Choose Regional or One Zone based on recovery and availability requirements.

### 4. Amazon FSx for Windows File Server
- Amazon FSx for Windows File Server provides fully managed Windows-native file storage built on Windows Server.
- It supports the Server Message Block (SMB) protocol and integrates with Microsoft Active Directory.
- It is suitable for Windows applications, shared Windows home directories, enterprise file shares, and workloads that depend on Windows file-system features.
- It supports features such as Windows access control lists, user quotas, and shadow copies, depending on configuration.
- Choose it when applications require Windows compatibility and SMB rather than a general-purpose Linux NFS file system.

### 5. Amazon FSx for Lustre
- Amazon FSx for Lustre is a managed file system built for high-performance computing (HPC), machine learning, and data-intensive workloads.
- Lustre is designed for high throughput and low-latency access to large datasets across many compute clients.
- FSx for Lustre can integrate with Amazon S3, allowing data to be linked to or imported from S3 for processing and results to be exported back.
- Common use cases include scientific simulations, media processing, financial modeling, and machine-learning training.
- It is a specialized high-performance file system rather than a general replacement for ordinary shared file storage.

### 6. Amazon FSx for NetApp ONTAP
- Amazon FSx for NetApp ONTAP provides a managed file-storage service based on NetApp ONTAP.
- It supports multiple access protocols, including NFS, SMB, and iSCSI, making it useful for mixed Linux and Windows environments and enterprise applications.
- It offers ONTAP capabilities such as snapshots, cloning, data tiering, and data-management features, depending on configuration.
- It can help migrate or run applications that already use NetApp storage and workflows.
- It is a good fit when organizations need enterprise storage features and protocol flexibility in AWS.

### 7. Amazon FSx for OpenZFS
- Amazon FSx for OpenZFS is a fully managed file-storage service built on the OpenZFS file system.
- It provides NFS access for Linux workloads and supports features such as snapshots, point-in-time cloning, and data compression.
- It is suitable for workloads that benefit from ZFS capabilities, including software development, analytics, and applications requiring low-latency shared file storage.
- It can simplify the migration of applications that already use ZFS or need similar file-system features.

## Choosing Between EFS and FSx
- **EFS:** A scalable, shared NFS file system commonly used by Linux-based applications that need elastic capacity and multi-instance access.
- **FSx for Windows File Server:** Best suited to Windows workloads that require SMB and Windows-native integration.
- **FSx for Lustre:** Best suited to compute-intensive workloads requiring high-performance parallel file access.
- **FSx for NetApp ONTAP:** Best suited to enterprise workloads needing ONTAP features and multiple storage protocols.
- **FSx for OpenZFS:** Best suited to workloads that need NFS with OpenZFS features such as snapshots and cloning.

## Key Takeaways
- EFS provides elastic, shared file storage for workloads that need concurrent file access.
- EFS performance and cost depend on the selected performance mode, throughput mode, and storage class.
- Amazon FSx offers purpose-built managed file systems for Windows, high-performance computing, NetApp ONTAP, and OpenZFS workloads.
- Choose a storage service based on operating-system compatibility, protocol, performance, availability, data-management features, and total cost.
