# Google Cloud Associate Cloud Engineer
# Practice Exam 02

---

> **Total Questions:** 20  
> **Time Allowed:** 40 minutes (recommended)  
> **Domain Coverage:**  
> - Section 1 – Setting up a cloud solution environment (~20%) → 4 questions  
> - Section 2 – Planning and implementing a cloud solution (~30%) → 6 questions  
> - Section 3 – Ensuring the successful operation of a cloud solution (~30%) → 6 questions  
> - Section 4 – Configuring access and security (~20%) → 4 questions  

---

## Questions

---

### Question 1
*(Section 1 | Easy)*

Your company is setting up a new Google Cloud organization. Finance requires that all cloud spending be visible in a single billing report, but different departments need to be billed separately for their own resources. Which billing configuration satisfies both requirements?

A. Create one billing account per department and link all projects across all departments to a single master project.

❌ Error    B. Create a single billing account for the organization, link all projects to it, and use billing labels to attribute costs to departments.

    C. Create one billing account per department, link each department's projects to their respective billing account, and use BigQuery billing export at the organization level for consolidated reporting.

D. Create a single billing account, link all projects to it, and create separate projects per department with budget alerts assigned to each project.

---

### Question 2
*(Section 1 | Easy)*

You are configuring a new Google Cloud project for a development team. The team needs access to the Compute Engine, Cloud Storage, and BigQuery APIs. By default, which statement about APIs in a new Google Cloud project is correct?

A. All Google Cloud APIs are enabled by default in every new project.

    B. No APIs are enabled by default; all required APIs must be explicitly enabled before use.

C. Compute Engine and Cloud Storage APIs are enabled by default, but BigQuery must be enabled manually.

D. APIs are enabled automatically the first time a resource of that type is created in the project.

---

### Question 3
*(Section 1 | Medium)*

Your organization has a requirement that no Google Cloud VM instances may be created in the `us-east1` region due to data residency regulations. You need to enforce this constraint across all current and future projects under a specific folder without affecting projects in other folders. Which approach is correct?

A. Create a VPC firewall rule that blocks all traffic originating from `us-east1`.

    B. Apply an Organization Policy constraint `constraints/gcp.resourceLocations` with `us-east1` in the denied values list to the specific folder.

C. Assign a custom IAM role to all project owners under the folder that removes the `compute.instances.create` permission for the `us-east1` region.

D. Enable the `constraints/compute.disableInternetGroupAddresses` Organization Policy on the folder.

---

### Question 4
*(Section 1 | Hard)*

Your organization's security team wants to allow only specific corporate identities (not Google identities) to authenticate to Google Cloud resources. The corporate identities are managed in an external identity provider (IdP) that supports SAML 2.0. Employees should be able to access Google Cloud console and CLI without having individual Google accounts. Which feature should you configure?

A. Cloud Identity with Google-managed accounts synced from the external IdP via GCDS

    B. Workforce Identity Federation with the external SAML 2.0 IdP as the identity provider

C. Workload Identity Federation configured for user access

D. OAuth 2.0 client credentials flow with the external IdP as the authorization server

---

### Question 5
*(Section 2 | Easy)*

A data science team needs to run periodic machine learning training jobs that use large GPU resources. Jobs run for 2–4 hours and are triggered once per week. The team does not want to manage long-running VM infrastructure between jobs. Which compute approach is most appropriate?

A. Reserve a Compute Engine VM with a GPU and keep it running 24/7 for availability.

B. Use a Compute Engine Managed Instance Group (MIG) with GPU VMs and set the minimum size to 1.

    C. Submit the training job to Vertex AI Training (or use a custom training job on Vertex AI), which provisions GPU resources on demand and releases them after the job completes.

D. Deploy the training job to a GKE cluster with GPU node pools and scale to zero between jobs.

---

### Question 6
*(Section 2 | Medium)*

You are migrating a legacy application that requires a shared file system accessible simultaneously by multiple Compute Engine VMs. The file system currently uses NFS. Which Google Cloud storage solution should you choose?

A. Cloud Storage with FUSE (gcsfuse) mounted on each VM

B. Persistent Disk (zonal) shared across all VMs

    C. Filestore (NFS-based managed file storage)

D. Cloud Storage with parallel composite uploads

---

### Question 7
*(Section 2 | Medium)*

Your application uses Cloud Pub/Sub to process IoT sensor data. You expect millions of messages per second at peak load, and messages must be processed in the exact order they are received per sensor device. Which Pub/Sub configuration should you use?

A. Standard Pub/Sub subscription with multiple subscribers processing messages in parallel.

    B. Pub/Sub subscription with message ordering enabled, using the sensor device ID as the ordering key.

C. Pub/Sub Lite subscription with partition assignment per device.

D. Configure a Pub/Sub push subscription with a Cloud Run service and set concurrency to 1.

---

### Question 8
*(Section 2 | Hard)*

You are designing a multi-tier web application on Google Cloud. The frontend tier must be accessible from the internet globally with low latency. The backend API tier must only be reachable from the frontend tier, not from the internet. The database tier must only accept connections from the backend API tier. Which load balancing and network architecture correctly implements this design?

    A. Use a global external Application Load Balancer for the frontend, an internal Application Load Balancer for the backend, and Cloud SQL private IP for the database — all in the same VPC, with firewall rules restricting traffic between tiers.

B. Use a Network Load Balancer for the frontend, a global external Application Load Balancer for the backend, and a regional external Application Load Balancer for the database.

C. Use a global external Application Load Balancer for the frontend, expose the backend directly with public IPs, and restrict access using firewall rules based on source IP ranges.

D. Use a global external Application Load Balancer for the frontend and backend, and use a VPC firewall to block all database traffic except from the load balancer IP.

---

### Question 9
*(Section 2 | Medium)*

Your team wants to deploy a new microservice to Cloud Run. The service configuration, including environment variables, CPU, memory limits, and the container image, should be stored in version control and deployed consistently across development, staging, and production environments. Which approach aligns with Infrastructure as Code best practices for Cloud Run?

A. Use the Cloud Console UI to configure each Cloud Run service manually per environment.

    B. Write a Cloud Build `cloudbuild.yaml` file that runs `gcloud run deploy` with all parameters specified, and store it in the Git repository alongside the application code.

C. Use the Cloud Run UI to export the service configuration as a YAML file and copy it to each environment manually.

D. Maintain a separate Cloud Run service for each developer, configured via the gcloud CLI from each developer's local machine.

---

### Question 10
*(Section 2 | Hard)*

You need to migrate 200 TB of data from an on-premises NAS storage system to Cloud Storage. The on-premises environment has a 1 Gbps internet connection shared with business traffic. The migration must complete within 2 weeks and should minimize disruption to ongoing business operations. Which data transfer method is most appropriate?

❌ Error     A. Use `gsutil -m cp` with parallel threading over the existing 1 Gbps internet connection during off-peak hours.

B. Use Storage Transfer Service to schedule transfers over the internet connection during off-peak hours.

    C. Use the Transfer Appliance: request physical appliances from Google, copy 200 TB to them on-premises, and ship them to Google for ingestion into Cloud Storage.

D. Set up a Dedicated Interconnect connection and use Storage Transfer Service to transfer data over the private connection.

---

### Question 11
*(Section 3 | Easy)*

You have a Compute Engine VM that hosts a database. The VM's disk is nearly full. You need to increase the disk size with minimal downtime. What is the correct approach for a zonal Persistent Disk attached to a running Linux VM?

A. Detach the disk, create a new larger disk, copy data using `dd`, and reattach the new disk.

B. Take a snapshot of the disk, create a new larger disk from the snapshot, and swap it for the existing disk.

    C. Use `gcloud compute disks resize` to increase the disk size while the disk is attached to the running VM, then extend the filesystem with `resize2fs` or equivalent without stopping the VM.

D. Stop the VM, delete the existing disk, create a new larger disk, and restore data from the most recent backup.

---

### Question 12
*(Section 3 | Easy)*

Your team deploys a new version of a Cloud Run service. You want to gradually shift traffic from the current stable version to the new version, starting with 10% of traffic, to validate the new version before full rollout. Which Cloud Run feature enables this?

A. Cloud Run revision tags

    B. Cloud Run traffic splitting between revisions

C. Cloud Load Balancing weighted backend services

D. Cloud Run minimum instances configuration

---

### Question 13
*(Section 3 | Medium)*

A GKE workload is failing because its pods are being evicted and not rescheduled. When you run `kubectl describe pod <pod-name>`, you see the status `Evicted` and the message "The node was low on resource: memory." The pod's memory request is set to 256Mi and the limit is 4Gi. What is the most likely root cause and the correct remediation?

A. The pod's memory limit is too low. Increase the limit to 8Gi.

    B. The pod's memory request (256Mi) is much lower than the actual memory usage, causing the scheduler to over-provision the node. Increase the memory request to reflect the pod's actual memory consumption.

C. The node pool does not have enough CPU. Add more vCPUs to the node pool.

D. The pod has a liveness probe that is failing, causing kubelet to restart it, which appears as eviction.

---

### Question 14
*(Section 3 | Medium)*

Your organization uses Cloud Logging to capture logs from all Google Cloud services. Security requires that all logs be retained for 7 years for compliance. Cloud Logging's default retention is 30 days for most log buckets. What is the most cost-effective way to retain logs for 7 years?

A. Increase the Cloud Logging `_Default` log bucket retention period to 7 years (2,555 days).

    B. Create a log sink that exports all logs to a Cloud Storage bucket with a 7-year retention policy configured using Object Lifecycle Management and a retention lock.

C. Export logs to BigQuery and use table expiration to retain data for 7 years.

D. Create a Pub/Sub subscription for all logs and archive them to a Compute Engine VM's local disk.

---

### Question 15
*(Section 3 | Hard)*

Your Cloud SQL for MySQL production instance is experiencing high query latency. A recent application deployment added a new feature with several complex JOIN queries on large tables. You need to identify which queries are causing the performance issue without accessing the application code or redeploying. Which combination of tools should you use?

A. Cloud Monitoring → SQL Server Insights → Query Performance Insight

    B. Cloud Logging → filter for `cloudsql.googleapis.com/mysql-slow-query` log entries, then use Query Insights in Cloud SQL to analyze slow queries

C. Enable Cloud Trace on the Cloud SQL instance and analyze trace waterfalls.

D. SSH into the Cloud SQL instance and run `SHOW PROCESSLIST` directly.

---

### Question 16
*(Section 3 | Hard)*

You manage a Kubernetes deployment on GKE with 10 replicas. A critical bug fix must be deployed with zero downtime. During the rolling update, you need at most 2 pods unavailable at any time and at least 8 pods running throughout the update. Which deployment strategy configuration achieves this?

A. Set `strategy.type: Recreate` with `maxUnavailable: 2`.

    B. Set `strategy.type: RollingUpdate` with `maxUnavailable: 2` and `maxSurge: 0`.

❌ Error     C. Set `strategy.type: RollingUpdate` with `maxUnavailable: 2` and `maxSurge: 2`.

D. Set `strategy.type: RollingUpdate` with `maxUnavailable: 0` and `maxSurge: 2`.

---

### Question 17
*(Section 4 | Easy)*

A new team member needs to deploy applications to App Engine in a specific project but must not be able to modify IAM policies, manage billing, or access data in Cloud Storage or BigQuery. Which predefined IAM role should you assign at the project level?

A. `roles/editor`

    B. `roles/appengine.deployer`

C. `roles/appengine.appAdmin`

D. `roles/viewer`

---

### Question 18
*(Section 4 | Medium)*

Your security team requires that all administrative actions performed on Google Cloud resources be logged and that these logs cannot be disabled by project administrators. Which type of Cloud Audit Logs should you verify are enabled, and who controls whether they are enabled?

A. Data Access audit logs; they are enabled by default and cannot be disabled by anyone.

    B. Admin Activity audit logs; they are enabled by default and cannot be disabled — not even by Organization Administrators.

C. System Event audit logs; they must be enabled per service by the project administrator.

D. Policy Denied audit logs; they are enabled only when an Organization Policy violation occurs.

---

### Question 19
*(Section 4 | Medium)*

A Compute Engine VM running in Project A needs to read objects from a Cloud Storage bucket in Project B. The VM uses a service account (`vm-sa@project-a.iam.gserviceaccount.com`). No cross-project IAM binding exists. You need to grant access with the minimum required permissions. What should you do?

A. Grant `roles/storage.objectViewer` to `vm-sa@project-a.iam.gserviceaccount.com` on the specific Cloud Storage bucket in Project B.

    B. Grant `roles/storage.admin` to `vm-sa@project-a.iam.gserviceaccount.com` at the Project B level.

❌ Error     C. Create a new service account in Project B, grant it `roles/storage.objectViewer` on the bucket, and export its key for use on the VM in Project A.

D. Enable VPC Service Controls perimeter across both projects and share the bucket via a signed URL.

---

### Question 20
*(Section 4 | Hard)*

Your company is implementing a zero-trust security model for GKE workloads. Different microservices in the cluster need to communicate with each other, and you must enforce that only specific services can communicate (e.g., the `orders` service can call the `inventory` service, but `payments` cannot call `inventory` directly). You need mutual authentication and fine-grained authorization between pods. Which combination of features should you implement?

A. Configure Kubernetes NetworkPolicies to restrict pod-to-pod traffic based on label selectors.

    B. Enable Anthos Service Mesh (ASM) or Istio on the GKE cluster, configure mTLS (mutual TLS) between services, and apply AuthorizationPolicies to define which services can communicate.

C. Use GKE Workload Identity and Cloud IAM to control which service accounts can make API calls between pods.

D. Create separate GKE node pools for each microservice and use VPC firewall rules to control traffic between node pools.

---

## Answer Key

---

### Question 1
**Correct Answer: C**

**Why C is correct:**
Creating one billing account per department and linking each department's projects to their respective billing account achieves departmental billing separation — each department receives its own bill and can set its own budgets and alerts. Using BigQuery billing export at the organization level (or exporting all billing accounts' data to BigQuery) enables consolidated reporting across all departments in a single location. This is the correct structure described in the ACE exam guide Section 1.2: creating billing accounts, linking projects, and setting up billing exports.

**Why A is incorrect:**
Linking all projects to a "master project" is not a valid billing concept. Billing accounts are linked to projects, not to other projects. This option conflates project hierarchy with billing account structure.

**Why B is incorrect:**
A single billing account with labels provides a consolidated view, but labels provide cost attribution for reporting only — they do not create separate billing accounts for departmental ownership, invoicing, or budget autonomy. Finance cannot produce separate invoices per department from a single billing account with labels.

**Why D is incorrect:**
A single billing account with budget alerts per project provides cost awareness but does not create separate departmental billing accounts. All charges still appear on one consolidated invoice, not separate departmental ones. This does not meet the "billed separately" requirement.

---

### Question 2
**Correct Answer: B**

**Why B is correct:**
By default, when a new Google Cloud project is created, no APIs are enabled. All APIs — including Compute Engine, Cloud Storage, and BigQuery — must be explicitly enabled before they can be used. This is a security-by-default principle that prevents unintended API usage and ensures teams consciously choose which services to enable. The exam guide Section 1.1 lists "Enabling APIs within projects" as a key consideration.

**Why A is incorrect:**
Not all APIs are enabled by default. Enabling all APIs by default would expose a project to unintended usage, potential cost, and security risks. Each API must be deliberately enabled.

**Why C is incorrect:**
Neither Compute Engine nor Cloud Storage APIs are enabled by default in new projects. All APIs start disabled, including these two, and must be explicitly enabled via the Console, `gcloud services enable`, or the Service Usage API.

**Why D is incorrect:**
APIs are not automatically enabled on first use. Attempting to create a resource (e.g., a VM) when the Compute Engine API is disabled will result in an error, not automatic enablement. APIs must be enabled proactively before resource creation.

---

### Question 3
**Correct Answer: B**

**Why B is correct:**
Organization Policy constraints provide mandatory governance guardrails that cannot be overridden by IAM roles or individual project settings. The `constraints/gcp.resourceLocations` constraint restricts the geographic locations where specific resources can be created (including Compute Engine instances). Applying this constraint with `us-east1` in the denied values to a specific folder means all projects under that folder will be blocked from creating resources in `us-east1`, while projects in other folders are unaffected. This is described in Section 1.1 of the exam guide.

**Why A is incorrect:**
VPC firewall rules control network traffic (ingress and egress) to and from VM instances. They do not prevent the creation of VM instances in a specific region. A developer with sufficient IAM permissions could still create a VM in `us-east1` and the firewall rule would have no effect on that.

**Why C is incorrect:**
IAM permissions for `compute.instances.create` do not have regional granularity in predefined roles. Custom IAM roles also cannot restrict the `compute.instances.create` permission to specific regions — IAM is not designed for regional resource creation restrictions. Additionally, if a user has another role that includes this permission, they could bypass the custom role restriction.

**Why D is incorrect:**
The `constraints/compute.disableInternetGroupAddresses` constraint (if it existed in this form) is unrelated to region restrictions — it would relate to internet-routable address assignments. The correct constraint for location restriction is `constraints/gcp.resourceLocations`.

---

### Question 4
**Correct Answer: B**

**Why B is correct:**
Workforce Identity Federation allows external identities managed by a corporate IdP (supporting SAML 2.0, OIDC, or other protocols) to access Google Cloud resources without requiring individual Google accounts or Cloud Identity accounts. Users authenticate with their existing corporate credentials to the external IdP, and Google Cloud trusts the IdP's assertions. This enables console and CLI access for corporate identities. The exam guide Section 1.1 explicitly lists "Configuring Workforce Identity Federation" as a key consideration.

**Why A is incorrect:**
Cloud Identity with GCDS synchronizes accounts from an external directory and creates actual Google-managed accounts. This means each employee still gets a Google account, which the question explicitly wants to avoid ("without having individual Google accounts"). GCDS also doesn't natively federate SAML 2.0 authentication — it synchronizes user data, not authentication.

**Why C is incorrect:**
Workload Identity Federation is designed for non-human workloads (applications, CI/CD systems, etc.) running outside of Google Cloud to authenticate using their platform's native credentials (e.g., AWS IAM, GitHub Actions tokens). It is not designed for human user access to the Google Cloud console and CLI.

**Why D is incorrect:**
OAuth 2.0 client credentials flow is a machine-to-machine authentication flow used by applications, not by human users authenticating to the Google Cloud console. It does not address the requirement for corporate employee console/CLI access via a SAML 2.0 IdP.

---

### Question 5
**Correct Answer: C**

**Why C is correct:**
Vertex AI Training (custom training jobs) is designed exactly for this use case: on-demand provisioning of compute resources (including GPUs) for ML training jobs, with automatic deprovisioning when the job completes. You pay only for the time the job runs, there is no idle infrastructure cost between weekly runs, and no infrastructure management is required. The exam guide Section 2.1 mentions "Agent Runtime on Gemini Enterprise Agent Platform" and Vertex AI as compute choices, and managing notebooks and environments under Section 3.1.

**Why A is incorrect:**
Keeping a GPU VM running 24/7 means paying for 168 hours per week of GPU time when the job only uses 2–4 hours. This is highly cost-inefficient. GPU VMs are among the most expensive VM types, making 24/7 availability especially wasteful for weekly jobs.

**Why B is incorrect:**
A Managed Instance Group (MIG) with a minimum size of 1 keeps at least one GPU VM running at all times between jobs, incurring continuous cost. Even with autoscaling, the minimum of 1 prevents scale-to-zero. MIGs are designed for long-running services, not periodic batch jobs.

**Why D is incorrect:**
GKE with GPU node pools and scale-to-zero is technically possible using cluster autoscaler, but it requires significant cluster management (node pool configuration, autoscaler settings, workload setup, CUDA driver management). Vertex AI Training provides a fully managed, zero-setup alternative specifically designed for this use case.

---

### Question 6
**Correct Answer: C**

**Why C is correct:**
Filestore is Google Cloud's managed NFS file storage service. It provides a standard NFS interface (NFSv3 and NFSv4.1), allowing multiple Compute Engine VMs to simultaneously mount and access the same file system — exactly matching the legacy NFS use case. It is a fully managed service, eliminating the need to maintain NFS server VMs. The exam guide Section 2.2 lists Filestore among storage products to choose and deploy.

**Why A is incorrect:**
Cloud Storage with gcsfuse (FUSE mount) can expose a Cloud Storage bucket as a POSIX-like file system, but gcsfuse does not provide POSIX semantics (no file locking, eventual consistency for list operations), has significant performance limitations compared to NFS, and is not suitable for applications that depend on true shared file system semantics.

**Why B is incorrect:**
Zonal Persistent Disks (standard block storage) can be attached to only one VM in read-write mode at a time. While multiple VMs can attach a PD in read-only mode, this does not support the shared read-write access pattern required by a shared NFS file system.

**Why D is incorrect:**
Parallel composite uploads is a `gsutil` transfer optimization technique for uploading large files to Cloud Storage more quickly. It is a data transfer method, not a storage product or shared file system solution.

---

### Question 7
**Correct Answer: B**

**Why B is correct:**
Pub/Sub supports message ordering when an ordering key is specified by publishers and a subscription with ordering enabled is created. Using the sensor device ID as the ordering key ensures all messages from the same device are delivered to subscribers in the exact order they were published. Cloud Pub/Sub guarantees ordered delivery within an ordering key. This is the purpose-built native Pub/Sub feature for ordered message processing.

**Why A is incorrect:**
A standard Pub/Sub subscription without ordering enabled does not guarantee message order. With multiple subscribers processing in parallel, messages from the same sensor can arrive out of order, violating the per-device ordering requirement.

**Why C is incorrect:**
Pub/Sub Lite is a lower-cost, zonal alternative to Pub/Sub with partition-based architecture. While it can be configured with partitions, it has more limited features and regional availability compared to standard Pub/Sub. Standard Pub/Sub with ordering keys is the recommended approach for ordered message processing at scale, as described in the exam guide.

**Why D is incorrect:**
Setting Cloud Run concurrency to 1 would process only one message at a time across the entire service (across all instances), which would be a severe throughput bottleneck for millions of messages per second. Concurrency per instance controls how many requests one instance handles simultaneously; it does not enforce per-device ordering across the subscription.

---

### Question 8
**Correct Answer: A**

**Why A is correct:**
This architecture correctly implements tiered access control: (1) A global external Application Load Balancer (ALB) terminates internet traffic and forwards to the frontend, providing global reach and low latency via Google's edge network. (2) An internal Application Load Balancer for the backend tier makes it accessible only from within the VPC (not from the internet), enforcing that only the frontend can reach the backend. (3) Cloud SQL with a private IP ensures the database is only reachable from within the VPC, and firewall rules further restrict access to only the backend tier. The exam guide Section 2.3 covers choosing and deploying load balancers.

**Why B is incorrect:**
Using a Network Load Balancer for the frontend provides TCP/UDP load balancing without HTTP-level routing, which is suboptimal for a web application. More critically, using a global external ALB for the backend exposes it to the internet, violating the requirement that the backend must not be reachable from the internet.

**Why C is incorrect:**
Exposing the backend with public IPs and using firewall rules based on source IP ranges is insecure and operationally complex. The source IPs of the frontend tier are dynamic (load balancer IPs, not a fixed range), and firewall rules based on IP ranges are fragile. An internal load balancer is the correct mechanism for private backend exposure.

**Why D is incorrect:**
Using a global external ALB for both the frontend and backend would expose both tiers to the internet, violating the requirement. Additionally, load balancer IPs cannot be used as reliable firewall rule sources for restricting database access, as health check IP ranges and load balancer IPs are not a fixed set per service.

---

### Question 9
**Correct Answer: B**

**Why B is correct:**
Storing a `cloudbuild.yaml` file in the Git repository alongside application code is the recommended Infrastructure as Code approach for Cloud Run deployments. The `gcloud run deploy` command with all parameters (service name, region, image, memory, CPU, environment variables, etc.) specified in the build config ensures consistent, version-controlled, repeatable deployments across environments (by using different substitution variables per environment). This aligns with Section 2.4 of the exam guide, which covers infrastructure as code tooling and AI-assisted planning.

**Why A is incorrect:**
Using the Cloud Console UI for manual configuration per environment is error-prone, not version-controlled, and produces no audit trail of what configuration was applied. Changes cannot be reviewed, rolled back, or replicated consistently.

**Why C is incorrect:**
Exporting YAML from the Cloud Run UI and copying it manually to each environment is not true Infrastructure as Code — there is no version control, no automated deployment pipeline, and no consistent process. Manual copying introduces human error and drift between environments.

**Why D is incorrect:**
Maintaining separate Cloud Run services per developer and deploying from local machines creates configuration drift (different developer machines may have different CLI versions or configurations), no centralized audit trail, and no standardized deployment process. This is the opposite of consistent, team-wide Infrastructure as Code.

---

### Question 10
**Correct Answer: C**

**Why C is correct:**
200 TB over a 1 Gbps connection shared with business traffic would take approximately 19+ days at full speed (200 TB ÷ 1 Gbps = ~1,800,000 seconds ÷ 86,400 = ~20.8 days) — and this assumes full bandwidth dedication, which is not possible since the connection is shared. Google's Transfer Appliance is physical hardware shipped to your premises where you copy data locally (at full disk write speed, not network-limited), then ship the appliance back to Google for direct ingestion into Cloud Storage. For hundreds of TBs with limited internet bandwidth, this is the standard recommendation and the only option that can meet the 2-week timeline.

**Why A is incorrect:**
`gsutil -m cp` with parallel threading maximizes the use of the internet connection but is still limited to the 1 Gbps shared link. At best, this would take 20+ days at full bandwidth — exceeding the 2-week window and disrupting business operations by consuming all available bandwidth.

**Why B is incorrect:**
Storage Transfer Service can orchestrate transfers over the internet, but it is also constrained by the 1 Gbps shared connection bandwidth. It would not complete within 2 weeks for 200 TB on a shared 1 Gbps link.

**Why D is incorrect:**
Setting up a Dedicated Interconnect (10 Gbps or 100 Gbps) would provide sufficient bandwidth (200 TB in ~2 days at 10 Gbps), but provisioning a Dedicated Interconnect requires a colocation facility, weeks of physical circuit provisioning time, and significant cost. It cannot be set up within the 2-week migration window.

---

### Question 11
**Correct Answer: C**

**Why C is correct:**
Google Cloud Persistent Disks support online resizing — you can resize a disk while it is attached to a running VM without taking it offline. The `gcloud compute disks resize` command increases the disk size. However, resizing the disk only changes the block device size; the filesystem must also be extended. For Linux ext4 filesystems, `resize2fs` extends the filesystem to use the new space (after using `growpart` if needed for the partition). This process requires no VM downtime. The exam guide Section 3.1 covers working with snapshots and images, and disk management is a core compute operation skill.

**Why A is incorrect:**
Detaching a disk to copy data with `dd` is a destructive, time-consuming process that requires VM downtime (the disk must be detached), and `dd` performs a raw block copy that would still be limited to the original disk size unless handled carefully. This introduces significant risk and unnecessary complexity when online resize is available.

**Why B is incorrect:**
Creating a snapshot and a new disk from it is a valid approach but requires additional steps: detaching the old disk, attaching the new disk, and updating the VM's boot disk configuration. This introduces VM downtime for a disk swap. The online resize approach in option C is simpler and requires no downtime.

**Why D is incorrect:**
Stopping the VM, deleting the disk, creating a new disk, and restoring from backup is the most disruptive and risky option. Deletion is irreversible, and restore from backup may be incomplete or time-consuming. This approach has the maximum downtime and the highest risk of data loss.

---

### Question 12
**Correct Answer: B**

**Why B is correct:**
Cloud Run natively supports traffic splitting between multiple revisions of a service. After deploying a new revision, you can configure the service to send a specified percentage of traffic (e.g., 10%) to the new revision and the remaining 90% to the current stable revision. This allows gradual canary-style rollouts where you can monitor the new revision's behavior before shifting full traffic. The exam guide Section 3.1 lists "Adjusting application traffic splitting parameters (e.g., Cloud Run, Cloud Run functions, GKE)" as a key operational skill.

**Why A is incorrect:**
Cloud Run revision tags assign a unique URL to a specific revision (e.g., `https://new-revision---service-abcdefg-uc.a.run.app`), allowing direct access to a specific revision for testing. However, tags alone do not affect the percentage of production traffic routed to that revision — they are for direct URL access, not traffic splitting.

**Why C is incorrect:**
Cloud Load Balancing weighted backend services control traffic distribution between different backend services (e.g., different serverless NEGs or instance groups). While this is used for A/B testing or canary deployments at the load balancer level, Cloud Run's native traffic splitting feature is the simpler and more appropriate mechanism for splitting traffic between Cloud Run revisions.

**Why D is incorrect:**
Minimum instances configuration controls how many Cloud Run instances are kept warm (pre-started) to avoid cold starts. It does not affect traffic routing or splitting between revisions.

---

### Question 13
**Correct Answer: B**

**Why B is correct:**
When a pod's memory request is set much lower than its actual usage, the Kubernetes scheduler sees available memory on the node based on the sum of requests (not actual usage). It schedules more pods onto the node than it can actually support at full memory usage. When actual memory consumption exceeds the node's available memory, the node enters memory pressure and kubelet evicts pods (starting with those that exceed their requests). Increasing the memory request to match actual usage ensures the scheduler correctly accounts for the pod's real memory needs, preventing over-scheduling and eviction.

**Why A is incorrect:**
The pod's limit (4Gi) is the maximum memory the pod can use before being OOM-killed — it is not the cause of node-level memory pressure leading to eviction. The limit is not related to scheduling decisions; the request is. Increasing the limit would allow the pod to use even more memory, potentially worsening node pressure.

**Why C is incorrect:**
The eviction message explicitly states the node was low on `memory`, not CPU. Adding vCPUs would not address a memory pressure issue.

**Why D is incorrect:**
A liveness probe failure causes the kubelet to restart the container within the pod (not evict the pod). The status would show `CrashLoopBackOff` or restart count increments, not `Evicted`. The `Evicted` status is specifically caused by node-level resource pressure.

---

### Question 14
**Correct Answer: B**

**Why B is correct:**
Creating a log sink (log router) that exports all logs to a Cloud Storage bucket is the most cost-effective long-term log retention solution. Cloud Storage is significantly cheaper per GB than Cloud Logging's extended retention for long periods. Object Lifecycle Management on the bucket can automatically transition logs through storage classes (e.g., Standard → Nearline → Coldline → Archive) over time, further reducing cost. A retention lock (bucket lock) prevents deletion of logs before the 7-year policy expires, meeting compliance requirements. The exam guide Section 3.4 covers configuring log buckets, log routers, and exporting logs.

**Why A is incorrect:**
Increasing the Cloud Logging `_Default` bucket retention to 7 years is technically possible, but Cloud Logging charges for log storage at a higher rate than Cloud Storage, making this significantly more expensive for 7-year retention of all logs at scale. Cloud Storage is the cost-effective option for long-term archival.

**Why C is incorrect:**
BigQuery is an excellent platform for log analytics and can retain data long-term, but BigQuery storage costs are higher than Cloud Storage archival costs for data that is primarily retained for compliance (read rarely). BigQuery is better suited for frequent log analysis, not primarily for compliance archival.

**Why D is incorrect:**
Pub/Sub subscriptions are designed for real-time message streaming, not archival. Messages in a Pub/Sub subscription are retained only for 7 days maximum. Archiving to a VM's local disk is not durable (disk failure = data loss), not scalable, requires VM management, and is not a compliance-grade retention solution.

---

### Question 15
**Correct Answer: B**

**Why B is correct:**
Cloud SQL for MySQL generates slow query logs for queries that exceed a configurable threshold. These are exported to Cloud Logging as `cloudsql.googleapis.com/mysql-slow-query` log entries, where you can filter and inspect them without accessing the application. Cloud SQL's Query Insights feature provides a dedicated dashboard showing query execution statistics, latency, query plans, and recommendations for optimization — specifically designed for identifying problematic queries without requiring SSH access or code changes. The exam guide Section 3.4 lists Query Insights as a cloud diagnostic tool.

**Why A is incorrect:**
"SQL Server Insights → Query Performance Insight" refers to the Azure SQL equivalent tools, not Google Cloud. Cloud SQL uses Query Insights (not "SQL Server Insights"), and the phrasing suggests a confusion with Microsoft Azure services.

**Why C is incorrect:**
Cloud Trace captures distributed application traces (HTTP request timings across services) but does not have direct integration with Cloud SQL query execution plans or slow query analysis. Cloud SQL does not expose Trace spans for individual SQL query execution.

**Why D is incorrect:**
Cloud SQL is a fully managed service — you cannot SSH into the underlying VM or database server. Google manages the infrastructure, and direct OS-level or database server access is intentionally restricted. `SHOW PROCESSLIST` shows currently executing queries but not historical slow query analysis.

---

### Question 16
**Correct Answer: B**

**Why B is correct:**
With `strategy.type: RollingUpdate`, Kubernetes gradually replaces pods. `maxUnavailable: 2` means at most 2 pods can be unavailable during the update, ensuring at least 8 of 10 pods are always running (meeting the "at least 8 running" requirement). `maxSurge: 0` means no extra pods are created above the desired count of 10, keeping resource usage predictable. This correctly implements rolling update with zero downtime while staying within the constraints. The sequence: bring down 2 old pods, bring up 2 new pods, repeat — always maintaining 8+ running pods.

**Why A is incorrect:**
`strategy.type: Recreate` terminates ALL existing pods before creating new ones. This causes complete downtime (all 10 pods go down simultaneously), directly violating the "zero downtime" requirement. It is useful for services that cannot run multiple versions simultaneously but not for zero-downtime deployments.

**Why C is incorrect:**
`maxUnavailable: 2` with `maxSurge: 2` is valid for a rolling update (and slightly faster, as 2 new pods can start while 2 old ones are terminating), but with `maxSurge: 2` there can be up to 12 pods running (10 + 2 surge) at once. This uses more resources than necessary. However, option B (maxSurge: 0) more precisely matches the requirement of "at most 2 unavailable and at least 8 running" without over-provisioning.

**Why D is incorrect:**
`maxUnavailable: 0` with `maxSurge: 2` means no pods can be taken down until replacement pods are running. This ensures 10 pods are always available (plus up to 2 surge = 12 total at peak). While this also achieves zero downtime and keeps 10 pods running, it does NOT meet the stated constraint of "at most 2 unavailable at any time" — it actually allows 0 unavailable but requires 2 extra pods. More importantly, the question specifies "at most 2 unavailable," implying accepting up to 2 down, and "at least 8 running," which option B satisfies exactly.

---

### Question 17
**Correct Answer: B**

**Why B is correct:**
`roles/appengine.deployer` grants the ability to deploy new versions of App Engine applications but does not grant permissions to modify IAM policies, manage billing, view or modify data in other services like Cloud Storage or BigQuery, or perform administrative actions beyond deployment. This is the minimum role that satisfies the stated requirement of deploying to App Engine without broader permissions. The exam guide Section 4.1 covers managing the various role types.

**Why A is incorrect:**
`roles/editor` is a very broad primitive role that grants write access to almost all Google Cloud services in the project, including Cloud Storage, BigQuery, and many others. It far exceeds the required permissions and violates the principle of least privilege.

**Why C is incorrect:**
`roles/appengine.appAdmin` grants full administrative control over App Engine, including the ability to manage all configurations, services, and versions. It also includes broader permissions than `roles/appengine.deployer`. The requirement is specifically for deployment only, which `deployer` covers.

**Why D is incorrect:**
`roles/viewer` grants read-only access to view (but not modify) most resources in the project. It does not include the ability to deploy applications to App Engine, making it insufficient for the stated requirement.

---

### Question 18
**Correct Answer: B**

**Why B is correct:**
Admin Activity audit logs record all administrative write operations — actions that create, modify, or delete resources (e.g., creating a VM, modifying an IAM policy, deleting a storage bucket). These logs are enabled by default for all Google Cloud services that generate them, and they cannot be disabled — not by project administrators, folder administrators, or even Organization Administrators. They are always on. This is a fundamental property of Admin Activity logs, making them the foundation of audit trails for administrative actions.

**Why A is incorrect:**
Data Access audit logs record API calls that read resource configurations or user-provided data. They are NOT enabled by default (except for BigQuery) because they can generate very high volumes and costs. Project administrators or Organization Administrators must explicitly enable them per service and per log type (DATA_READ, DATA_WRITE, ADMIN_READ).

**Why C is incorrect:**
System Event audit logs record Google system actions that modify cloud resources (e.g., a live migration of a VM). They are enabled by default and cannot be disabled, similar to Admin Activity logs. However, they record system-initiated events, not administrative actions performed by users — so they do not capture the administrative actions described in the question.

**Why D is incorrect:**
Policy Denied audit logs record when a principal is denied access to a resource due to a security policy. They are generated when access is denied (not on all administrative actions) and can be enabled or disabled. They capture access denials, not the administrative actions that the security team wants to audit.

---

### Question 19
**Correct Answer: A**

**Why A is correct:**
IAM bindings in Google Cloud can span projects. You can grant a service account from Project A (`vm-sa@project-a.iam.gserviceaccount.com`) a role on a specific resource in Project B (the Cloud Storage bucket). Granting `roles/storage.objectViewer` on the specific bucket in Project B gives the service account read access to objects in that bucket and nothing else — adhering to the principle of least privilege. Cross-project IAM grants on specific resources are a standard Google Cloud pattern. The exam guide Section 4.1 covers attaching roles and policy inheritance.

**Why B is incorrect:**
Granting `roles/storage.admin` at the Project B level is massively over-privileged. `roles/storage.admin` grants full control over all Cloud Storage resources in Project B (all buckets, all objects, bucket policy management, etc.). The requirement is read access to a single bucket.

**Why C is incorrect:**
Creating a new service account in Project B and exporting its key introduces an unnecessary service account, a long-lived key file that must be managed and rotated, and operational complexity. The correct approach is to grant the existing VM service account access directly to the bucket — no key files needed when using attached service accounts on Compute Engine.

**Why D is incorrect:**
VPC Service Controls create a security perimeter that restricts API access based on network and identity context, used to prevent data exfiltration. Enabling a VPC perimeter across both projects would add access control complexity, and signed URLs are temporary, time-limited access mechanisms for anonymous or limited sharing — neither of these addresses the core requirement of granting a service account persistent read access to a bucket.

---

### Question 20
**Correct Answer: B**

**Why B is correct:**
Anthos Service Mesh (ASM), based on Istio, provides a service mesh that enables mutual TLS (mTLS) between all services in the mesh — each service authenticates the other's identity using certificates, providing mutual authentication without application code changes. `AuthorizationPolicy` resources in Istio/ASM define fine-grained, service-level access control rules (e.g., allow `orders` to call `inventory` but deny `payments` from calling `inventory`) based on service identity (SPIFFE/X.509 certificates). This implements zero-trust networking at the service level within GKE. The exam guide mentions GKE configurations and security in Sections 2.1 and 4.x.

**Why A is incorrect:**
Kubernetes NetworkPolicies control pod-to-pod network traffic at the IP/port level based on label selectors. They can restrict which pods can communicate, but they do NOT provide mutual authentication (they are not cryptographic — a pod can spoof labels or IP addresses). They also do not provide the auditability and fine-grained identity-based authorization of a service mesh. For a zero-trust model requiring mutual authentication, NetworkPolicies alone are insufficient.

**Why C is incorrect:**
GKE Workload Identity and Cloud IAM control access to Google Cloud APIs (Cloud Storage, Pub/Sub, BigQuery, etc.) from pods, not pod-to-pod communication within the cluster. IAM is not involved in HTTP/gRPC calls between microservices within the Kubernetes cluster.

**Why D is incorrect:**
Separate node pools with VPC firewall rules can restrict which node pool IP ranges can communicate, but node pool IPs are not stable identifiers for specific microservices (a node pool can run pods from multiple services). Firewall rules at the node pool level are too coarse-grained for microservice-level access control and do not provide mutual authentication.

---

*End of Practice Exam 02*
