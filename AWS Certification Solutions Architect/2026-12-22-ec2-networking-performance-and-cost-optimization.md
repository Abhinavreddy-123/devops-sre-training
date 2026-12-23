# AWS Learning Notes — 22 December 2026

## EC2 Networking and Performance

### 1. Configuring an Elastic Network Interface (ENI)
- An Elastic Network Interface (ENI) is a virtual network interface that can be attached to an EC2 instance in a VPC.
- It can have a primary private IPv4 address, additional private IPv4 addresses, an associated Elastic IP address, IPv6 addresses, and security groups.
- ENIs are associated with a subnet and Availability Zone. They can be detached from one instance and attached to another instance in the same Availability Zone, subject to instance and attachment limits.
- ENIs are useful for separating management and application traffic, maintaining network identity during instance replacement, and building network appliances.

### 2. Assigning a Static IPv4 Address with an Elastic IP (EIP)
- An Elastic IP address is a static, public IPv4 address allocated to an AWS account.
- It can be associated with an EC2 instance or an ENI, allowing the public address to remain the same when the underlying instance changes.
- This is useful when a service, DNS record, or external system must continue to reach a known public IP address.
- Elastic IP addresses are subject to AWS pricing rules. Release addresses when they are no longer required, and review charges for allocated addresses that are not associated with a running resource.

### 3. Dual-Homing EC2 Instances
- Dual-homing means configuring an instance with more than one network interface, typically connected to separate subnets or networks.
- Separate interfaces can be used for different traffic types, such as public-facing application traffic and private management traffic.
- This can help isolate network paths and apply different security groups and routing policies.
- Routing, source/destination checks, operating-system network configuration, and security rules must be planned carefully to avoid asymmetric routing or unintended exposure.

### 4. Improving Performance with EC2 Placement Groups
Placement groups influence how EC2 instances are physically placed within AWS infrastructure.

- **Cluster placement group:** Places instances close together in a single Availability Zone to support low-latency, high-throughput communication. Common for tightly coupled HPC workloads.
- **Spread placement group:** Places a small number of instances across distinct underlying hardware to reduce the risk of correlated hardware failure.
- **Partition placement group:** Divides instances into logical partitions, with each partition using separate sets of racks. Useful for large distributed systems such as Hadoop, Kafka, and Cassandra.
- Select a strategy based on whether the priority is network performance, fault isolation, or partition-level separation. Placement groups have instance-type and capacity considerations.

### 5. AWS Outposts for Localized Compute
- AWS Outposts brings AWS infrastructure and services to a customer's on-premises location.
- It supports workloads that need low-latency access to local systems, local data processing, or data residency within a facility.
- Outposts provides a consistent AWS operational experience while connecting to an AWS Region for management and service integration.
- Customers are responsible for their site facilities, power, cooling, and network connectivity, while AWS manages the Outposts infrastructure.

### 6. Enhanced Networking for EC2
- Enhanced networking provides higher packet-per-second performance, lower latency, and lower CPU overhead than traditional virtual networking.
- **ENA (Elastic Network Adapter)** is used by many EC2 instance types to provide high network performance.
- **EFA (Elastic Fabric Adapter)** supports workloads that require high-performance, low-latency communication, including supported HPC and machine-learning workloads.
- Supported instance types, operating systems, drivers, and AMIs are required. Check instance documentation before enabling or selecting enhanced networking.

## EC2 Cost and Price Optimization

### 7. Reserved Instances and Capacity Reservations
- **Reserved Instances (RIs)** provide a billing discount in exchange for committing to a specified usage term, commonly one or three years.
- Standard RIs generally offer larger discounts but less flexibility; Convertible RIs allow exchanges for configurations that meet AWS exchange requirements.
- Regional RIs primarily provide a billing discount, while Zonal RIs also provide a capacity reservation in a specific Availability Zone.
- **On-Demand Capacity Reservations** reserve compute capacity for matching EC2 instances in a chosen Availability Zone. A Capacity Reservation by itself does not provide an RI-style discount.
- RIs and Capacity Reservations solve different problems: discounted predictable usage versus assurance that capacity is available.

### 8. Savings Plans
- Savings Plans provide lower prices in exchange for committing to a consistent amount of eligible compute spend per hour for a one- or three-year term.
- **Compute Savings Plans** offer the greatest flexibility across eligible EC2 instance families, sizes, operating systems, tenancy, and supported compute services.
- **EC2 Instance Savings Plans** offer a larger discount in exchange for a commitment to a particular instance family in a selected Region.
- Savings Plans apply automatically to eligible usage. Unused commitment does not roll over, so analyze historical usage before committing.

### 9. Dedicated Hosts and Dedicated Instances
- **Dedicated Hosts** provide a physical server dedicated to one customer and give visibility into host-level placement. They can help meet licensing requirements tied to physical sockets or cores.
- **Dedicated Instances** run on hardware dedicated to a single customer, but do not provide the same host-level visibility and control as Dedicated Hosts.
- Both options can support isolation requirements, but they differ in licensing, placement control, and billing.
- Choose based on compliance and software-licensing requirements rather than assuming dedicated tenancy is automatically more cost-effective.

### 10. Purchasing Spot Instances
- Spot Instances use spare EC2 capacity and can offer substantial discounts compared with On-Demand prices.
- AWS can interrupt Spot Instances when it needs the capacity back or when Spot capacity conditions change.
- Spot is suitable for fault-tolerant, flexible workloads such as batch processing, CI/CD jobs, data analysis, and stateless distributed tasks.
- Design for interruption: checkpoint work, use multiple instance types and Availability Zones where appropriate, and respond to interruption notices. Avoid relying on Spot for workloads that cannot tolerate interruption.

### 11. Reducing Spend with AWS Compute Optimizer
- AWS Compute Optimizer analyzes resource configuration and utilization metrics to generate rightsizing and optimization recommendations.
- It can help identify over-provisioned or under-provisioned EC2 instances and provide recommendations for supported resources and services.
- Recommendations may include alternative instance types and estimated performance or cost implications.
- Review utilization patterns, workload seasonality, memory metrics where available, and application performance before applying a recommendation. Recommendations should be validated rather than applied blindly.

## Key Takeaways
- EC2 networking features help control traffic paths, preserve network identities, improve isolation, and increase network performance.
- Placement groups and Outposts address specialized performance, resilience, and locality requirements.
- Cost optimization depends on matching the pricing model to workload predictability and interruption tolerance.
- Use Compute Optimizer and actual utilization data to guide rightsizing and purchasing decisions.
