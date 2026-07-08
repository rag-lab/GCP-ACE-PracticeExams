# Google Cloud Associate Cloud Engineer
# Practice Exam 11 — ACE_Practice_Exam_01.md

---

> **Exam Instructions**
> - This practice exam contains **20 multiple-choice questions**.
> - Each question has exactly **4 answer choices (A, B, C, D)**.
> - Select the **single best answer** for each question.
> - Recommended time: **40 minutes**.
> - Answer Key with full explanations is provided at the end.

---

## Domain Coverage Map

| Domain | Weight | Questions in This Exam |
|---|---|---|
| 1 — Setting up a cloud solution environment | ~20% | Q1, Q2, Q3, Q4 |
| 2 — Planning and implementing a cloud solution | ~30% | Q5, Q6, Q7, Q8, Q9, Q10 |
| 3 — Ensuring successful operation of a cloud solution | ~30% | Q11, Q12, Q13, Q14, Q15, Q16 |
| 4 — Configuring access and security | ~20% | Q17, Q18, Q19, Q20 |

---

## Questions

---

### Question 1
*(Domain 1 — Easy)*

Your organization is adopting Google Cloud for the first time. You need to structure your cloud environment so that different business units can be billed separately, have isolated permissions, and share common networking resources managed centrally by IT. Which resource hierarchy best supports these requirements?

A. Create one project per business unit, configure separate VPCs in each project, and manage billing via labels.

B. Create an Organization node, then Folders per business unit each containing their own Projects, and use a Shared VPC hosted in a separate host project managed by IT.

C. Create an Organization node with one large project shared across all business units, and use IAM conditions to isolate permissions.

D. Create a Billing Account per business unit and attach all projects directly to the Organization without folders.

---

### Question 2
*(Domain 1 — Medium)*

A company's security team requires that no Google Cloud project within the organization can have a public IP address assigned to any Compute Engine VM. They want this constraint enforced automatically for all current and future projects. What is the most effective approach?

A. Create a VPC firewall rule in each project that blocks all external traffic.

B. Apply the `constraints/compute.vmExternalIpAccess` Organization Policy constraint at the Organization level, setting it to `Deny All`.

C. Write a Cloud Function triggered by Pub/Sub that monitors new VM creation events and removes any external IP addresses.

D. Train all developers to never assign external IPs, and perform monthly audits using Cloud Asset Inventory.

---

### Question 3
*(Domain 1 — Medium)*

Your team is setting up a new Google Cloud project. You need to provision Google Cloud Observability (formerly Stackdriver) resources, but the Cloud Monitoring API is not responding to requests. What is the most likely cause and resolution?

A. Cloud Monitoring requires a paid tier; upgrade the billing account to a Business tier.

B. The Cloud Monitoring API has not been enabled in the project; enable it via the API & Services console or `gcloud services enable monitoring.googleapis.com`.

C. Cloud Monitoring is only available in specific regions; move the project to `us-central1`.

D. Cloud Monitoring requires the project to have at least 5 active Compute Engine VMs before the API activates.

---

### Question 4
*(Domain 1 — Hard)*

Your enterprise uses on-premises Active Directory (AD) for identity management and wants employees to log into Google Cloud console using their existing AD credentials, without synchronizing passwords to Google Cloud. The solution must support thousands of users and integrate with SAML 2.0. Which approach should you implement?

A. Use Cloud Identity with manual user provisioning and configure each user's Google account to use an AD password.

B. Configure Workforce Identity Federation with your AD-connected identity provider (e.g., AD FS or Azure AD) as a SAML 2.0 external IdP, mapped to a Workforce Identity Pool.

C. Implement Cloud Identity LDAP with direct AD connector and enable SSO via LDAP pass-through.

D. Provision all AD users manually in Cloud Identity, then use Google's Password Sync tool to mirror AD passwords to Google accounts.

---

### Question 5
*(Domain 2 — Easy)*

A startup needs to deploy a stateless containerized web API that receives unpredictable traffic bursts—sometimes zero requests for hours, then thousands per minute. The team wants zero infrastructure management and automatic scaling to zero when idle to minimize costs. Which compute option is most appropriate?

A. Compute Engine Managed Instance Group with autoscaling.

B. GKE Autopilot cluster with Horizontal Pod Autoscaler.

C. Cloud Run.

D. Cloud Run functions (2nd gen).

---

### Question 6
*(Domain 2 — Medium)*

Your application requires a relational database that must remain available across two regions with automatic failover, strong consistency, and a maximum tolerable downtime of under 30 seconds. It currently processes approximately 5,000 write transactions per second. Which database service should you choose?

A. Cloud SQL with a regional read replica promoted manually on failure.

B. Cloud Spanner with a multi-region configuration.

C. Firestore in Native mode with multi-region location.

D. AlloyDB with a cross-region secondary instance.

---

### Question 7
*(Domain 2 — Medium)*

You need to transfer 200 TB of data from an on-premises NFS storage system to Cloud Storage on a recurring nightly schedule. The on-premises network has a 1 Gbps dedicated internet connection. Which data transfer method is most appropriate?

A. Use `gsutil -m cp` with a cron job from an on-premises server.

B. Use the Storage Transfer Service with a transfer agent installed on-premises, scheduled for nightly execution.

C. Use the `gcloud storage cp` command with the `--recursive` flag from a Compute Engine VM that mounts the NFS share.

D. Ship hard drives using Transfer Appliance every night.

---

### Question 8
*(Domain 2 — Hard)*

Your team deploys a three-tier application on Google Cloud. The web tier runs on Compute Engine VMs behind an external HTTP(S) Load Balancer. The application tier runs on GKE. The database tier runs on Cloud SQL (PostgreSQL). Security requirements state: web VMs must be reachable from the internet on port 443 only; app-tier GKE pods must reach the database on port 5432; no pod should be directly reachable from the internet. Which combination of controls achieves this with least privilege?

A. One VPC firewall rule allowing 0.0.0.0/0 on port 443 targeting web VMs; another rule allowing all internal traffic between subnets.

B. A VPC firewall ingress rule allowing 0.0.0.0/0 on port 443 targeting web VMs by network tag; a firewall ingress rule allowing the GKE pod CIDR to the Cloud SQL instance on port 5432; GKE cluster configured as private with no external node IPs; no default-allow-internal rule for pod-to-internet traffic.

C. Cloud NGFW policy with a global allow-all rule for internal RFC 1918 ranges and a deny rule for all internet traffic except port 443 applied at the Organization level.

D. Deploy all tiers in the same subnet, use IAM conditions to restrict which services can call each other, and enable VPC Service Controls.

---

### Question 9
*(Domain 2 — Medium)*

A development team wants to use Terraform to provision Google Cloud resources, but the organization requires that all infrastructure changes pass through a centralized CI/CD pipeline and that Terraform state be shared safely across team members. Which setup best meets these requirements?

A. Each developer runs Terraform locally with a local `terraform.tfstate` file and pushes changes to Git.

B. Store Terraform state in a Cloud Storage bucket with versioning enabled and object locking; run `terraform apply` from a Cloud Build pipeline triggered by pull request merges.

C. Use Cloud Shell for all Terraform operations so that the state is stored on the Cloud Shell persistent disk shared by all team members.

D. Store state in a Git repository alongside the Terraform code and use file locking via Git branch protection rules.

---

### Question 10
*(Domain 2 — Hard)*

Your organization runs a data analytics pipeline on Dataflow. A new regulation requires that all data in transit and at rest within the pipeline be encrypted with keys managed by your security team, with the ability to revoke key access instantly. Which encryption approach satisfies this requirement?

A. Use Google default encryption (Google-managed keys); this is sufficient for most regulatory frameworks.

B. Configure Customer-Managed Encryption Keys (CMEK) using Cloud KMS, create a key ring with a customer-managed key, and grant the Dataflow service account the `cloudkms.cryptoKeyEncrypterDecrypter` role on that key.

C. Use client-side encryption in the application code before data enters Dataflow, and store the encryption keys in Secret Manager.

D. Enable VPC Service Controls around the Dataflow API to prevent unauthorized data exfiltration; encryption is handled automatically by Google.

---

### Question 11
*(Domain 3 — Easy)*

A Compute Engine VM in `us-central1-a` is running a business-critical application. You want to protect against data loss from accidental disk corruption. What is the recommended approach to create a point-in-time backup of the VM's boot disk that can be restored quickly?

A. Copy the disk data to a Cloud Storage bucket using `gsutil`.

B. Create a snapshot of the persistent disk using `gcloud compute disks snapshot` or the Cloud Console, and schedule automated snapshots using a snapshot schedule policy.

C. Detach the disk from the VM, clone it to a new disk in another zone, and re-attach the original.

D. Use `rsync` from inside the VM to mirror the filesystem to a Cloud Storage FUSE mount.

---

### Question 12
*(Domain 3 — Medium)*

You manage a GKE cluster running multiple microservices. After a recent deployment, one of your Pods is crashing repeatedly. You need to view the application logs from the crashed Pod, including logs from previous container restarts. Which `kubectl` command retrieves logs from the previous container instance?

A. `kubectl logs <pod-name> --all-containers`

B. `kubectl logs <pod-name> --previous`

C. `kubectl describe pod <pod-name>`

D. `kubectl get events --namespace=default`

---

### Question 13
*(Domain 3 — Medium)*

Your Cloud Run service is experiencing high latency under peak load. Metrics show CPU utilization reaching 95% and request concurrency at the maximum configured value of 80. The service processes CPU-intensive image transformations. What is the most effective immediate tuning action?

A. Increase the maximum number of Cloud Run instances to allow more horizontal scaling.

B. Increase Cloud Run minimum instances to eliminate cold starts.

C. Reduce the concurrency setting to a lower value (e.g., 10) so that each instance handles fewer simultaneous requests, and increase CPU allocation to 2 vCPUs.

D. Switch from Cloud Run to Compute Engine with a larger machine type.

---

### Question 14
*(Domain 3 — Hard)*

Your team needs to analyze VPC traffic patterns between your GKE cluster and a Cloud SQL instance to investigate a suspected data exfiltration incident. You need to see source/destination IPs, ports, protocols, and byte counts for all accepted and rejected flows. Which logging feature provides this data and where should you look?

A. Enable Cloud Audit Logs (Data Access) for the Compute Engine API; query logs in Cloud Logging.

B. Enable VPC Flow Logs on the subnet where the GKE nodes reside; query the flow log entries in Cloud Logging using the `compute.googleapis.com/vpc_flows` log name.

C. Enable Firewall Rules Logging on all firewall rules and query denied traffic logs in Cloud Logging.

D. Deploy a network packet capture agent on each GKE node and export PCAP files to Cloud Storage.

---

### Question 15
*(Domain 3 — Medium)*

You receive an alert that a Cloud SQL for PostgreSQL instance is running out of disk space. The instance has automatic storage increase disabled. Which sequence of actions resolves the immediate risk and prevents recurrence with the least disruption?

A. Delete old data from the database to free space, then re-enable the instance.

B. In the Cloud SQL console, edit the instance to increase the storage capacity; then enable the automatic storage increase setting so future growth is handled without manual intervention.

C. Create a new Cloud SQL instance with more storage, export the database using Cloud SQL export, import into the new instance, and update the application connection string.

D. Take a Cloud SQL backup, delete the instance, recreate it with more storage, and restore from backup.

---

### Question 16
*(Domain 3 — Hard)*

An application deployed on Compute Engine is intermittently slow. Cloud Monitoring shows normal CPU and memory metrics. A developer suspects the issue is in a specific function that makes external HTTP calls. Which Google Cloud observability tool provides distributed tracing with per-span latency data to identify the slow code path?

A. Cloud Logging — filter for slow log entries by response time.

B. Cloud Profiler — analyze CPU flame graphs to find the hot function.

C. Cloud Trace — examine the trace waterfall to identify which span (function or external call) contributes most to latency.

D. Cloud Monitoring Uptime Checks — review historical response times by region.

---

### Question 17
*(Domain 4 — Easy)*

A new junior developer joins your team and needs read-only access to view Cloud Storage objects in a specific bucket, but should not be able to list, create, or delete any other resources in the project. Following the principle of least privilege, which IAM configuration is correct?

A. Grant the developer the `roles/viewer` role at the project level.

B. Grant the developer the `roles/storage.objectViewer` role at the bucket level (conditional IAM binding scoped to that bucket's resource).

C. Grant the developer the `roles/storage.admin` role at the bucket level so they have full control of only that bucket.

D. Grant the developer the `roles/editor` role at the project level and instruct them not to modify anything.

---

### Question 18
*(Domain 4 — Medium)*

Your application running on a Compute Engine VM needs to read secrets from Secret Manager and write metrics to Cloud Monitoring. You want to follow security best practices. Which approach is most appropriate?

A. Hardcode the service account key JSON file in the VM's startup script and set it as the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.

B. Create a dedicated service account with only `roles/secretmanager.secretAccessor` and `roles/monitoring.metricWriter` roles, attach it to the Compute Engine VM, and use Application Default Credentials (ADC) in the application code.

C. Grant the Compute Engine default service account the `roles/owner` role at the project level to ensure the application can access all necessary resources.

D. Generate a long-lived API key in the Cloud Console, embed it in the application, and rotate it annually.

---

### Question 19
*(Domain 4 — Medium)*

A team member has left the organization. Their user account has been disabled in Cloud Identity. However, several Cloud Run services and Pub/Sub subscriptions still run as a user-managed service account that the former employee created. You need to audit which resources this service account can access and ensure no unauthorized access persists. Which steps should you take?

A. Delete the service account immediately; Google Cloud will automatically remove all its IAM bindings from all resources.

B. Use `gcloud iam service-accounts get-iam-policy` to check who can impersonate the service account; use Cloud Asset Inventory or `gcloud projects get-iam-policy` to find all IAM bindings for this service account; review and remove any unnecessary permissions; rotate the service account key if a key exists.

C. Change the service account's display name to include "DEPRECATED" to warn other team members, and schedule a review for next quarter.

D. Create a new service account with identical permissions and update all services to use it; the old service account will be cleaned up automatically.

---

### Question 20
*(Domain 4 — Hard)*

Your organization runs a multi-tenant SaaS application on Google Cloud. Each tenant's data is stored in a separate Cloud Storage bucket. You must ensure that one tenant's application code running on Compute Engine VMs cannot access another tenant's bucket—even if the VMs share the same VPC and the same project. IAM bindings alone are insufficient because of a compromise risk in the shared project. Which additional Google Cloud security control enforces this boundary at the API level?

A. Apply separate VPC firewall rules for each tenant's VM subnet, blocking access to other tenants' bucket CIDRs.

B. Use VPC Service Controls to create a service perimeter around each tenant's resources, restricting Cloud Storage API access to only authorized identities and networks for that tenant.

C. Enable Private Google Access on all subnets and restrict DNS so tenant VMs cannot resolve other tenants' bucket URLs.

D. Use bucket-level IAM and signed URLs with short expiration times; this is sufficient to prevent cross-tenant access.

---

---

# Answer Key and Explanations

---

## Question 1
**Correct Answer: B**

**Why B is correct:**
An Organization node is the root of the Google Cloud resource hierarchy, which enables centralized policy management. Folders allow logical grouping by business unit, providing scope for IAM and organizational policies. Projects within those folders isolate workloads and billing attribution. Shared VPC (hosted in a designated host project) allows IT to centrally manage networking (subnets, firewall rules, routes) while service projects in each business unit folder can use those shared network resources. This is the canonical enterprise pattern recommended by Google Cloud.

**Why A is incorrect:**
Separate VPCs per project prevent centralized network management and create networking silos. Labels help with cost attribution reporting but do not enforce billing isolation—projects must be linked to separate billing accounts or tracked separately. This approach lacks the policy hierarchy control offered by folders.

**Why C is incorrect:**
A single shared project collapses all business units into one IAM and quota boundary, making isolation extremely difficult. IAM conditions can restrict some actions but cannot cleanly replicate the strong isolation boundary that separate projects provide. This also creates a blast radius risk if the project is misconfigured.

**Why D is incorrect:**
Billing accounts per business unit is a valid billing isolation strategy, but attaching all projects directly to the Organization without folders sacrifices the ability to apply folder-level IAM policies and organizational policies scoped to business units. Folder structure is essential for manageability at scale.

---

## Question 2
**Correct Answer: B**

**Why B is correct:**
Organization Policies in Google Cloud provide guardrails that are enforced at the GCP API level—they override individual project configurations and apply to all current and future resources within the scope (Organization, Folder, or Project). The `constraints/compute.vmExternalIpAccess` constraint, when set to `Deny All` at the Organization level, prevents any project from assigning external IPs to VMs, regardless of what individual project owners configure. This is the authoritative, scalable enforcement mechanism.

**Why A is incorrect:**
VPC firewall rules block *traffic* but do not prevent VMs from being *assigned* external IP addresses. A VM can have an external IP and still be reachable via that IP if no firewall rule blocks it. Additionally, creating a firewall rule in *each* project is operationally burdensome and does not scale.

**Why C is incorrect:**
A reactive Cloud Function approach is error-prone: there is a window between VM creation and the function execution during which the VM has a public IP. This is not a preventive control; it is a compensating detective control. It also adds operational complexity and cost.

**Why D is incorrect:**
Relying on developer behavior and periodic audits is not a security control—it is a process that can fail. Monthly audits create a compliance gap window of up to 30 days. This violates the principle of enforcing security policy through automated technical controls.

---

## Question 3
**Correct Answer: B**

**Why B is correct:**
Google Cloud APIs must be explicitly enabled in each project before they can be used. A newly created project does not have all APIs enabled by default. The Cloud Monitoring API (`monitoring.googleapis.com`) must be enabled either through the Cloud Console under "APIs & Services > Library" or via the `gcloud services enable monitoring.googleapis.com` command. Until enabled, API calls return a "API not enabled" or "403" error.

**Why A is incorrect:**
Cloud Monitoring does not have a "paid tier" in the sense described. While certain advanced features (e.g., premium log storage) may have cost implications, the core Cloud Monitoring API is available for all projects with a billing account. The issue is API enablement, not billing tier.

**Why C is incorrect:**
Cloud Monitoring is a global service with a global API endpoint. It is not restricted to specific regions. The project's region or zone has no bearing on whether the Cloud Monitoring API is accessible.

**Why D is incorrect:**
Cloud Monitoring does not require a minimum number of VMs to activate. It can be used in projects with no Compute Engine VMs, for example to monitor Cloud Run services, GKE clusters, or custom metrics. The prerequisite is solely API enablement.

---

## Question 4
**Correct Answer: B**

**Why B is correct:**
Workforce Identity Federation allows external identities (from an enterprise IdP such as AD FS, Azure AD, or Okta) to authenticate to Google Cloud using SAML 2.0 or OIDC, without requiring user accounts to be created in Cloud Identity or Google Workspace. Crucially, passwords are never synchronized to Google—authentication happens at the external IdP, and Google Cloud validates the resulting assertion or token. This scales to thousands of users through the IdP's group and user management and is the Google-recommended approach for large enterprise SSO with existing AD infrastructure.

**Why A is incorrect:**
Manual user provisioning in Cloud Identity does not eliminate password synchronization—users would have separate Google accounts. This approach does not leverage the existing AD investment and creates a management burden (onboarding/offboarding) at scale.

**Why C is incorrect:**
"Cloud Identity LDAP" does not provide the described SAML 2.0 SSO capability for console authentication. Cloud Identity does support LDAP for certain use cases (e.g., apps that use LDAP protocol), but it is not a mechanism for federating AD authentication to the Google Cloud console at enterprise scale without password sync.

**Why D is incorrect:**
Using Google's Password Sync tool *does* synchronize AD passwords to Google accounts, which is explicitly excluded by the requirement. Additionally, manual provisioning at thousands-of-users scale is operationally unsustainable without directory synchronization tooling (like Google Cloud Directory Sync), and even then this approach still copies password hashes.

---

## Question 5
**Correct Answer: C**

**Why C is correct:**
Cloud Run is Google Cloud's managed serverless container platform designed precisely for this scenario: stateless containerized workloads with unpredictable or spiky traffic. Cloud Run scales to zero instances (and incurs no cost) when there are no incoming requests, and scales out automatically within seconds when traffic arrives. It eliminates all infrastructure management (no cluster, no node pool, no autoscaler configuration). The billing model (per request + CPU/memory per 100ms) is optimal for bursty-with-idle workloads.

**Why A is incorrect:**
Compute Engine Managed Instance Groups (MIGs) with autoscaling can handle variable traffic, but scaling is VM-based and takes minutes—not seconds. They do not scale to zero by default (a minimum of 1 VM is typically needed for responsiveness). There is also significant infrastructure management overhead (OS patching, health checks, instance templates, etc.).

**Why B is incorrect:**
GKE Autopilot removes node management but still requires cluster-level costs (cluster management fee applies 24/7, ~$0.10/hour in many regions). GKE does not natively scale to zero pods without additional tooling (e.g., KEDA), and even with scale-to-zero, cold starts on GKE are longer than Cloud Run. GKE is appropriate for more complex, stateful, or multi-container applications.

**Why D is incorrect:**
Cloud Run functions (2nd gen) is a valid serverless option and also scales to zero. However, functions are designed for event-driven, single-purpose function execution, while the scenario describes a web API (typically a multi-endpoint containerized service). Cloud Run is the more natural fit for a containerized web API. Cloud Run functions 2nd gen actually runs on Cloud Run infrastructure, but the primary abstraction for containerized services is Cloud Run itself.

---

## Question 6
**Correct Answer: B**

**Why B is correct:**
Cloud Spanner is Google Cloud's horizontally scalable, globally distributed relational database offering strong external consistency (serializable isolation) across regions. A multi-region Spanner configuration provides automatic failover with RPO of 0 (no data loss) and RTO measured in seconds (typically under 10 seconds for automatic leader failover), well within the 30-second requirement. Spanner is designed for high-throughput transactional workloads and can handle thousands of writes per second per node, scalable by adding nodes.

**Why A is incorrect:**
Cloud SQL supports read replicas, but promoting a read replica to a primary is a manual operation that requires human intervention—it does not provide automatic failover across regions. Cloud SQL High Availability (HA) operates within a single region (standby in a different zone), not cross-region. A 30-second RTO for a cross-region automatic failover is not achievable with Cloud SQL.

**Why C is incorrect:**
Firestore in Native mode supports multi-region configurations with strong consistency for Firestore operations. However, Firestore is a NoSQL document database, not a relational database. It does not support SQL queries, relational schemas, or ACID transactions across collections at the scale described. It is not appropriate for a workload described as relational.

**Why D is incorrect:**
AlloyDB is a PostgreSQL-compatible, high-performance managed database for OLTP workloads. It does support cross-region secondary instances, but as of the current service design, cross-region failover in AlloyDB requires manual promotion of the secondary. It does not provide the fully automatic, sub-30-second cross-region failover that multi-region Spanner delivers natively.

---

## Question 7
**Correct Answer: B**

**Why B is correct:**
Storage Transfer Service is Google's managed data transfer service designed for large-scale, scheduled data ingestion from on-premises systems, other cloud providers, or Cloud Storage buckets. For on-premises NFS sources, you install **transfer agents** (Docker containers) on on-premises machines that have access to the NFS mount. The agents connect to the Storage Transfer Service, which orchestrates the transfer, handles deduplication, tracks progress, and supports scheduling. This is the recommended Google-native solution for recurring large-scale on-premises to Cloud Storage transfers, providing parallelism, retry logic, and operational visibility in the Google Cloud console.

**Why A is incorrect:**
While `gsutil -m cp` with a cron job works for small, one-time, or simple recurring transfers, it lacks the enterprise features of Storage Transfer Service: no centralized progress tracking, no built-in retry/resume for partial failures, no management UI, and poor parallelism management for 200 TB at scale. It also requires a persistent on-premises machine running the cron job and the full gsutil toolchain.

**Why C is incorrect:**
Mounting an NFS share on a Compute Engine VM would require either a VPN or Interconnect to reach the on-premises NFS server, adding latency and cost. Data would travel from on-premises → Google network → Compute Engine VM → Google network → Cloud Storage, doubling the network traversal unnecessarily. This is inefficient and architecturally wrong for on-premises-to-GCS transfers.

**Why D is incorrect:**
Transfer Appliance is Google's physical data transfer device, appropriate for one-time or infrequent transfers of very large datasets (typically hundreds of TB to PB) where the network bandwidth would make online transfer impractical or too slow. However, the scenario specifies a nightly recurring schedule, which means data must be transferred frequently (not shipped on physical hardware) and the 1 Gbps connection (capable of ~10 TB/day) is sufficient for nightly differential transfers.

---

## Question 8
**Correct Answer: B**

**Why B is correct:**
This answer applies the principle of least privilege at each tier using the appropriate GCP controls. Network tags on web VMs allow the firewall rule to target only those VMs. Restricting internet ingress to port 443 on tagged VMs limits the attack surface. The GKE cluster runs as a private cluster (nodes have no external IPs, pods are not internet-routable). A specific firewall rule allows pod CIDR to Cloud SQL on port 5432 only—no broad internal allow-all rule is needed. This is the minimum set of permissions required for each tier to function.

**Why A is incorrect:**
Allowing all internal traffic between subnets violates least privilege. If any internal workload is compromised, it can reach all other subnets freely. The web VM ingress rule allowing 0.0.0.0/0 port 443 is correct, but the broad internal allow rule is a significant security gap.

**Why C is incorrect:**
A global allow-all rule for RFC 1918 ranges grants all internal resources unrestricted access to each other—identical to the problem in option A. Applying this at the Organization level means it applies to all projects, making it even more permissive. Cloud NGFW policies are a valid tool, but the policy described here is not least-privilege.

**Why D is incorrect:**
All resources in the same subnet does not enforce network-layer isolation between tiers. IAM conditions control *API-level* access, not network-level traffic flows—a compromised pod could still initiate direct TCP connections to the Cloud SQL IP if no firewall rules block it. VPC Service Controls add a useful API-level perimeter, but they do not replace network firewall controls for tier-to-tier traffic isolation.

---

## Question 9
**Correct Answer: B**

**Why B is correct:**
Storing Terraform state in a Cloud Storage bucket is the standard remote backend for Google Cloud. Enabling versioning ensures historical state is preserved for rollbacks. Object locking (or state locking via the GCS backend's built-in locking mechanism) prevents concurrent `terraform apply` runs from corrupting state. Running Terraform from Cloud Build pipelines ensures all changes pass through the centralized CI/CD process, enabling review, audit logging, and approval gates before infrastructure changes are applied. This is Google's recommended pattern for enterprise Terraform usage.

**Why A is incorrect:**
Local state files on developer machines create multiple problems: state can diverge between developers, there is no locking, state files can be lost if the machine is replaced, and there is no enforced review process. This also means developers bypass the centralized pipeline requirement entirely.

**Why C is incorrect:**
Cloud Shell persistent disk is per-user—each developer has their own Cloud Shell home directory. State stored on one developer's Cloud Shell persistent disk is not accessible to other team members. This does not provide shared state. Additionally, operations run directly in Cloud Shell bypass the CI/CD pipeline requirement.

**Why D is incorrect:**
Storing Terraform state in a Git repository is an anti-pattern. State files contain sensitive resource metadata (including some secrets), binary-style diffs make Git history hard to use, and Git does not provide true file locking—concurrent merges can corrupt state. Terraform's official documentation explicitly recommends against storing state in version control.

---

## Question 10
**Correct Answer: B**

**Why B is correct:**
Customer-Managed Encryption Keys (CMEK) via Cloud KMS allow the customer to create, manage, and control the lifecycle of encryption keys used by Google Cloud services (including Dataflow). By controlling the key in Cloud KMS, the customer can revoke access instantly (by disabling the key or removing the service account's permission to use it)—at which point Dataflow cannot decrypt data at rest. Granting the Dataflow service account the `cloudkms.cryptoKeyEncrypterDecrypter` role on the specific key follows least privilege. This satisfies both key management control and the revocation requirement.

**Why A is incorrect:**
Google-managed keys (default encryption) are managed entirely by Google. While they are cryptographically strong and suitable for many use cases, the customer cannot revoke or rotate these keys independently. This fails the requirement for security team control over keys with instant revocation capability.

**Why C is incorrect:**
Client-side encryption before data enters Dataflow may protect data from Google, but it requires custom application code and key management logic. It does not integrate with Google Cloud's native encryption for data at rest within Dataflow's shuffle and persistent storage, and storing keys in Secret Manager does not provide the same centralized key governance, rotation, and revocation capabilities as Cloud KMS.

**Why D is incorrect:**
VPC Service Controls restrict which identities and networks can call Google Cloud APIs—they are an access boundary control, not an encryption control. They do not manage encryption keys and do not provide the ability to revoke data decryption access. Encryption at rest is handled automatically by Google, but VPC SC does not give the customer control over the encryption keys.

---

## Question 11
**Correct Answer: B**

**Why B is correct:**
Persistent Disk snapshots are the standard Google Cloud mechanism for point-in-time backups of Compute Engine disks. Snapshots are incremental (after the first full snapshot, only changed blocks are stored), globally available (can be used to create disks in any zone), and support scheduled snapshot policies for automation. The `gcloud compute disks snapshot` command or the Cloud Console snapshot schedule feature allows defining a retention policy and schedule (e.g., hourly, daily). This is Google's recommended approach for disk backup.

**Why A is incorrect:**
Copying disk data to Cloud Storage using `gsutil` would require either: (a) stopping the VM and detaching the disk, or (b) using application-level backup while the VM runs. Neither produces a block-level consistent disk image as efficiently as a snapshot. This approach is also slower and more complex to restore from—you cannot simply create a new disk from a Cloud Storage file without additional steps.

**Why C is incorrect:**
Detaching a disk from a running VM, cloning it, and re-attaching is disruptive (usually requires stopping the VM for the original disk), operationally complex, and does not produce a true point-in-time snapshot efficiently. It also does not address the scheduling and automation requirement for ongoing protection.

**Why D is incorrect:**
`rsync` to Cloud Storage FUSE is a filesystem-level copy, not a block-level disk backup. FUSE mounts on Compute Engine have performance limitations for large-scale data transfers. More critically, this creates a filesystem-level backup, not a disk image—restoring from it requires a full OS reinstall and filesystem reconstruction, not a simple disk restore. It also risks data inconsistency if files change during the rsync.

---

## Question 12
**Correct Answer: B**

**Why B is correct:**
`kubectl logs <pod-name> --previous` is the specific flag that retrieves logs from the *previously terminated* container instance within a Pod. When a container crashes and Kubernetes restarts it (creating a new container), the `--previous` flag tells kubectl to fetch logs from the container that was running before the current one. This is essential for post-mortem debugging of crash-looping pods where the current container instance may not yet have crashed or may have a different state.

**Why A is incorrect:**
`kubectl logs <pod-name> --all-containers` retrieves logs from *all containers currently running* in the Pod (useful for multi-container pods), but it does not retrieve logs from *previous* (already terminated) container instances. It would not show the logs from the crashed iteration.

**Why C is incorrect:**
`kubectl describe pod <pod-name>` provides metadata about the Pod: events, resource requests, node assignment, container status, restart count, last exit code, and last exit reason. While this is valuable for understanding *why* a container crashed (exit code, OOMKilled, etc.), it does not provide the actual application logs emitted before the crash.

**Why D is incorrect:**
`kubectl get events --namespace=default` shows Kubernetes cluster events (scheduled, pulled, created, started, killed, back-off events) for resources in the namespace. This helps understand the sequence of Kubernetes operations but does not contain application-level log output from the container's stdout/stderr.

---

## Question 13
**Correct Answer: C**

**Why C is correct:**
For CPU-intensive workloads, the key insight is that high concurrency (many requests handled simultaneously by one instance) combined with high CPU usage means each request is CPU-starved due to contention. Reducing concurrency ensures each Cloud Run instance handles fewer requests simultaneously, giving each request more CPU share. Increasing CPU allocation to 2 vCPUs doubles the compute available per instance, directly addressing the CPU saturation. Cloud Run automatically scales out more instances (limited by max instances) when individual instances are at capacity, so lower concurrency + more CPU per instance results in better per-request latency.

**Why A is incorrect:**
Increasing the maximum number of instances allows more horizontal scaling, which is helpful for throughput but does not directly address *latency per request*. If each instance is CPU-saturated at the current concurrency level, simply allowing more instances doesn't fix the fact that each request is competing for CPU within an instance. Increasing max instances is a necessary complement but not the *primary* tuning action for CPU-bound latency.

**Why B is incorrect:**
Increasing minimum instances reduces cold start latency (the time for a new instance to start from zero). The scenario describes high latency under peak load with instances already running (evidenced by 95% CPU and high concurrency metrics). Cold starts are not the bottleneck here; CPU saturation is.

**Why D is incorrect:**
Migrating to Compute Engine is a major architectural change that requires significant effort and reintroduces infrastructure management overhead. It may eventually be warranted for very high sustained loads, but it is not the most effective *immediate tuning action* when Cloud Run configuration parameters (concurrency, CPU, max instances) can address the issue within the current architecture.

---

## Question 14
**Correct Answer: B**

**Why B is correct:**
VPC Flow Logs capture metadata about IP flows (accepted and rejected) within a VPC subnet, including: source and destination IP, source and destination port, protocol, bytes transferred, packets, and whether the flow was allowed or denied. Enabling VPC Flow Logs on the subnet where GKE nodes reside will capture all traffic between the GKE pods (via node IPs) and the Cloud SQL instance. These logs are exported to Cloud Logging automatically and can be queried by log name `compute.googleapis.com/vpc_flows`. This is the purpose-built tool for network flow analysis in Google Cloud.

**Why A is incorrect:**
Cloud Audit Logs (Data Access) for the Compute Engine API log API-level operations (VM creation, disk attachment, firewall rule changes, etc.)—not network-level packet flows. They would show *who called what API*, not *which IP sent packets to which port*.

**Why C is incorrect:**
Firewall Rules Logging captures information about *whether a firewall rule allowed or denied a connection*, including source/destination IPs and ports. This is useful for security audits of firewall rule effectiveness. However, it only logs traffic that *matches a logged firewall rule*—it does not provide byte counts, flow duration, or comprehensive flow metadata for all traffic. VPC Flow Logs provide more complete flow telemetry.

**Why D is incorrect:**
Deploying packet capture agents on GKE nodes is a valid deep-inspection technique but is operationally complex, requires privileged DaemonSet access, generates very large PCAP files, and is not a native Google Cloud feature. It is a last resort for protocol-level debugging, not the appropriate first step for investigating IP-level traffic patterns between services.

---

## Question 15
**Correct Answer: B**

**Why B is correct:**
Cloud SQL storage can be increased without downtime or data migration—it is an online operation for most instance types. Editing the instance in the Cloud Console to increase storage size resolves the immediate risk quickly. Enabling automatic storage increase (a setting that allows Cloud SQL to grow storage automatically when usage approaches the limit, up to a configurable maximum) prevents recurrence without manual intervention. This combination addresses both the immediate problem and the root cause with the least disruption.

**Why A is incorrect:**
Deleting data to free space may be appropriate in some cases, but it destroys data—which is likely not acceptable. Additionally, "re-enabling the instance" is not a meaningful step since the Cloud SQL instance would continue running (with an I/O error when disks fill) rather than being in a stopped state. This option does not address the root cause.

**Why C is incorrect:**
Creating a new Cloud SQL instance and migrating is a valid approach for major version upgrades or significant architectural changes, but it is unnecessarily disruptive and time-consuming for a simple storage expansion. The export/import process can take a long time for large databases, during which the application is unavailable. Updating the connection string in the application also introduces deployment risk.

**Why D is incorrect:**
Deleting and recreating a Cloud SQL instance is extreme and risky. While a backup-restore cycle would work, it involves unnecessary downtime (deleting and recreating takes significant time), and there is a risk of backup/restore failure. Cloud SQL allows in-place storage expansion without requiring instance recreation, making this approach the wrong tool for the job.

---

## Question 16
**Correct Answer: C**

**Why C is correct:**
Cloud Trace is Google Cloud's distributed tracing service. It instruments applications (via OpenTelemetry or the Cloud Trace API) to create **traces**—hierarchical records of request processing. Each trace contains **spans** representing individual operations (e.g., a database query, an external HTTP call, a function execution). The trace waterfall view displays each span's start time and duration, making it immediately obvious which operation is adding latency. For an application making slow external HTTP calls, Cloud Trace would show exactly which span (the external call span) has elevated duration, pinpointing the bottleneck.

**Why A is incorrect:**
Cloud Logging can show log entries with timestamps and response time fields if the application logs them, but it does not provide the structured, hierarchical span-level view of request processing. Filtering logs by "slow responses" gives you *when* something was slow but not *where in the code path* the latency originated—especially for distributed calls across services.

**Why B is incorrect:**
Cloud Profiler analyzes CPU, memory, and thread usage by sampling the application at runtime and producing flame graphs. It identifies which functions consume the most CPU cycles—ideal for CPU-bound performance problems. However, if the latency is caused by waiting for an external HTTP call (I/O-bound, not CPU-bound), the profiler flame graph will show the function *blocking on I/O* but won't show the latency breakdown in the distributed request context that Trace provides.

**Why D is incorrect:**
Cloud Monitoring Uptime Checks measure whether a URL or endpoint is reachable and record response times from external probers. They provide availability and general response time trends but do not provide code-level or span-level tracing. They also measure from external vantage points—useful for SLI measurement but not for internal latency debugging.

---

## Question 17
**Correct Answer: B**

**Why B is correct:**
`roles/storage.objectViewer` grants permission to view (read and download) objects in Cloud Storage but not to list buckets, create/delete objects, or access any other GCP resources. By granting this role *at the bucket level* (using IAM binding on the specific bucket resource), the permission is scoped only to that bucket—not the entire project. This is the minimum set of permissions needed for the stated requirement and exemplifies the principle of least privilege: grant the minimum necessary permissions at the most specific resource scope possible.

**Why A is incorrect:**
`roles/viewer` at the project level grants read access to *all* GCP resources in the project—including viewing VM configurations, GKE clusters, Cloud SQL instances, IAM policies, and more. This is far more permissive than needed and violates least privilege. The developer should not be able to see configurations of resources beyond the specific bucket.

**Why C is incorrect:**
`roles/storage.admin` is the highest-privilege Cloud Storage role, granting full control including creating, deleting, and modifying buckets and all objects within them. This is the opposite of least privilege for a read-only use case—even though it's scoped to one bucket, granting admin rights when viewer rights are needed is incorrect.

**Why D is incorrect:**
`roles/editor` at the project level is even more permissive than `roles/viewer`—it grants read and write access to almost all GCP resources in the project. This vastly exceeds the required permissions and introduces serious security risk. Instructing someone not to use permissions they have is not a security control.

---

## Question 18
**Correct Answer: B**

**Why B is correct:**
Attaching a service account to a Compute Engine VM is the Google-recommended pattern for authenticating applications running on GCP. When a service account is attached to a VM, applications can use **Application Default Credentials (ADC)**—which automatically obtain credentials from the VM's metadata server without any key files—to call GCP APIs. Creating a *dedicated* service account (rather than using the default Compute Engine service account) and granting *only the required roles* (`secretmanager.secretAccessor` and `monitoring.metricWriter`) follows the principle of least privilege. No key files are stored on disk, eliminating a significant attack vector.

**Why A is incorrect:**
Hardcoding a service account key JSON file in a startup script is a severe security risk: the key is visible in the startup script metadata, stored on disk inside the VM, and could be leaked via instance metadata access or disk snapshots. Service account key files should be avoided wherever workload identity (ADC via metadata server) is possible, which it always is for code running on Compute Engine.

**Why C is incorrect:**
Granting `roles/owner` to the default Compute Engine service account is a critical security misconfiguration. The default service account is automatically attached to many Compute Engine VMs (unless explicitly disabled or replaced), so granting it Owner permissions gives *any VM in the project without a specific SA override* full control over the entire project. This violates least privilege at every level.

**Why D is incorrect:**
API keys are not appropriate for authenticating service-to-service calls for most GCP APIs. API keys are used primarily for public-facing APIs (like Maps), do not support fine-grained IAM permissions, cannot be scoped to specific resources, and are less secure than service account-based authentication. Annual rotation is also an inadequate key hygiene practice (Google recommends 90-day or shorter rotation for any long-lived credentials).

---

## Question 19
**Correct Answer: B**

**Why B is correct:**
A user-managed service account's IAM bindings persist after the creator's account is disabled—the service account's permissions are independent of the human who created it. The correct remediation involves: (1) auditing who can impersonate the service account (i.e., who has `roles/iam.serviceAccountTokenCreator` or `roles/iam.serviceAccountUser` on it) using `get-iam-policy`; (2) finding all resources where this SA has IAM bindings, using Cloud Asset Inventory (`gcloud asset search-all-iam-policies --query "policy:SERVICE_ACCOUNT_EMAIL"`) for a comprehensive cross-resource audit; (3) removing unnecessary bindings; (4) rotating any service account keys if they exist (keys could be in the former employee's possession).

**Why A is incorrect:**
Deleting a service account does **not** automatically remove its IAM policy bindings from all resources. When a service account is deleted, its bindings on various resources remain as "deleted principal" entries. This can cause unexpected behavior and does not clean up access. Additionally, deleting the SA immediately without auditing means you lose visibility into what the SA could access, and it may break Cloud Run services and Pub/Sub subscriptions still using it.

**Why C is incorrect:**
Renaming or adding a display name note is purely cosmetic—it has no effect on the service account's permissions or ability to be used. Any remaining keys can still be used for authentication, and existing IAM bindings remain fully functional. This is not a security remediation action.

**Why D is incorrect:**
Creating a new service account with identical permissions does not address the security concern—it duplicates the risk. The old service account with existing permissions and potentially existing keys still exists and can still be used. Not cleaning up the original SA leaves the security gap open. "Automatic cleanup" of unused service accounts does not happen in Google Cloud.

---

## Question 20
**Correct Answer: B**

**Why B is correct:**
VPC Service Controls create **service perimeters** that enforce access boundaries at the Google Cloud API level—independent of IAM, VPC network topology, or project structure. Within a perimeter, access to protected APIs (like Cloud Storage) is restricted to only the identities and networks defined in the perimeter's access policy. By creating per-tenant perimeters (or an ingress/egress policy mapping service accounts to specific buckets), even if a VM in the shared project has a valid access token, the VPC SC perimeter will reject API calls to another tenant's bucket if the VM/identity is not authorized for that perimeter. This provides enforcement at the API control plane level, beyond what IAM alone can achieve.

**Why A is incorrect:**
VPC firewall rules operate at the network layer (TCP/IP), controlling which IP addresses can connect to other IP addresses. Cloud Storage is accessed via the Google APIs public endpoint (`storage.googleapis.com`) or via Private Google Access—not via a tenant-specific IP address. Firewall rules cannot differentiate between API calls to tenant A's bucket versus tenant B's bucket because both calls go to the same Cloud Storage API endpoint IP ranges. Firewall rules do not understand API-level resource identity.

**Why C is incorrect:**
Private Google Access enables VMs without external IPs to reach Google APIs through internal routing. Restricting DNS to prevent resolution of bucket URLs would not prevent access if the VM already knows the correct URL or IP range (both buckets resolve to the same storage API endpoints). This is a fragile control that can be bypassed and does not provide a true security boundary.

**Why D is incorrect:**
Bucket-level IAM is the first line of defense and is important, but the question explicitly states that "IAM bindings alone are insufficient because of a compromise risk in the shared project." If the project is compromised (e.g., a malicious workload obtains a valid token for another tenant's service account through lateral movement within the shared project), IAM cannot prevent the cross-tenant access. Signed URLs with short expiration times add some mitigation but do not address the scenario where a valid service account credential is compromised within the same project. VPC Service Controls adds a defense-in-depth layer that enforces the boundary even with a valid credential.

---

*End of ACE_Practice_Exam_01.md*

---

> **Disclaimer:** This practice exam is intended for study purposes only. Question content is derived from the official Google Cloud ACE Exam Guide (June 2026 version) and publicly available Google Cloud documentation. It is not affiliated with or endorsed by Google LLC. Google Cloud service features may change; always verify against current official Google Cloud documentation.