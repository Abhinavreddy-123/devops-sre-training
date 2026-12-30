# AWS Advanced VPC --- Virtual Private Networks (VPNs)

**Learning date:** 30 December 2026

## 1. Protecting VPC Networking with VPNs

A Virtual Private Network (VPN) creates an encrypted connection over an
untrusted network, such as the public internet. AWS VPN services are
commonly used to connect an on-premises network or an individual remote
user to resources inside an Amazon Virtual Private Cloud (VPC).

### Why use a VPN?

-   **Confidentiality:** Encrypts data while it travels across the
    network.
-   **Integrity:** Helps protect data from undetected modification in
    transit.
-   **Authentication:** Verifies the endpoints participating in the VPN
    connection.
-   **Private connectivity:** Allows authorized users or networks to
    access private VPC resources without exposing those resources
    directly to the internet.

A VPN protects traffic in transit. It does not automatically secure
applications, instances, or data inside the VPC. Continue to use
security groups, network ACLs, routing controls, identity permissions,
and host-level security.

### Main AWS VPN options

  -----------------------------------------------------------------------
  VPN option                          Typical purpose
  ----------------------------------- -----------------------------------
  AWS Site-to-Site VPN                Connects an on-premises or remote
                                      network to an AWS VPC.

  AWS Client VPN                      Connects individual users or
                                      devices to AWS and/or on-premises
                                      networks.

  VPN CloudHub                        Connects multiple remote sites
                                      through an AWS Virtual Private
                                      Gateway.

  Third-party VPN                     Uses compatible third-party network
                                      appliances or software to establish
                                      VPN connectivity.
  -----------------------------------------------------------------------

## 2. AWS Site-to-Site VPN

AWS Site-to-Site VPN creates an encrypted connection between a network
outside AWS (such as a corporate data centre) and an Amazon VPC. It
commonly uses IP Security (IPsec) tunnels over the internet.

### 2.1 Main components

**Virtual Private Gateway (VGW)** - A VPN concentrator attached to a
VPC. - Acts as the AWS-side endpoint for a Site-to-Site VPN when using a
virtual private gateway. - Supports connectivity between the VPC and a
customer network.

**Customer Gateway (CGW)** - An AWS resource representing the
customer-side gateway. - Stores information about the customer gateway
device, such as its public IP address and routing configuration. - The
customer gateway device must support the VPN configuration and routing
requirements.

**Customer gateway device** - The actual on-premises router, firewall,
or VPN appliance. - Establishes the IPsec tunnels to the AWS VPN
endpoint. - Must be configured with compatible encryption,
authentication, and routing settings.

**Site-to-Site VPN connection** - Connects the customer gateway to the
AWS-side VPN endpoint. - AWS Site-to-Site VPN typically provides two
IPsec tunnels for high availability. - Configure the customer device to
support both tunnels and the recommended failover behavior.

### 2.2 How Site-to-Site VPN works

1.  Create or select a Virtual Private Gateway, or use an appropriate
    Transit Gateway design.
2.  Create a Customer Gateway resource containing the customer gateway's
    public IP address and routing information.
3.  Create the Site-to-Site VPN connection between the AWS-side gateway
    and Customer Gateway.
4.  Download the vendor-specific configuration file provided by AWS.
5.  Configure the customer gateway device using the supplied tunnel
    settings.
6.  Configure routing so traffic for the VPC and customer network uses
    the VPN.
7.  Verify tunnel status and test connectivity.

### 2.3 Routing options

Site-to-Site VPN supports two main routing approaches:

**Static routing** - You manually specify the network routes that should
be reachable through the VPN. - Suitable for relatively simple and
stable network topologies. - Route changes must be maintained manually.

**Dynamic routing (BGP)** - Uses Border Gateway Protocol (BGP) to
exchange route information between the customer gateway and AWS. - Can
dynamically advertise and learn routes. - Useful for larger or changing
networks and resilient multi-tunnel designs. - The customer gateway
device must support BGP.

The VPC route tables must also contain the appropriate routes to direct
traffic toward the VPN gateway or Transit Gateway.

### 2.4 High availability

-   AWS Site-to-Site VPN provides two IPsec tunnels per VPN connection.
-   Both tunnels should be configured on the customer gateway device.
-   Tunnel redundancy helps maintain connectivity if one tunnel becomes
    unavailable.
-   For stronger resilience, consider redundant customer gateway devices
    and independent internet connections where appropriate.

## 3. AWS Client VPN

AWS Client VPN is a managed, client-based VPN service that allows
individual users to securely connect to AWS resources and, when
configured, on-premises networks. It is useful for remote employees,
administrators, and developers who need access to private resources.

### 3.1 Main components

**Client VPN endpoint** - The managed endpoint to which users connect. -
Configured with authentication, networking, and connection settings.

**Client VPN client** - Software installed on a user's computer or
device. - Establishes the VPN connection to the Client VPN endpoint. -
AWS provides a compatible client, and supported OpenVPN-based clients
can also be used.

**Target network association** - Associates a Client VPN endpoint with a
subnet in a VPC. - Provides the network path from connected clients into
the VPC. - For availability, associate the endpoint with subnets in
multiple Availability Zones where appropriate.

**Authorization rules** - Control which users or groups are allowed to
access specified destination networks. - Work together with
authentication and network routing.

**Routes** - Define the destination networks that clients can reach
through the VPN endpoint. - Routes are associated with target network
associations.

### 3.2 Authentication methods

AWS Client VPN supports authentication approaches including:

-   **Active Directory authentication:** Uses an Active Directory-based
    identity source.
-   **Mutual authentication:** Uses certificates to authenticate
    clients.
-   **Federated authentication:** Integrates with a supported identity
    provider using SAML-based authentication.

Choose the method that matches the organization's identity and
access-management requirements.

### 3.3 How Client VPN works

1.  Create a Client VPN endpoint and configure its client IPv4 CIDR
    range.
2.  Configure the required server certificate and authentication method.
3.  Associate one or more target subnets in the VPC.
4.  Add routes for the destination networks clients need to access.
5.  Create authorization rules that permit the appropriate users or
    groups to access those networks.
6.  Download and distribute the client configuration file.
7.  Users connect using a compatible VPN client and access authorized
    resources.

### 3.4 Client VPN security considerations

-   Use strong authentication and appropriate identity controls.
-   Grant access only to the destination networks users need.
-   Use security groups to control traffic to VPC resources.
-   Review connection logs for auditing and troubleshooting.
-   Avoid overlapping client CIDR ranges with networks that clients need
    to access.
-   Plan subnet associations, routes, and authorization rules together.

## 4. VPN CloudHub

AWS VPN CloudHub is an architecture that allows multiple remote sites to
communicate with one another through AWS.

It uses a Virtual Private Gateway and multiple Site-to-Site VPN
connections. Each remote site connects to the same Virtual Private
Gateway, and dynamic routing with BGP is commonly used to exchange
routes.

### Example architecture

Imagine an organization with: - A head office in Hyderabad. - A branch
office in Bengaluru. - A branch office in Delhi. - An AWS VPC hosting
shared applications.

Each office establishes a Site-to-Site VPN connection to the same
Virtual Private Gateway. With suitable routing configuration, the
offices can exchange traffic through the AWS VPN infrastructure.

### How VPN CloudHub works

1.  Create a Virtual Private Gateway and attach it to the VPC.
2.  Create a Customer Gateway for each remote site.
3.  Create a separate Site-to-Site VPN connection for each site.
4.  Configure each customer gateway device to establish its VPN tunnels.
5.  Use BGP to exchange routes between the remote sites and AWS.
6.  Configure routing so authorized site-to-site traffic can pass
    through the Virtual Private Gateway.

### Benefits

-   Connects multiple remote offices without requiring a direct VPN
    between every pair of sites.
-   Provides a central AWS-based connectivity point.
-   Can support communication between remote sites and the VPC.
-   Can reduce the complexity of a fully connected mesh of VPN
    connections.

### Important considerations

-   VPN CloudHub is based on Site-to-Site VPN connections through a
    Virtual Private Gateway.
-   Dynamic routing with BGP is generally used for exchanging routes
    between sites.
-   Each site needs suitable routing and addressing configuration.
-   VPN CloudHub is not the same as AWS Transit Gateway, which provides
    a broader hub-and-spoke network architecture.

## 5. Third-Party VPN

AWS supports VPN connectivity using third-party network appliances and
software, including compatible virtual appliances deployed in an EC2
instance or physical devices in an external network.

A third-party VPN solution may be useful when an organization: - Already
uses a particular firewall or VPN vendor. - Needs a specialized
network-security feature. - Wants to maintain a consistent VPN platform
across cloud and on-premises environments. - Requires a topology or
configuration not covered by its preferred AWS-managed VPN design.

### Common deployment approaches

**VPN appliance in an EC2 instance** - Deploy a compatible virtual
network appliance from an AWS Marketplace offering or vendor image. -
Configure it as a VPN endpoint inside the VPC. - Configure routing,
security groups, and network interfaces according to the vendor's
instructions.

**On-premises third-party VPN device** - Use an existing router or
firewall as the customer gateway device for AWS Site-to-Site VPN. -
Configure it using the AWS-provided vendor-specific configuration. -
Verify that its software version and features support the required VPN
parameters.

### Important considerations

-   Confirm compatibility with AWS VPN requirements and supported IPsec
    parameters.
-   Plan routing, high availability, and failover.
-   Review licensing and support costs.
-   Secure management interfaces and keep appliance software updated.
-   Ensure security groups, network ACLs, and route tables permit only
    required traffic.

## 6. Comparison: Site-to-Site VPN vs Client VPN vs VPN CloudHub

  -----------------------------------------------------------------------
  Feature           Site-to-Site VPN  Client VPN        VPN CloudHub
  ----------------- ----------------- ----------------- -----------------
  Main connection   Network to        Individual client Multiple remote
                    network           to network        sites through AWS

  Typical users     Offices and data  Remote employees  Organizations
                    centres           and               with multiple
                                      administrators    branches

  Common protocol   IPsec             OpenVPN-based     IPsec
                                      client            Site-to-Site VPN
                                      connectivity      

  AWS-side          VGW or Transit    Client VPN        Virtual Private
  component         Gateway           endpoint          Gateway

  Routing           Static or BGP     Client VPN routes Commonly BGP
                                      and authorization 
                                      rules             

  Main purpose      Hybrid network    Secure remote     Inter-site
                    connectivity      user access       connectivity
                                                        through AWS
  -----------------------------------------------------------------------

## Quick revision

-   **VPN:** Creates an encrypted connection over an untrusted network.
-   **Site-to-Site VPN:** Connects an external network to an AWS VPC
    using IPsec tunnels.
-   **Virtual Private Gateway:** AWS-side VPN gateway attached to a VPC
    in a VGW-based design.
-   **Customer Gateway:** AWS resource representing the customer-side
    VPN gateway; the actual device establishes the tunnel.
-   **Two IPsec tunnels:** Site-to-Site VPN provides tunnel redundancy.
-   **Static routing:** Routes are manually configured.
-   **BGP:** Dynamically exchanges route information.
-   **Client VPN:** Managed remote-access VPN for individual users.
-   **VPN CloudHub:** Connects multiple remote sites through a Virtual
    Private Gateway.
-   **Third-party VPN:** Uses compatible vendor appliances or software
    for VPN connectivity.
