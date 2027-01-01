# AWS VPC Networking and IAM — Traffic Controls, Monitoring, and Identity

**Learning date:** 1 January 2027

# Part 1: VPC Networking and Traffic Monitoring

## 1. Blocking Bad IP Addresses Using Network ACLs (NACLs)

A Network Access Control List (NACL) is a stateless network traffic filter associated with one or more subnets in a VPC. NACLs can allow or deny inbound and outbound traffic based on IP address ranges, protocol, and port ranges.

### Blocking an IP address
1. Open the VPC console and select **Network ACLs**.
2. Select the NACL associated with the target subnet.
3. Add an inbound or outbound rule with the action **Deny**, depending on the traffic direction to block.
4. Enter the unwanted IPv4 address as a `/32` CIDR, such as `203.0.113.25/32`, or use the appropriate IPv6 CIDR.
5. Select the protocol and port range, or all traffic if the intention is to block all traffic from that address.
6. Give the rule a number that is evaluated before broader matching allow rules.
7. Save and test the behavior.

### NACL rule evaluation
- Rules are evaluated in ascending numerical order, starting with the lowest rule number.
- The first matching rule determines whether traffic is allowed or denied.
- If no rule matches, traffic is denied by the implicit `*` rule.
- Inbound and outbound rules are evaluated separately.
- Because NACLs are stateless, return traffic must be explicitly permitted in the opposite direction, including required ephemeral ports.

### NACLs vs security groups

| Feature | Network ACL | Security Group |
|---|---|---|
| Scope | Subnet | Network interface/resource |
| State | Stateless | Stateful |
| Allow rules | Yes | Yes |
| Deny rules | Yes | No explicit deny rules |
| Rule evaluation | Lowest numbered matching rule first | All applicable rules are evaluated |
| Return traffic | Must be allowed by opposite-direction rules | Automatically allowed for tracked connections |

Use security groups for resource-level access control and NACLs for subnet-level traffic filtering.

## 2. Logging VPC Traffic Using VPC Flow Logs

VPC Flow Logs capture information about IP traffic going to and from network interfaces in a VPC. They are useful for troubleshooting connectivity, identifying unexpected traffic, investigating rejected connections, understanding traffic patterns, and supporting security monitoring.

### Flow Log capture levels
- **VPC:** Captures traffic for network interfaces in the VPC.
- **Subnet:** Captures traffic for network interfaces in the selected subnet.
- **Network interface (ENI):** Captures traffic for a specific network interface.

### Flow Log destinations
Flow Logs can publish records to supported destinations, including:
- Amazon CloudWatch Logs.
- Amazon S3.
- Amazon Data Firehose.

### Common Flow Log record fields

| Field | Meaning |
|---|---|
| `version` | Flow Logs record format version. |
| `account-id` | AWS account ID associated with the record. |
| `interface-id` | Network interface ID. |
| `srcaddr` | Source address. |
| `dstaddr` | Destination address. |
| `srcport` | Source port. |
| `dstport` | Destination port. |
| `protocol` | IANA protocol number. |
| `packets` | Number of packets in the flow. |
| `bytes` | Number of bytes in the flow. |
| `start` / `end` | Start and end times of the aggregation interval. |
| `action` | `ACCEPT` or `REJECT`. |
| `log-status` | Status such as `OK`, `NODATA`, or `SKIPDATA`. |

Custom formats can include additional supported fields.

### ACCEPT and REJECT
- **ACCEPT:** Traffic was permitted by the relevant network controls.
- **REJECT:** Traffic was rejected by a security group, network ACL, or another applicable control.

A `REJECT` record can help identify blocked traffic. An `ACCEPT` record can help investigate traffic that was permitted.

### Creating VPC Flow Logs
1. Open the VPC console.
2. Select the VPC, subnet, or network interface.
3. Choose the option to create a Flow Log.
4. Select accepted, rejected, or all traffic.
5. Choose the destination.
6. Configure the IAM permissions and destination settings required for delivery.
7. Create the Flow Log and inspect records after delivery begins.

### Important limitations
- Flow Logs are not real-time packet captures.
- They do not capture packet payloads.
- Records are aggregated and delivered after a delay.
- Some traffic types or metadata may not be captured in every situation.
- Flow Logs provide visibility but do not themselves block traffic.

## 3. Capturing Traffic with VPC Traffic Mirroring

VPC Traffic Mirroring copies network traffic from an Elastic Network Interface (ENI) and sends the mirrored traffic to a monitoring or analysis appliance. It is useful for deep packet inspection, network intrusion detection, security monitoring, and packet-level troubleshooting.

### Main components

**Mirror source:** The ENI from which traffic is copied.

**Mirror target:** The destination that receives mirrored traffic. Supported targets include a network interface or a Network Load Balancer-based target configuration.

**Mirror filter:** Defines which traffic is mirrored. Rules can filter by direction, protocol, source/destination CIDR, and port ranges.

**Mirror session:** Connects a mirror source to a mirror target and filter. It defines settings such as session number and optional packet-length configuration.

### How Traffic Mirroring works
1. Identify the ENI whose traffic needs inspection.
2. Configure a mirror target for the monitoring appliance.
3. Create a mirror filter to select traffic of interest.
4. Create a Traffic Mirror Session using the source, target, and filter.
5. Configure the monitoring appliance to receive and analyze mirrored packets.

### Traffic Mirroring vs VPC Flow Logs

| Feature | VPC Flow Logs | VPC Traffic Mirroring |
|---|---|---|
| Data captured | Flow metadata | Copies of network packets |
| Packet payload | No | Can be included in mirrored packets, subject to configuration |
| Main purpose | Traffic visibility and troubleshooting | Deep inspection and packet analysis |
| Typical destination | CloudWatch Logs, S3, Firehose | Monitoring/analysis target |
| Operational overhead | Generally lower | Requires target capacity and packet-analysis infrastructure |

Use Flow Logs for broad traffic visibility. Use Traffic Mirroring when packet-level inspection is required.

## 4. IPv6 Egress-Only Internet Gateway

An egress-only Internet Gateway (EIGW) allows resources in a VPC to initiate outbound IPv6 communication with the internet while preventing the internet from initiating new inbound connections through that gateway.

Key points:
- Used for outbound-initiated IPv6 internet communication.
- Prevents unsolicited inbound IPv6 connections.
- Does not perform network address translation.
- Must be added as a route target in the relevant subnet route table.
- It is not used for IPv4 traffic.

Example route:

| Destination | Target |
|---|---|
| `::/0` | Egress-only Internet Gateway |

A resource can initiate an outbound connection and receive response traffic for that connection. An unrelated inbound connection from the internet is not allowed through the egress-only gateway.

## 5. NAT Gateway

A Network Address Translation (NAT) Gateway allows instances in a private subnet to initiate connections to external services, such as software repositories or public APIs, without allowing those external systems to initiate connections to the instances.

### Public NAT Gateway
- Created in a public subnet.
- Uses an Elastic IP address for internet connectivity.
- Requires a route from the public subnet to an Internet Gateway.
- Private subnet route tables send internet-bound IPv4 traffic to the NAT Gateway.

Example private subnet route table:

| Destination | Target |
|---|---|
| VPC CIDR | local |
| `0.0.0.0/0` | NAT Gateway |

Example public subnet route table:

| Destination | Target |
|---|---|
| VPC CIDR | local |
| `0.0.0.0/0` | Internet Gateway |

### Private NAT Gateway
- Used for communication with other private networks, such as networks connected through a Transit Gateway or Virtual Private Gateway.
- Does not provide direct internet access.
- Does not use an Internet Gateway for internet connectivity.

### NAT Gateway characteristics
- NAT Gateway is a managed AWS service.
- It is highly available within its Availability Zone.
- For resilient designs, create NAT Gateways in multiple Availability Zones and route each private subnet through a NAT Gateway in the same Availability Zone where practical.
- NAT Gateways support IPv4 address translation; they are not a replacement for an IPv6 egress-only Internet Gateway.
- NAT Gateways incur hourly and data-processing charges.

### NAT Gateway vs Internet Gateway vs Egress-Only Internet Gateway

| Feature | Internet Gateway | NAT Gateway | Egress-Only Internet Gateway |
|---|---|---|---|
| Main use | Internet connectivity for VPC resources | Outbound-initiated IPv4 access from private subnets | Outbound-initiated IPv6 internet access |
| Address family | IPv4 and IPv6 | IPv4 | IPv6 |
| Allows new inbound internet connections | Possible when routes and security controls allow | No unsolicited inbound connections to private instances | No unsolicited inbound connections |
| Performs NAT | Provides IPv4 address translation for instances with public IPv4 addresses; routes IPv6 | Yes, for IPv4 | No |
| Typical route | `0.0.0.0/0` and/or `::/0` | `0.0.0.0/0` from private subnet | `::/0` |

# Part 2: AWS Identity Services and IAM

## 6. AWS Directory Service

AWS Directory Service provides managed directory options that allow AWS resources and applications to use directory-based identity and access management. A directory stores information about users, groups, computers, and other resources, and can support authentication and centralized identity administration.

### Main directory options

**AWS Managed Microsoft AD**
- A managed Microsoft Active Directory service hosted by AWS.
- Supports Microsoft Active Directory features and domain-join scenarios.
- Useful for organizations that need managed Active Directory in AWS or integration with an existing environment.

**AD Connector**
- A directory gateway/proxy that connects AWS applications and services to an existing on-premises Microsoft Active Directory.
- Does not store directory data itself.
- Allows users to use existing on-premises AD credentials with supported AWS services.

**Simple AD**
- A standalone, Samba-based directory service compatible with a subset of Microsoft Active Directory features.
- Can be useful for simpler directory requirements.
- It is not a full Microsoft Active Directory deployment.

### Common use cases
- Join Amazon EC2 Windows instances to a domain.
- Provide directory-based authentication to supported AWS applications.
- Support centralized user and group management.
- Integrate AWS workloads with an existing corporate directory.

## 7. AWS IAM Identity Center

AWS IAM Identity Center helps centrally manage workforce access to multiple AWS accounts and supported applications. It provides users with a single sign-on experience and centralized permission assignment.

### Main features
- Centralized access management across multiple AWS accounts.
- Single sign-on to supported applications.
- Integration with an identity source.
- Permission sets for defining users' access to AWS accounts.
- Support for multi-account environments.

### Identity sources
IAM Identity Center can use supported identity sources, such as:
- The built-in Identity Center directory.
- Active Directory through supported integration.
- An external identity provider using supported federation standards.

### Permission sets
A permission set defines the level of access a user or group receives in an AWS account. Examples include:
- **ReadOnlyAccess:** For users who need to view resources.
- **PowerUserAccess:** For users who need broad service access without full IAM administration.
- **Custom permission set:** Contains a least-privilege policy for a specific job role.

When a permission set is assigned to a user or group for an AWS account, IAM Identity Center provisions the corresponding IAM role in that account.

### How IAM Identity Center works
1. Configure an identity source.
2. Add or synchronize users and groups.
3. Create permission sets.
4. Assign users or groups to AWS accounts and permission sets.
5. Users sign in through the access portal.
6. Users select an account and role to obtain temporary credentials for AWS access.

### IAM Identity Center vs IAM

| Feature | IAM | IAM Identity Center |
|---|---|---|
| Main purpose | Manage access to AWS resources | Centrally manage workforce access across AWS accounts and applications |
| Typical identity | IAM users, groups, roles, and federated identities | Workforce users and groups |
| Multi-account access | Can be configured with roles and federation | Centralized account assignments and permission sets |
| Credentials | IAM users can have long-term credentials; roles provide temporary credentials | Uses federated/temporary access workflows |
| Typical use | Workload permissions and AWS resource access | Employee and administrator access across an AWS organization |

## 8. Troubleshooting Overlapping IAM Policies

AWS IAM evaluates multiple applicable identity-based and resource-based policies to determine whether a request is allowed.

### Core IAM evaluation principles
- By default, access is denied (implicit deny).
- An applicable explicit **Deny** overrides an applicable **Allow**.
- An Allow is effective only when no applicable explicit Deny blocks the request and all other policy controls permit it.
- Permissions boundaries, session policies, SCPs, and resource-based policies can affect the final result.
- A policy attached to a user, group, or role does not automatically override restrictions imposed by another applicable policy layer.

### Common policy types

**Identity-based policies:** Attached to IAM users, groups, or roles. Define which actions the identity can perform on which resources.

**Resource-based policies:** Attached to resources such as S3 buckets, SQS queues, or KMS keys. Define which principals can access the resource and under what conditions.

**Permissions boundaries:** Set the maximum permissions an IAM user or role can receive from identity-based policies. They do not grant permissions by themselves.

**Service Control Policies (SCPs):** Set maximum available permissions for accounts in an AWS Organizations organization. They do not grant permissions by themselves; an applicable SCP restriction can prevent an action even when an identity-based policy allows it.

**Session policies:** Can restrict the permissions available to a role session. They do not grant permissions beyond what the role and other applicable controls permit.

### Example: Explicit Deny overrides Allow

Suppose a role has this identity-based policy:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::example-bucket/*"
}
```

A second applicable policy contains:

```json
{
  "Effect": "Deny",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::example-bucket/private/*"
}
```

Result:
- The role can read objects in the bucket where no other restriction applies.
- The role cannot read objects under the `private/` prefix because the explicit Deny takes precedence.

### Troubleshooting checklist
1. Identify the exact principal making the request.
2. Identify the action and resource ARN involved.
3. Check all identity-based policies attached to the user or role.
4. Check resource-based policies on the target resource.
5. Look for explicit Deny statements.
6. Check permissions boundaries and session policies.
7. Check AWS Organizations SCPs and applicable resource control policies where relevant.
8. Review policy conditions, including source IP, MFA, tags, and requested Region.
9. Use IAM Policy Simulator where appropriate, and inspect service-specific error messages and CloudTrail events.

## 9. Custom Conditions and Statements in IAM Policies

IAM policies are JSON documents made up of statements. Each statement describes an effect, actions, resources, and optional conditions.

### Basic statement structure

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::example-bucket/*",
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": "ap-south-1"
    }
  }
}
```

Main elements:
- **Effect:** `Allow` or `Deny`.
- **Action:** AWS API actions affected by the statement.
- **Resource:** Resource ARN to which the statement applies.
- **Condition:** Optional tests that must be satisfied for the statement to apply.

### Common condition operators

| Operator | Purpose |
|---|---|
| `StringEquals` | Exact string match. |
| `StringNotEquals` | String does not match the specified value. |
| `StringLike` | String matches a pattern with wildcards. |
| `ArnEquals` | Exact ARN match. |
| `ArnLike` | ARN pattern match. |
| `IpAddress` | IP address is within a specified CIDR range. |
| `NotIpAddress` | IP address is outside a specified CIDR range. |
| `Bool` | Boolean condition. |
| `NumericLessThan` | Numeric value is less than a specified value. |
| `DateGreaterThan` | Date/time is later than a specified value. |
| `Null` | Tests whether a condition key is present. |

Condition keys can be global (such as `aws:SourceIp`) or service-specific. Not every condition key is available for every request or service.

### Multiple conditions
- Different condition operators or keys in the same Condition block must all evaluate to true for the condition block to match.
- Multiple values for many positive condition operators are evaluated as alternatives (logical OR).
- Negated operators and set operators have additional evaluation rules; consult IAM condition-operator documentation when combining them.

Conditions can restrict access based on source IP, requested AWS Region, MFA presence, resource or principal tags, request time, transport security, and other service-specific context. Test policies carefully because a condition key that is absent from a request can affect evaluation.

## 10. Using SourceIP in IAM Policies

The global condition key `aws:SourceIp` can restrict requests based on the source IP address seen by AWS.

Example: allow a user to list an S3 bucket only when the request comes from a specified IPv4 network.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucketFromApprovedNetwork",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

To deny requests from a specified IP range, a policy can use `NotIpAddress` in an explicit Deny statement. Ensure that the policy does not unintentionally block legitimate administrative access.

### Important considerations
- `aws:SourceIp` refers to the source IP address observed by AWS, which may be affected by proxies, NAT, or network architecture.
- For IPv6 clients, include appropriate IPv6 CIDR ranges when needed.
- When a request is made through a VPC endpoint, `aws:SourceIp` may not be available in the expected form; consider `aws:SourceVpc` or `aws:SourceVpce` where supported and appropriate.
- Restricting by IP is not a replacement for strong authentication and least-privilege permissions.
- Avoid policies that lock out all administrators; test changes and retain a secure recovery path.

## 11. External IDs for Assuming IAM Roles

An external ID is an optional value used in a role trust policy to help prevent the **confused deputy problem** when a third party assumes an IAM role in another account. It is commonly used when a customer grants a SaaS provider, managed service provider, or other third party access to resources in the customer's AWS account.

### The confused deputy problem

A third-party service may serve multiple customers and use a role in each customer's AWS account. Without a customer-specific external ID, a malicious or misconfigured party might trick the third party into using its access to assume a role belonging to another customer.

An external ID helps the third party distinguish the intended customer role-assumption request.

### How external IDs work
1. A customer creates an IAM role in their AWS account.
2. The role's trust policy allows the third party's AWS principal to assume the role.
3. The trust policy includes a condition requiring a specific external ID.
4. The third party includes that external ID in its `AssumeRole` API request.
5. AWS allows the role assumption only if the trusted principal and external ID condition both match.
6. The third party receives temporary role credentials, subject to the role's permissions and other applicable controls.

### Example trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowThirdPartyWithExternalId",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "customer-unique-external-id"
        }
      }
    }
  ]
}
```

In this example, `111122223333` represents the trusted third-party AWS account, and `customer-unique-external-id` represents the customer-specific external ID. Replace the example values with the actual trusted principal and a securely managed unique value.

### Important considerations
- External IDs are not passwords or secret access keys. They are identifiers used in the role trust relationship.
- The third party should generate or provide a unique external ID for each customer relationship.
- The external ID must be included in the `AssumeRole` request.
- The trust policy should also restrict the trusted principal appropriately.
- The role's permissions policy should grant only the access the third party needs.
- External IDs help prevent the confused deputy problem; they do not replace least-privilege permissions or principal validation.

## Quick revision

### VPC networking and monitoring
- **NACL:** Stateless subnet-level filter; supports Allow and Deny rules.
- **NACL rule order:** Lowest numbered matching rule is evaluated first.
- **Security group:** Stateful, resource/ENI-level virtual firewall; supports Allow rules.
- **VPC Flow Logs:** Capture network flow metadata, not packet payloads.
- **ACCEPT / REJECT:** Indicates whether recorded traffic was permitted or rejected.
- **Traffic Mirroring:** Copies packets from an ENI to a monitoring target.
- **Egress-only Internet Gateway:** Allows outbound-initiated IPv6 internet traffic.
- **NAT Gateway:** Enables outbound-initiated IPv4 connectivity from private subnets.

### Identity and IAM
- **AWS Directory Service:** Managed directory options and integration with Active Directory.
- **IAM Identity Center:** Centralized workforce access and SSO across AWS accounts and applications.
- **Explicit Deny:** Overrides an applicable Allow.
- **Permissions boundary:** Sets the maximum permissions an identity can receive; does not grant permissions.
- **SCP:** Sets the maximum permissions available in an AWS Organizations account; does not grant permissions.
- **IAM Condition:** Adds context-based requirements to a policy statement.
- **`aws:SourceIp`:** Restricts requests based on observed source IP, with VPC endpoint considerations.
- **External ID:** Helps prevent the confused deputy problem when a third party assumes a role.
