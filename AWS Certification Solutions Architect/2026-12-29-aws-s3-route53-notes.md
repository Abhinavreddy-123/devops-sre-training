# AWS S3 and Route 53 --- Encryption, Monitoring, Access, and DNS

**Learning date:** 29 December 2026

## 1. S3 Client-Side Encryption

With client-side encryption, the application encrypts data before
uploading it to Amazon S3 and decrypts it after downloading it.

-   Encryption and decryption happen outside S3, in the
    client/application.
-   S3 stores the encrypted object and does not need access to the
    plaintext or the encryption keys.
-   The application is responsible for key generation, protection,
    rotation, and recovery.
-   Losing the required key can make the data unrecoverable.
-   Client-side encryption is different from server-side encryption
    (SSE), where S3 performs encryption at rest.

Use a well-reviewed AWS SDK/client-side encryption implementation and a
suitable key-management design rather than inventing a cryptographic
scheme.

## 2. S3 Bucket Keys

S3 Bucket Keys reduce the number of calls made to AWS KMS for SSE-KMS
encrypted objects.

-   Without a bucket key, S3 may make a KMS request for each
    object-level encryption operation.
-   With an S3 Bucket Key enabled, S3 can use a bucket-level key to
    reduce KMS request traffic.
-   This can reduce AWS KMS request costs.
-   Bucket Keys are supported for SSE-KMS, not SSE-S3 or SSE-C.
-   They may change the encryption context used in KMS events, so
    consider this when designing audit policies.

## 3. S3 MFA Delete

MFA Delete adds multi-factor authentication protection to certain
versioning-related bucket operations.

It requires bucket versioning and can require MFA for: - Permanently
deleting an object version. - Suspending versioning on the bucket.

Important: - MFA Delete is configured through the S3 API/CLI and has
special root-user requirements. - It is not the same as requiring MFA
for every object read or write. - It is distinct from S3 Object Lock,
which provides retention-based WORM protection.

## 4. S3 Server Access Logging

Server access logging records requests made to an S3 bucket and delivers
log objects to a target bucket.

Logs can help with: - Auditing access patterns. - Troubleshooting
requests. - Investigating unexpected activity. - Understanding request
behavior.

Considerations: - Delivery is best-effort and can be delayed; do not
treat it as a real-time audit stream. - The destination bucket should be
configured appropriately, usually in the same Region. - Avoid logging a
bucket to itself; use a separate target bucket. - Protect log data
because it may contain sensitive operational details. - For richer
event-driven monitoring and near-real-time visibility, consider
CloudTrail data events and other AWS monitoring services.

## 5. S3 Presigned URLs

A presigned URL grants time-limited access to a specific S3 operation
without requiring the recipient to have AWS credentials of their own.

Common uses: - Let a user download a private object. - Allow a browser
or application to upload an object directly to S3. - Share an object
temporarily without making the bucket public.

Key points: - The URL is signed using the permissions of the IAM
principal that generated it. - The URL expires at the configured expiry
time, or earlier if the underlying credentials expire or are revoked. -
Anyone possessing the URL can use it within its permitted scope and
validity period. - Treat presigned URLs like bearer credentials: do not
publish them or place them in public logs. - A presigned URL does not
override bucket policies, explicit denies, or other access restrictions.

## 6. S3 Object Lambda

S3 Object Lambda lets an application add custom processing to data
retrieved through an S3 access point.

Examples: - Redact sensitive fields before returning an object. -
Convert data into a different format. - Filter or transform content for
a particular application.

Conceptual request path: 1. The application requests an object through
an S3 Object Lambda access point. 2. S3 invokes the configured Lambda
function. 3. The function obtains the original object as needed and
transforms the response. 4. The transformed result is returned to the
requester.

Use it when different consumers need different views of the same stored
object without maintaining multiple transformed copies. Check current
AWS service availability and feature support before designing a new
solution.

------------------------------------------------------------------------

# Amazon Route 53

## 7. What is Amazon Route 53?

Amazon Route 53 is AWS's highly available and scalable Domain Name
System (DNS) web service. It can register domain names, route DNS
queries to resources, and perform health checks.

DNS translates human-readable domain names, such as `example.com`, into
information clients use to reach services.

## 8. Hosted Zones

A hosted zone is a container for DNS records for a domain or subdomain.

### 8.1 Public hosted zone

-   Contains records that are publicly resolvable through the DNS
    system.
-   Used for internet-facing domains and services.
-   The domain's registrar or parent zone must delegate DNS authority to
    the hosted zone's name servers.

### 8.2 Private hosted zone

-   Provides DNS resolution within associated Amazon VPCs.
-   Used for internal names, such as `db.internal.example.com`.
-   Can be associated with one or more VPCs, subject to supported
    account and Region configuration.
-   It is not publicly resolvable from the internet.

## 9. Route 53 DNS Record Types

A DNS record maps a name to a value or provides other DNS information.

  -----------------------------------------------------------------------
  Record                              Purpose
  ----------------------------------- -----------------------------------
  A                                   Maps a hostname to an IPv4 address.

  AAAA                                Maps a hostname to an IPv6 address.

  CNAME                               Maps one DNS name to another DNS
                                      name.

  Alias                               Route 53-specific extension that
                                      points a name to selected AWS
                                      resources or another supported
                                      Route 53 record.

  MX                                  Identifies mail servers for a
                                      domain, with priorities.

  TXT                                 Stores text values, often used for
                                      domain verification and
                                      email-security policies such as
                                      SPF-related records.

  NS                                  Identifies the authoritative name
                                      servers for a zone or delegated
                                      subdomain.

  SOA                                 Contains start-of-authority
                                      information about the DNS zone,
                                      including primary name-server and
                                      zone timing/serial information.
  -----------------------------------------------------------------------

### A and AAAA

-   **A:** IPv4 address, for example `192.0.2.10`.
-   **AAAA:** IPv6 address, for example `2001:db8::10`.

### CNAME and Alias

-   A CNAME points a name to another DNS name. It generally cannot be
    used at the zone apex (for example, `example.com` itself).
-   An Alias is a Route 53 feature that can be used at the zone apex for
    supported targets, such as certain AWS resources.
-   Alias records can be used for supported AWS resources without the
    user needing to manage the target's changing IP addresses.
-   Alias is not a standard DNS record type; it is a Route 53-specific
    capability.

### MX, TXT, NS, and SOA

-   **MX:** Mail exchange servers and their preference values.
-   **TXT:** Arbitrary text data used by verification and policy
    mechanisms.
-   **NS:** Delegation and authoritative name-server information.
-   **SOA:** Zone authority and administrative timing information.

### TTL (Time to Live)

TTL specifies how long DNS resolvers may cache a record before querying
again.

-   A lower TTL can make changes visible sooner but can increase DNS
    query traffic.
-   A higher TTL can reduce repeated queries but may keep old answers
    cached longer.
-   Choose a TTL based on how frequently the record changes and the
    desired caching behavior.

## 10. Route 53 Routing Policies

Routing policies determine how Route 53 responds when a DNS query is
received. They are not the same as application-level load balancing.

### 10.1 Simple routing

-   Routes traffic to a single resource or returns multiple values
    without health-check-based selection.
-   Suitable for straightforward DNS configurations.
-   When multiple values are returned, the client resolver may choose
    among them.

### 10.2 Weighted routing

-   Distributes DNS responses among records according to assigned
    weights.
-   Useful for gradual deployments, A/B-style traffic distribution, or
    splitting traffic between environments.
-   Example: weights of 80 and 20 represent an intended 80:20
    distribution over many DNS responses, not a guarantee for each
    individual user.
-   Can be combined with health checks.

### 10.3 Latency-based routing

-   Routes users to the AWS Region that is expected to provide the
    lowest network latency based on AWS latency measurements.
-   Useful for applications deployed in multiple Regions.
-   Requires records for the relevant Regions.
-   The selected Region is based on estimated network latency, not
    necessarily geographic distance.

### 10.4 Failover routing

-   Provides an active-passive configuration.
-   A primary resource is used while considered healthy.
-   If the primary fails its health check, Route 53 can return the
    secondary resource.
-   Useful for disaster recovery and high availability.

### 10.5 Geolocation routing

-   Routes based on the geographic location of the DNS user, such as
    continent, country, or US state.
-   Useful for localization, content restrictions, or directing users to
    region-specific endpoints.
-   Configure a default record to handle locations that do not match a
    more specific location record.

### 10.6 Geoproximity routing

-   Routes based on the geographic location of users and resources.
-   Uses a bias value to expand or shrink the geographic area from which
    a resource receives traffic.
-   Can use AWS resources' Regions or specified coordinates for non-AWS
    resources.
-   Requires Route 53 Traffic Flow for configuration.

### 10.7 Multivalue answer routing

-   Returns multiple healthy record values in response to DNS queries.
-   Can be used with health checks to exclude unhealthy endpoints.
-   It can improve availability, but it is not a substitute for a
    dedicated load balancer.
-   A resolver may select one of the returned values.

## 11. Route 53 Health Checks

Health checks monitor the health and availability of endpoints or other
health-check targets.

Common types: - **Endpoint health checks:** Monitor an endpoint, such as
an IP address or domain name, using supported protocols. - **Calculated
health checks:** Combine the status of multiple health checks using
configured logic. - **CloudWatch alarm health checks:** Derive health
from a CloudWatch alarm.

Health checks can be associated with DNS records and used by supported
routing policies, such as failover, weighted, and multivalue answer
routing.

Important considerations: - Configure the endpoint to respond in a way
that accurately represents application health. - A successful network
connection alone may not prove that the application is functioning
correctly. - Health checks can generate requests to the monitored
endpoint. - Review failure thresholds, intervals, and monitoring
configuration to avoid inappropriate failovers.

## Quick revision

-   **Client-side encryption:** Application encrypts and decrypts;
    application manages keys.
-   **S3 Bucket Keys:** Reduce KMS request volume and potentially
    SSE-KMS costs.
-   **MFA Delete:** Adds MFA protection to permanent version deletion
    and versioning suspension.
-   **Server access logging:** Records S3 request activity; delivery is
    best-effort.
-   **Presigned URL:** Time-limited access using the signer's
    permissions.
-   **Object Lambda:** Transforms object data during retrieval.
-   **Public hosted zone:** Public DNS; **Private hosted zone:**
    VPC-scoped DNS.
-   **A / AAAA:** IPv4 / IPv6; **CNAME:** name to name; **Alias:** Route
    53-specific target mapping.
-   **TTL:** DNS cache lifetime.
-   **Weighted:** proportions; **Latency:** lowest measured latency;
    **Failover:** primary/secondary.
-   **Geolocation:** user location; **Geoproximity:** user/resource
    geography plus bias.
-   **Multivalue:** returns multiple healthy answers; **Health checks:**
    monitor endpoint or alarm health.
