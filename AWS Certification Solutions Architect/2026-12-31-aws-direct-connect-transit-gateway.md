# AWS Networking — Direct Connect, Direct Connect Gateways, and Transit Gateway

**Learning date:** 31 December 2026

## 1. AWS Direct Connect

AWS Direct Connect (DX) establishes a dedicated network connection from an organization's premises or data centre to AWS. Instead of sending traffic over the public internet, traffic travels through a Direct Connect location and an AWS partner or network provider.

### Why use Direct Connect?
- **Consistent performance:** Offers a more predictable network path than internet-based connectivity.
- **Private connectivity:** Traffic uses a dedicated connection rather than the public internet.
- **Potentially lower data-transfer costs:** Depends on connection type, Region, and traffic volume.
- **Hybrid cloud connectivity:** Connects on-premises data centres and offices to AWS.
- **High throughput:** Useful for large data transfers, backups, and hybrid applications.

Direct Connect does not automatically encrypt traffic. If encryption in transit is required, use MACsec where supported or an IPsec VPN over the Direct Connect connection.

### Connection types

**Dedicated connection**
- A physical Ethernet connection provisioned for one customer.
- Requested through AWS at a supported Direct Connect location.

**Hosted connection**
- Provided by an AWS Direct Connect Partner over its existing infrastructure.
- The partner allocates the connection and manages provisioning with the customer.

### Virtual interfaces (VIFs)

A virtual interface determines the type of AWS connectivity carried over a Direct Connect connection.

| VIF type | Purpose |
|---|---|
| Private VIF | Connects to private VPC resources through a Virtual Private Gateway or Direct Connect Gateway. |
| Public VIF | Provides access to supported AWS public services using public IP addressing and AWS public prefixes. It is not general-purpose internet access. |
| Transit VIF | Connects to a Direct Connect Gateway for access to Transit Gateway-based networks. |

**Private VIF:** Used to access private IP addresses in a VPC.

**Public VIF:** Used to access supported AWS public service endpoints, such as public S3 endpoints.

**Transit VIF:** Used with a Direct Connect Gateway to reach a Transit Gateway and networks attached to it.

### Link Aggregation Groups (LAGs)

A LAG combines multiple Direct Connect connections into one logical connection using Link Aggregation Control Protocol (LACP).

Benefits:
- Increases aggregate bandwidth.
- Provides connection-level resilience.
- Simplifies management of multiple physical connections.

Connections in a LAG must meet AWS requirements for location, speed, and configuration. A LAG does not eliminate the need to plan for independent failure domains. For stronger resilience, consider connections across separate Direct Connect locations.

### Direct Connect resiliency

Resiliency designs can range from a single connection for development or test environments to multiple connections across separate locations for critical production workloads. Consider failures of individual connections, customer devices, provider infrastructure, and Direct Connect locations. A Site-to-Site VPN can also serve as a backup path when routing and failover are configured appropriately.

## 2. AWS Direct Connect Gateway

A Direct Connect Gateway (DXGW) is a globally available resource that allows a Direct Connect connection to reach VPCs in different AWS Regions through supported gateway associations. It helps connect on-premises networks to multiple VPCs without requiring a separate Direct Connect connection for every VPC.

### Why use a Direct Connect Gateway?
- Connect a Direct Connect connection to VPCs in multiple AWS Regions.
- Centralize private connectivity from an on-premises network.
- Reduce the need to manage separate Direct Connect connections for each VPC.
- Support connectivity to Virtual Private Gateways and, through a Transit VIF, Transit Gateways.

### Direct Connect Gateway with a Virtual Private Gateway

1. Create a Direct Connect Gateway.
2. Create a private VIF on the Direct Connect connection.
3. Associate the private VIF with the Direct Connect Gateway.
4. Associate the Direct Connect Gateway with a Virtual Private Gateway attached to a VPC.
5. Configure BGP and VPC routing so the on-premises network and VPC can exchange traffic.

This design is useful for connecting an on-premises network to VPCs across multiple Regions.

### Direct Connect Gateway with Transit Gateway

1. Connect the Direct Connect connection to a Transit VIF.
2. Associate the Transit VIF with a Direct Connect Gateway.
3. Associate the Direct Connect Gateway with a Transit Gateway.
4. Configure allowed prefixes and Transit Gateway route tables.
5. Configure on-premises BGP routing and the required VPC routes.

This design provides access to multiple VPCs connected to the Transit Gateway.

### Important considerations
- A Direct Connect Gateway does not automatically provide unrestricted connectivity between every attached network.
- Allowed prefixes and routing configurations determine which networks can be advertised and reached.
- Gateway associations have supported combinations and constraints; check current AWS documentation when designing a deployment.
- A Direct Connect Gateway does not itself provide encryption.

## 3. AWS Transit Gateway

AWS Transit Gateway is a managed network transit hub that connects multiple VPCs and on-premises networks. Instead of creating many individual connections between VPCs, an organization can connect them to a central Transit Gateway.

### Why use Transit Gateway?
- Centralized network connectivity.
- Simplified VPC-to-VPC communication.
- Connectivity to on-premises networks through VPN or Direct Connect.
- Centralized routing using Transit Gateway route tables.
- Network segmentation through separate route tables and association/propagation controls.

### Main components

**Transit Gateway:** The central network hub. It supports attachments from VPCs, VPN connections, Direct Connect Gateways, and other supported network resources.

**Transit Gateway attachment:** Connects a supported network resource to the Transit Gateway. A VPC attachment uses selected subnets in the VPC to provide connectivity.

**Transit Gateway route table:** Determines how traffic is forwarded between attachments. Routes can be added manually or learned through route propagation.

**Association:** Associates an attachment with a Transit Gateway route table. It determines which route table is used for traffic arriving from that attachment.

**Propagation:** Allows routes from an attachment to be automatically advertised into a Transit Gateway route table. Propagation and association are separate concepts.

### How Transit Gateway works
1. Create a Transit Gateway.
2. Create attachments for the VPCs and other networks that need connectivity.
3. Associate each attachment with the appropriate Transit Gateway route table.
4. Enable route propagation or add static routes as required.
5. Configure VPC subnet route tables to send relevant traffic to the Transit Gateway.
6. Verify that security groups, network ACLs, and network firewalls allow the required traffic.

### Route tables and network segmentation

Transit Gateway route tables control which attachments can communicate. For example, an organization may have production, development, shared-services VPCs, and an on-premises network. Separate route tables can restrict development from reaching production while allowing both environments to access approved shared services.

This is a routing control. Security groups, network ACLs, and other security controls should still be used.

### Transit Gateway vs VPC peering

| Feature | VPC Peering | Transit Gateway |
|---|---|---|
| Connectivity model | Direct connection between two VPCs | Hub-and-spoke |
| Scaling | Many peerings may be needed as VPC count grows | VPCs connect to a central hub |
| Transitive routing | Not supported | Supported through configured attachments and route tables |
| Centralized routing | Limited | Supported with Transit Gateway route tables |
| Typical use | Simple connectivity between a small number of VPCs | Larger multi-VPC and hybrid networks |

VPC peering is non-transitive: if VPC A peers with VPC B, and VPC B peers with VPC C, this does not automatically allow VPC A to communicate with VPC C through VPC B. Transit Gateway can provide transitive routing when attachments and route tables are configured to allow it.

## 4. Direct Connect vs Direct Connect Gateway vs Transit Gateway

| Service | Main role | Key idea |
|---|---|---|
| AWS Direct Connect | Dedicated network connectivity from premises to AWS | The physical/private network connection |
| Direct Connect Gateway | Connects Direct Connect to supported gateway resources across Regions | Extends and centralizes Direct Connect connectivity |
| Transit Gateway | Central hub for VPCs and external networks | Routes traffic among connected networks |

These services can be used together. For example, an on-premises data centre can connect to AWS through Direct Connect, use a Transit VIF and Direct Connect Gateway, and reach multiple VPCs attached to a Transit Gateway.

## Quick revision
- **Direct Connect:** Dedicated network connection from an on-premises location to AWS.
- **Private VIF:** Private connectivity to VPC resources through supported gateways.
- **Public VIF:** Connectivity to supported AWS public service endpoints.
- **Transit VIF:** Connects Direct Connect to a Direct Connect Gateway for Transit Gateway access.
- **LAG:** Combines multiple Direct Connect links into one logical connection.
- **Direct Connect Gateway:** Connects Direct Connect to supported VPC gateway resources across Regions.
- **Transit Gateway:** Central hub for VPCs and external networks.
- **Association:** Selects the Transit Gateway route table used by an attachment.
- **Propagation:** Adds routes learned from an attachment into a Transit Gateway route table.
- **VPC peering:** Direct, non-transitive connectivity between two VPCs.
