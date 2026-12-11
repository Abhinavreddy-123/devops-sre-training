# AWS SAA-C03 Core Services: Hands-on Labs

**Date:** 11-12-2026  
**Learning Platform:** Pluralsight AWS Cloud Sandbox  
**Course:** AWS Certified Solutions Architect - Associate (SAA-C03): Core Services  
**Modules:** 1-5 (IAM Overview through Amazon VPC Overview)

## Learning Objective
Practice AWS identity management, permissions, role assumption, command-line administration, and foundational VPC networking by following the course's hands-on demonstrations.

## Topics Learned
1. **IAM Fundamentals & Root Account Security:** IAM authentication and authorization, root-user protection, MFA, and least privilege.
2. **IAM Users & Groups:** User identities, group membership, and inherited permissions.
3. **IAM Policies & Credentials:** Customer-managed and inline policies, policy evaluation, access keys, and credential reports.
4. **IAM Roles & Trust Relationships:** Trusted principals, role permissions, and temporary STS credentials.
5. **Cross-Account Access & EC2 Instance Profiles:** Role assumption (simulated within one account), EC2 role associations, and identity federation concepts.
6. **AWS CloudShell & CLI:** Identity verification, listing resources, and testing permitted read/write operations.
7. **Amazon VPC & Networking Fundamentals:** Default/custom VPCs, CIDR, subnets, route tables, internet gateways, security groups, NACLs, DNS, and DHCP.

## Hands-on Lab Documentation

> **Status:** The following records the guided exercises and verification steps prepared for the Pluralsight sandbox. Mark a lab complete only after performing it successfully. Sandbox permissions may restrict some actions.

### Lab 1: Root Account Security Review
- **Steps:** Open IAM Dashboard; inspect root-user security recommendations and MFA status where visible.
- **Verification:** Identify root-user security recommendations without changing the sandbox root account.
- **Key learning:** Root access should be protected and reserved for exceptional tasks.
- **Status:** [ ] Verified

### Lab 2: Create IAM User and Group
- **Steps:** IAM > User groups > Create `DevOps-Admins`; attach a permitted policy; IAM > Users > Create `devops-trainee`; add user to the group.
- **Verification:** Inspect the user's Groups and Permissions tabs; optionally run `aws iam list-groups-for-user --user-name devops-trainee`.
- **Key learning:** Group policies provide inherited permissions; administrative policies should be used only when specifically authorized.
- **Status:** [ ] Verified

### Lab 3: Create a Customer-Managed Policy
- **Steps:** IAM > Policies > Create policy > JSON; create `DevOps-S3-ReadOnly` granting `s3:ListAllMyBuckets`, `s3:ListBucket`, and `s3:GetObject` for the learning exercise; attach to a test identity.
- **Verification:** Inspect the saved JSON and attached entities.
- **Key learning:** Customer-managed policies are reusable. A broad resource scope (`*`) is for demonstration, not production least privilege.
- **Status:** [ ] Verified

### Lab 4: Create an Inline Policy
- **Steps:** IAM > Users > `devops-trainee` > Permissions > Create inline policy; name `DevOps-EC2-ReadOnly-Inline`; allow `ec2:DescribeInstances`, `ec2:DescribeRegions`, and `ec2:DescribeVpcs`.
- **Verification:** `aws iam list-user-policies --user-name devops-trainee`.
- **Key learning:** Inline policies are tied to one identity and are deleted with it. An added read-only allow does not cancel existing administrator permissions.
- **Status:** [ ] Verified

### Lab 5: IAM Access Keys
- **Steps:** IAM > Users > `devops-trainee` > Security credentials > Create access key (if allowed); inspect the access key metadata; deactivate and delete the test key.
- **Verification:** `aws iam list-access-keys --user-name devops-trainee`.
- **Key learning:** Never commit access keys or secret keys. Prefer temporary role credentials.
- **Status:** [ ] Verified

### Lab 6: Create an IAM Role and Trust Policy
- **Steps:** IAM > Roles > Create role > AWS service > EC2; attach `AmazonS3ReadOnlyAccess`; name `DevOps-EC2-S3-ReadOnly-Role`.
- **Verification:** Review Trust relationships for `ec2.amazonaws.com` and `sts:AssumeRole`; run `aws iam get-role --role-name DevOps-EC2-S3-ReadOnly-Role` if permitted.
- **Key learning:** Trust policy defines who can assume the role; permissions policy defines what the role can do.
- **Status:** [ ] Verified

### Lab 7: Cross-Account Role Concept (Single-Account Simulation)
- **Steps:** Create `DevOps-CrossAccount-Demo-Role` with same-account trust; attach `AmazonS3ReadOnlyAccess`; authorize a test principal for `sts:AssumeRole`; attempt role assumption if permitted.
- **Verification:** Inspect the trust policy and, if assumption succeeds, verify the temporary session identity using its credentials.
- **Key learning:** This is **same-account role assumption**, not a true cross-account test. Actual cross-account access needs two authorized accounts.
- **Status:** [ ] Verified

### Lab 8: EC2 Instance Profile
- **Steps:** Reuse the EC2 role; inspect its instance profile; if an authorized test EC2 instance exists, associate the profile via EC2 > Instances > Actions > Security > Modify IAM role.
- **Verification:** From the test instance (not CloudShell), run `aws sts get-caller-identity` and optionally `aws s3 ls`.
- **Key learning:** EC2 instance profiles deliver IAM roles to instances so applications can use temporary credentials.
- **Status:** [ ] Verified

### Lab 9: AWS CloudShell and CLI
- **Steps:** Open CloudShell; identify caller; list IAM users; describe EC2 instances; if permitted, create, inspect, and delete a temporary `cloudshell-test-user`.
- **Verification commands:**

```bash
aws sts get-caller-identity
aws iam list-users
aws ec2 describe-instances
aws iam create-user --user-name cloudshell-test-user
aws iam get-user --user-name cloudshell-test-user
aws iam delete-user --user-name cloudshell-test-user
```

- **Key learning:** CLI calls use the current identity's effective permissions. `AccessDenied` is an authorization result, not an invitation to bypass controls.
- **Status:** [ ] Verified

### Lab 10: Explore the Default VPC
- **Steps:** VPC > Your VPCs > default VPC; inspect CIDR, subnets and Availability Zones, main route table, internet gateway, default security group, NACL, DNS, and DHCP settings.
- **Verification commands:**

```bash
aws ec2 describe-vpcs
aws ec2 describe-subnets
aws ec2 describe-route-tables
aws ec2 describe-internet-gateways
aws ec2 describe-security-groups
aws ec2 describe-network-acls
```

- **Key learning:** A VPC is regional; subnets are AZ-specific. Routes, gateways, and security rules jointly determine connectivity.
- **Status:** [ ] Verified

### Lab 11: Create a Custom VPC
- **Steps:** VPC > Create VPC > **VPC only**; name `DevOps-Custom-VPC`; IPv4 CIDR `10.0.0.0/16`; no IPv6; default tenancy. Inspect its main route table, default security group, NACL, DNS, and DHCP association.
- **Verification:**

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=DevOps-Custom-VPC"
```

- **Key learning:** A VPC-only creation includes a local route and default network security components, but no subnets or internet gateway. Delete the test VPC when finished.
- **Status:** [ ] Verified

## Core Takeaways
- IAM authentication identifies the caller; authorization determines allowed actions.
- Explicit deny overrides allow; least privilege reduces unnecessary access.
- IAM roles use temporary STS credentials; instance profiles connect EC2 to roles.
- CloudShell provides CLI access without bypassing IAM permissions.
- A VPC is scoped to a Region, while a subnet is scoped to one Availability Zone.
- Public connectivity requires suitable addressing, routing, and security configuration.

## Cleanup Checklist
- [ ] Delete any test access keys.
- [ ] Delete `cloudshell-test-user` if created.
- [ ] Remove test IAM users, policies, groups, roles, and instance profiles when no longer needed.
- [ ] Delete `DevOps-Custom-VPC` if no longer needed.
- [ ] Leave Pluralsight-managed identities and resources untouched.

## Learning Outcome
Prepared and practiced the workflow for IAM identities, permissions, roles, temporary credentials, AWS CLI administration, and default/custom VPC inspection, with verification and cleanup steps for each lab. Record actual successful completions using the checkboxes above.

## Next Learning Focus
VPC subnets, route tables, network ACLs, and security groups.
