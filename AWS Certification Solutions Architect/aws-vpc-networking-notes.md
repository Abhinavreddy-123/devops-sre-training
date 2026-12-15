# AWS VPC Networking Notes

Topics covered: Subnets, Routing, Network ACLs, Security Groups, Gateway Endpoints, Interface Endpoints.

All steps are for the AWS Management Console. Example region: `us-east-1`.

---

## Table of Contents

1. [Big Picture](#1-big-picture)
2. [Subnets](#2-subnets)
3. [Routing (Route Tables)](#3-routing-route-tables)
4. [Network ACLs (NACLs)](#4-network-acls-nacls)
5. [Security Groups](#5-security-groups)
6. [Security Groups vs NACLs](#6-security-groups-vs-nacls)
7. [Gateway Endpoints](#7-gateway-endpoints)
8. [Interface Endpoints (AWS PrivateLink)](#8-interface-endpoints-aws-privatelink)
9. [Gateway vs Interface Endpoints](#9-gateway-vs-interface-endpoints)
10. [Connectivity Troubleshooting Checklist](#10-connectivity-troubleshooting-checklist)
11. [Quick Reference](#11-quick-reference)

---

## 1. Big Picture

A **VPC** (Virtual Private Cloud) is your own isolated network inside AWS, defined by a CIDR block (for example `10.0.0.0/16`).

Traffic to or from an EC2 instance passes through these layers, in this order:

```
Internet
   |
Internet Gateway (IGW)
   |
Route Table        -> decides WHERE traffic goes
   |
Network ACL        -> firewall at the SUBNET boundary (stateless)
   |
Security Group     -> firewall at the INSTANCE / ENI (stateful)
   |
EC2 instance
```

| Component | Scope | Job |
|---|---|---|
| Subnet | One Availability Zone | A slice of the VPC IP range |
| Route table | Associated with subnets | Decides where traffic is sent |
| NACL | Subnet | Stateless allow/deny firewall |
| Security group | Instance (network interface) | Stateful allow-only firewall |
| Gateway endpoint | VPC + route table | Private access to S3 and DynamoDB |
| Interface endpoint | Subnet (creates an ENI) | Private access to many AWS services |

---

## 2. Subnets

### What it is
A subnet is a range of IP addresses inside the VPC. **Each subnet lives in exactly one Availability Zone** and cannot span AZs. To be highly available, create subnets in at least two AZs.

### Public vs private subnet
The difference is **not a setting on the subnet**. It depends on the route table:

| Type | Route table has | Typical use |
|---|---|---|
| Public subnet | `0.0.0.0/0` -> Internet Gateway | Load balancers, bastion hosts, NAT gateways |
| Private subnet | No route to an Internet Gateway | Databases, app servers |

### Key facts
- The subnet CIDR must fall **inside the VPC CIDR** and must not overlap with other subnets.
- Allowed sizes: from `/16` (largest) to `/28` (smallest, 16 addresses).
- AWS **reserves 5 IP addresses** in every subnet. In `10.0.1.0/24`:

| Address | Reserved for |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | VPC router |
| `10.0.1.2` | Amazon DNS server |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Network broadcast (not supported, but reserved) |

- Usable addresses = total - 5. A `/24` has 256 total, so **251 usable**. A `/28` has 16 total, so **11 usable**.
- **Auto-assign public IPv4 address** is a subnet setting. When on, instances launched there get a public IP automatically.
- A subnet can have only **one route table** and **one NACL** associated at a time.

### Example layout
```
VPC:               10.0.0.0/16
Public subnet A:   10.0.1.0/24   (us-east-1a)
Public subnet B:   10.0.2.0/24   (us-east-1b)
Private subnet A:  10.0.11.0/24  (us-east-1a)
Private subnet B:  10.0.12.0/24  (us-east-1b)
```

### Console steps: create a subnet
1. Go to **VPC -> Subnets -> Create subnet**.
2. Choose the **VPC**.
3. Enter **Subnet name** (e.g. `public-subnet-a`), pick the **Availability Zone**, and enter the **IPv4 CIDR block** (e.g. `10.0.1.0/24`).
4. Click **Create subnet**.

### Console steps: enable auto-assign public IP
1. **VPC -> Subnets** -> select the subnet.
2. **Actions -> Edit subnet settings**.
3. Tick **Enable auto-assign public IPv4 address** -> **Save**.

### Common mistakes
- Making a subnet "public" without adding the IGW route.
- Forgetting that instances in a public subnet also need a public or Elastic IP to be reachable from the internet.
- Overlapping CIDR blocks.

---

## 3. Routing (Route Tables)

### What it is
A route table is a set of rules (routes) that decide where network traffic from a subnet is directed. Each route has a **destination** (CIDR) and a **target**.

### Key facts
- Every VPC has a **main route table**. Any subnet without an explicit association uses it.
- A subnet is associated with **exactly one** route table. One route table can serve many subnets.
- Every route table has a **local route** (e.g. `10.0.0.0/16 -> local`). It enables communication inside the VPC and **cannot be deleted or edited**.
- AWS uses **longest prefix match**: the most specific route wins. `10.0.5.0/24` beats `10.0.0.0/16`, which beats `0.0.0.0/0`.
- Best practice: leave the main route table private (no IGW route) and create a **custom route table** for public subnets.

### Common targets

| Target | Looks like | Used for |
|---|---|---|
| Local | `local` | Traffic inside the VPC |
| Internet Gateway | `igw-xxxx` | Two-way internet access for public subnets |
| NAT Gateway | `nat-xxxx` | Outbound-only internet for private subnets |
| Gateway endpoint | `vpce-xxxx` | Private access to S3 / DynamoDB |
| VPC peering | `pcx-xxxx` | Connect to another VPC |
| Transit Gateway | `tgw-xxxx` | Hub for many VPCs / on-premises |
| Virtual private gateway | `vgw-xxxx` | VPN to on-premises |

### Example route tables

**Public route table**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | igw-xxxx |

**Private route table (with NAT)**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | nat-xxxx |

### What makes a subnet reach the internet
1. An **Internet Gateway** is created and **attached to the VPC**.
2. The subnet's route table has `0.0.0.0/0 -> igw-xxxx`.
3. The instance has a **public IPv4 or Elastic IP**.
4. The **security group** and **NACL** allow the traffic.

All four are needed. Missing any one breaks connectivity.

### Private subnet outbound access with a NAT Gateway
The NAT gateway sits in a **public subnet** and has an Elastic IP. The private subnet's route table sends `0.0.0.0/0` to it. Instances can start outbound connections (e.g. for updates), but the internet cannot start connections to them.

### Console steps: create an Internet Gateway
1. **VPC -> Internet gateways -> Create internet gateway** -> name it -> **Create**.
2. **Actions -> Attach to VPC** -> choose your VPC -> **Attach**.

### Console steps: create a public route table
1. **VPC -> Route tables -> Create route table** -> name `public-rt`, choose the VPC -> **Create**.
2. Open it -> **Routes** tab -> **Edit routes -> Add route**.
3. Destination `0.0.0.0/0`, target **Internet Gateway** -> select your IGW -> **Save changes**.
4. **Subnet associations** tab -> **Edit subnet associations** -> tick the public subnets -> **Save associations**.

### Console steps: NAT gateway for private subnets
1. **VPC -> NAT gateways -> Create NAT gateway**.
2. Choose a **public subnet**, connectivity type **Public**, and **Allocate Elastic IP** -> **Create**.
3. Edit the **private route table**: add `0.0.0.0/0` -> **NAT Gateway** -> your NAT.

Note: NAT gateways cost money per hour plus data processed. Delete them after practice.

### Common mistakes
- Adding the IGW route to the **main** route table, which makes every unassociated subnet public.
- Putting the NAT gateway in a private subnet. It must be in a public one.
- Forgetting to associate the route table with the subnet.

---

## 4. Network ACLs (NACLs)

### What it is
A NACL is a firewall at the **subnet boundary**. It controls traffic entering and leaving the subnet.

### Key facts
- **Stateless:** return traffic must be explicitly allowed. If you allow inbound port 80, you must also allow the outbound response on **ephemeral ports**.
- Supports both **Allow and Deny** rules.
- Rules have **numbers** and are evaluated **lowest number first**. The **first matching rule wins** and evaluation stops.
- The final rule `*` denies everything that matched nothing, and cannot be removed.
- Separate **inbound** and **outbound** rule sets.
- A subnet is associated with **one** NACL. One NACL can cover many subnets.
- Applies only to traffic **crossing the subnet boundary**. Traffic between two instances inside the same subnet is not filtered by the NACL.

### Default vs custom NACL

| | Default NACL | Custom NACL |
|---|---|---|
| Created | With the VPC | By you |
| Inbound | Allows all | **Denies all** until you add rules |
| Outbound | Allows all | **Denies all** until you add rules |
| New subnets use it | Yes, if not given another | Only if you associate it |

### Ephemeral ports
When a client connects to a server (e.g. port 443), the client uses a temporary high port for the connection. The response goes back to that port. Because NACLs are stateless, you must allow it:

| Client OS | Ephemeral range |
|---|---|
| Linux | 32768 - 60999 |
| Windows (Server 2008+) | 49152 - 65535 |
| NAT gateway / ELB | 1024 - 65535 |

Safe, common choice: allow `1024-65535`.

### Example: NACL for a public web subnet

**Inbound**

| Rule # | Type | Protocol | Port | Source | Allow/Deny |
|---|---|---|---|---|---|
| 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | SSH | TCP | 22 | `<your IP>/32` | ALLOW |
| 130 | Custom TCP | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW |
| * | All | All | All | 0.0.0.0/0 | DENY |

**Outbound**

| Rule # | Type | Protocol | Port | Destination | Allow/Deny |
|---|---|---|---|---|---|
| 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | Custom TCP | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW |
| * | All | All | All | 0.0.0.0/0 | DENY |

### Rule numbering tip
Number rules in steps of 10 or 100 (100, 200, 300) so you can insert rules in between later.

### Blocking a specific IP
To block one address while allowing everything else, put a **Deny** rule with a **lower number** than the Allow rule:

| Rule # | Type | Source | Action |
|---|---|---|---|
| 90 | All traffic | `203.0.113.25/32` | **DENY** |
| 100 | All traffic | `0.0.0.0/0` | ALLOW |

Rule 90 is checked first and matches, so the Allow in rule 100 is never reached for that IP.

### Console steps: create and apply a NACL
1. **VPC -> Network ACLs -> Create network ACL** -> name it, choose the VPC -> **Create**.
2. Select it -> **Inbound rules** tab -> **Edit inbound rules -> Add new rule**. Enter rule number, type, port range, source and Allow/Deny -> **Save changes**.
3. Repeat on the **Outbound rules** tab.
4. **Subnet associations** tab -> **Edit subnet associations** -> tick the subnet -> **Save changes**.

### Common mistakes
- Forgetting the **ephemeral port** rule, so the connection hangs.
- Forgetting the **outbound** rules on a custom NACL.
- Wrong rule order (a broad Deny with a low number blocking everything after it).
- Assuming a NACL filters traffic between instances in the same subnet.

---

## 5. Security Groups

### What it is
A security group is a virtual firewall attached to an **instance's network interface (ENI)**. It controls inbound and outbound traffic for that instance.

### Key facts
- **Stateful:** if inbound traffic is allowed, the response is automatically allowed out (and the reverse). No ephemeral port rules needed.
- **Allow rules only.** You cannot create a Deny rule.
- **All rules are evaluated** together before deciding. There is no rule order.
- Defaults for a **new** security group: **no inbound rules** (all inbound denied) and **one outbound rule allowing all traffic**.
- A security group belongs to a **VPC** and works across AZs in that VPC.
- An instance can have **multiple** security groups. The rules are combined (a union).
- Rule changes take effect **immediately**.
- A rule's **source/destination** can be an IP/CIDR, a **prefix list**, or **another security group**.
- Default limits (adjustable): 60 inbound and 60 outbound rules per group, and 5 security groups per network interface.

### Referencing another security group
Instead of IP addresses, you can say "allow traffic from instances in security group X". This is the standard pattern for multi-tier apps:

| Security group | Inbound rule |
|---|---|
| `web-sg` | HTTP 80 and HTTPS 443 from `0.0.0.0/0` |
| `app-sg` | TCP 8080 from `web-sg` |
| `db-sg` | TCP 3306 (MySQL) or 5432 (PostgreSQL) from `app-sg` |

Only web servers can reach app servers, and only app servers can reach the database, even if instance IPs change.

### The default security group
Every VPC has one. It allows all inbound traffic **from members of the same group** and all outbound traffic. Create your own groups instead of relying on it.

### Common ports

| Service | Port |
|---|---|
| SSH | 22 |
| HTTP | 80 |
| HTTPS | 443 |
| RDP | 3389 |
| MySQL / Aurora | 3306 |
| PostgreSQL | 5432 |
| MSSQL | 1433 |
| Redis | 6379 |

### Console steps: create a security group
1. **VPC -> Security groups -> Create security group** (or **EC2 -> Security Groups**).
2. Enter **name** (e.g. `web-sg`), **description**, and choose the **VPC**.
3. **Inbound rules -> Add rule**: Type `HTTP`, Source `Anywhere-IPv4` (`0.0.0.0/0`). Add another for `SSH` with Source `My IP`.
4. Leave outbound as default, or edit as needed.
5. Click **Create security group**.

### Console steps: attach to an instance
- At launch: **Network settings -> Edit -> Select existing security group**.
- After launch: **EC2 -> Instances ->** select instance **-> Actions -> Security -> Change security groups**.

### Best practices
- Never open SSH (22) or RDP (3389) to `0.0.0.0/0`. Use **My IP** or a bastion / Session Manager.
- Open only the ports you need.
- Reference security groups instead of IPs between tiers.
- Use clear names and descriptions on rules.

### Common mistakes
- Trying to add a Deny rule (not supported; use a NACL).
- Opening all ports to the world.
- Forgetting that the instance also needs a route, public IP and an allowing NACL.

---

## 6. Security Groups vs NACLs

| | Security Group | Network ACL |
|---|---|---|
| Level | Instance / network interface | Subnet |
| State | **Stateful** | **Stateless** |
| Rule types | Allow only | Allow and Deny |
| Rule evaluation | All rules evaluated together | In number order, first match wins |
| Default (new) | Inbound denied, outbound allowed | Custom: all denied. Default NACL: all allowed |
| Applies to | Instances it is attached to | All instances in the associated subnet |
| Return traffic | Automatically allowed | Must be allowed explicitly |
| Best use | Primary, fine-grained access control | Extra layer, blocking specific IPs, subnet-wide guardrails |

Both must allow a connection for it to succeed. Use security groups for day-to-day access control and NACLs as a coarse second layer.

---

## 7. Gateway Endpoints

### What it is
A gateway endpoint lets resources in your VPC reach **Amazon S3** or **Amazon DynamoDB** privately, **without an Internet Gateway, NAT gateway or public IP**. Traffic stays on the AWS network.

### Key facts
- Supported services: **only S3 and DynamoDB**.
- **No cost** for the endpoint itself.
- It works through the **route table**: AWS adds a route with the service's **prefix list** (`pl-xxxx`) pointing to the endpoint (`vpce-xxxx`).
- It is **not an ENI** and has **no IP address** and **no security group**.
- Scoped to **one region**. It can't reach S3 buckets in another region.
- **Cannot be used from on-premises** networks (via VPN or Direct Connect), from a peered VPC, or via Transit Gateway.
- Supports an **endpoint policy** to restrict which buckets/tables and actions can be used through it.
- The instance still needs credentials (IAM role) to call S3. The endpoint only provides the network path.

### How it appears in a route table

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `pl-63a5400a` (S3 prefix list) | `vpce-0abc123...` |

### Example endpoint policy (allow only one bucket)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOneBucket",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-practice-bucket-2004",
        "arn:aws:s3:::my-practice-bucket-2004/*"
      ]
    }
  ]
}
```

### Console steps: create a gateway endpoint for S3
1. **VPC -> Endpoints -> Create endpoint**.
2. **Name:** `s3-gateway-endpoint`. **Service category:** **AWS services**.
3. In **Services**, search `s3` and select `com.amazonaws.us-east-1.s3` with **Type = Gateway**.
4. Choose the **VPC**.
5. Under **Route tables**, tick the route tables of the subnets that need access (e.g. the private route table).
6. **Policy:** keep **Full access**, or choose **Custom** and paste a policy.
7. Click **Create endpoint**.

### Verify
- Open the chosen route table -> **Routes** tab. A new route to `pl-xxxx` with target `vpce-xxxx` should appear.
- From a private instance with an IAM role, listing the bucket works even with no NAT gateway or IGW route.

### When to use it
- Private instances that must read/write S3 or DynamoDB without internet access.
- Reducing NAT gateway data-processing charges for S3 traffic.
- Tight security rules, such as "this VPC may only talk to these buckets".

### Common mistakes
- Not selecting the right **route tables**, so the route never appears.
- Missing IAM permissions (the endpoint doesn't grant access).
- A bucket policy that denies access when the request doesn't come from the endpoint (`aws:sourceVpce` condition).
- Expecting it to work from on-premises or another region.

---

## 8. Interface Endpoints (AWS PrivateLink)

### What it is
An interface endpoint creates one or more **Elastic Network Interfaces (ENIs)** with **private IP addresses** in your subnets. They act as entry points to an AWS service (or a partner/your own PrivateLink service). It is powered by **AWS PrivateLink**.

### Key facts
- Supports **many services**: CloudWatch, SNS, SQS, Kinesis, Secrets Manager, KMS, Systems Manager (SSM), ECR, EC2 API, API Gateway, STS, and more. **S3 also supports interface endpoints.**
- **Costs money:** an hourly charge **per endpoint per AZ**, plus a per-GB data processing charge.
- Uses **security groups** attached to the endpoint ENIs. Allow inbound **HTTPS (443)** from your clients (e.g. the VPC CIDR or a client security group).
- Place endpoint ENIs in **subnets across multiple AZs** for high availability.
- **Works from on-premises** (via VPN / Direct Connect) and from peered VPCs, since it is just a private IP.
- Supports an **endpoint policy**.
- Does **not** modify route tables.

### DNS and Private DNS
Each endpoint gets its own DNS names, such as:
```
vpce-0abc123-xyz.sqs.us-east-1.vpce.amazonaws.com
```
With **Enable private DNS name** turned on, the normal service name (`sqs.us-east-1.amazonaws.com`) resolves to the endpoint's private IPs **inside the VPC**. Existing code and the AWS CLI/SDK work unchanged.

Requirements for private DNS:
- The VPC must have **DNS resolution** and **DNS hostnames** enabled (VPC -> Actions -> Edit VPC settings).

### Console steps: create an interface endpoint (example: SQS)
1. **VPC -> Endpoints -> Create endpoint**.
2. **Name:** `sqs-interface-endpoint`. **Service category:** **AWS services**.
3. Search `sqs` and select `com.amazonaws.us-east-1.sqs` with **Type = Interface**.
4. Choose the **VPC**.
5. Tick **Enable DNS name** (private DNS).
6. Under **Subnets**, select a subnet in each AZ you use (preferably private subnets).
7. Under **Security groups**, choose (or create) one that allows **inbound TCP 443** from your VPC CIDR or client security group.
8. **Policy:** Full access, or Custom.
9. Click **Create endpoint**. Wait until the status is **Available**.

### Verify
- **VPC -> Endpoints ->** select the endpoint **-> Subnets** tab shows the ENIs and private IPs.
- **EC2 -> Network Interfaces** lists the endpoint ENIs (description `VPC Endpoint Interface vpce-...`).
- From an instance in the VPC, the service hostname resolves to private IPs (10.x.x.x) rather than public ones.

### When to use it
- Private subnets that must call AWS services other than S3/DynamoDB without NAT or internet.
- Access to AWS services from on-premises over private connectivity.
- Compliance rules that forbid traffic crossing the public internet.
- Exposing your own service privately to other VPCs or accounts (PrivateLink).

### Common mistakes
- Security group on the endpoint doesn't allow 443 from the clients.
- **Private DNS** not enabled, so requests still go to the public IPs and fail without internet access.
- VPC DNS hostnames/resolution disabled.
- Endpoint created in only one AZ, then a client in another AZ pays cross-AZ charges or loses access if that AZ fails.
- Leaving endpoints running after practice and paying hourly charges.

---

## 9. Gateway vs Interface Endpoints

| | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Services | S3 and DynamoDB only | Most AWS services, plus PrivateLink services (S3 too) |
| How it works | Route table entry (prefix list -> vpce) | ENI with private IP in your subnet |
| Cost | **Free** | Hourly per AZ + per GB |
| Security group | Not applicable | **Yes**, on the ENI |
| Route table change | **Yes** | No |
| Reachable from on-premises | No | **Yes** |
| Reachable from peered VPC / other region | No | Yes (peered / via connectivity) |
| DNS | Normal public service name | Endpoint DNS name or Private DNS |
| Endpoint policy | Yes | Yes |
| Setup effort | Select route tables | Select subnets, SG, DNS |

**Rule of thumb:** use a **gateway endpoint** for S3 and DynamoDB from inside the VPC (free). Use an **interface endpoint** for everything else, and for S3 when you need on-premises or cross-VPC private access.

### Endpoints vs NAT gateway vs Internet gateway

| | Internet Gateway | NAT Gateway | VPC Endpoint |
|---|---|---|---|
| Direction | Two-way | Outbound only | To specific AWS services |
| Traffic path | Public internet | Public internet | Stays on AWS network |
| Needs public IP | Yes | NAT has Elastic IP | No |
| Cost | Free | Hourly + data | Gateway free, Interface paid |

---

## 10. Connectivity Troubleshooting Checklist

When an instance can't reach (or be reached from) somewhere, go through these in order:

1. **Instance state:** running, and the application is listening on the port.
2. **Public IP:** does the instance have a public IPv4 or Elastic IP (if internet access is needed)?
3. **Internet Gateway:** created **and attached** to the VPC?
4. **Route table:** is the subnet associated with the right route table, and does it have `0.0.0.0/0 -> igw` (public) or `-> nat` (private)? For S3/DynamoDB, is the gateway endpoint route present?
5. **NACL (inbound):** is there an Allow for the port, with a lower rule number than any Deny?
6. **NACL (outbound):** is the **ephemeral port range** allowed for the response?
7. **Security group (inbound):** does it allow the port from the source?
8. **Security group (outbound):** usually open by default; check if restricted.
9. **OS firewall** on the instance (iptables / Windows Firewall).
10. **Endpoints:** for interface endpoints, check the endpoint SG allows 443, private DNS is on, and DNS hostnames are enabled. Check the endpoint policy and IAM permissions too.

### Useful console tools
- **VPC -> Reachability Analyzer:** create a path from a source to a destination and it shows which component blocks the traffic (route, SG, NACL).
- **VPC -> Flow logs:** record accepted/rejected traffic. A `REJECT` entry with SG and NACL context helps find the blocker.
- **EC2 -> Instance -> Connect -> EC2 Instance Connect or Session Manager** to test from inside.

---

## 11. Quick Reference

| Topic | One-line summary |
|---|---|
| Subnet | An AZ-bound slice of the VPC CIDR. 5 IPs reserved. Public/private is decided by the route table. |
| Route table | Rules mapping destinations to targets. Longest prefix wins. `local` route is permanent. |
| Internet Gateway | Two-way internet for public subnets. Must be attached to the VPC and routed to. |
| NAT Gateway | Outbound-only internet for private subnets. Lives in a public subnet. |
| NACL | Subnet-level, **stateless**, Allow + Deny, numbered rules, first match wins. |
| Security group | Instance-level, **stateful**, Allow only, all rules evaluated. |
| Gateway endpoint | Free private path to **S3/DynamoDB** via route table. |
| Interface endpoint | ENI + private IP to **many services** via PrivateLink. Paid. Uses security groups. |

### Numbers worth remembering
- Subnet size: `/16` to `/28`. Reserved IPs per subnet: **5**.
- NACL ephemeral ports: **1024-65535** (safe choice).
- Interface endpoints need **HTTPS 443** open on the endpoint security group.
- One subnet = **one route table** and **one NACL**.
- One security group can be attached to many instances, and one instance can have several security groups.

### Practice labs to try
1. Create a VPC with a public and a private subnet in two AZs, plus an IGW and route tables. Launch an instance in each and confirm only the public one is reachable.
2. Add a NAT gateway and confirm the private instance can reach the internet outbound only. Delete the NAT gateway afterwards.
3. Create a custom NACL with a Deny rule for your own IP and watch SSH stop working. Remove the rule and it works again.
4. Build `web-sg` -> `app-sg` -> `db-sg` using security group references.
5. Create an S3 gateway endpoint and access a bucket from a private instance with no NAT, using an IAM role.
6. Create an interface endpoint for SQS or SSM with private DNS on, and check the DNS name resolves to a private IP.
7. Use **Reachability Analyzer** to find out why a deliberately broken path fails.

### Cleanup after labs (to avoid charges)
Delete in this order: EC2 instances -> NAT gateways (and release Elastic IPs) -> interface endpoints -> gateway endpoints -> custom NACLs and security groups -> route tables -> Internet gateway (detach, then delete) -> subnets -> VPC.
