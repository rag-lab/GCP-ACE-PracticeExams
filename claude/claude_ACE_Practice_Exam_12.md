# Google Cloud Associate Cloud Engineer
# Practice Exam 02 — ACE_Practice_Exam_02.md

---

> **Exam Instructions**
> - This practice exam contains **20 multiple-choice questions**.
> - Each question has exactly **4 answer choices (A, B, C, D)**.
> - Select the **single best answer** for each question.
> - Recommended time: **40 minutes**.
> - Answer Key with full explanations is provided at the end.
> - No questions in this exam duplicate any question from ACE_Practice_Exam_01.md.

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

Your team is starting a new Google Cloud project and needs to install and configure the Google Cloud CLI (`gcloud`) on a developer's local Linux workstation. After installation, which command initializes the CLI, authenticates the user, and sets a default project and compute region?

A. `gcloud auth login` followed by `gcloud config set project PROJECT_ID`

B. `gcloud init`

C. `gcloud setup --interactive`

D. `gcloud components install core && gcloud configure`

---

### Question 2
*(Domain 1 — Medium)*

Your organization has multiple Google Cloud projects across several teams. The finance team needs to view a consolidated breakdown of cloud costs by project, with the ability to filter by custom labels applied to resources. Which Google Cloud billing tool provides this capability?

A. Cloud Monitoring dashboards with billing metrics.

B. BigQuery export of Cloud Billing data, queried with SQL and visualized in Looker Studio.

C. The Cloud Console billing overview page, which shows all-time spend by project.

D. Cloud Asset Inventory with a billing filter applied to the asset search query.

---

### Question 3
*(Domain 1 — Medium)*

A junior engineer accidentally deleted a critical firewall rule that was blocking SSH access from the public internet to production VMs. You need to determine exactly who deleted the rule, when it was deleted, and what the rule's configuration was before deletion. Which Google Cloud service provides this information?

A. VPC Flow Logs — query for rejected SSH connection attempts before and after the deletion.

B. Cloud Audit Logs (Admin Activity) — search for the `compute.firewalls.delete` method to find the caller identity, timestamp, and request payload.

C. Cloud Monitoring — create a firewall rule change alert and review historical alert events.

D. Network Intelligence Center — use the firewall insight reports to see deleted rules.

---

### Question 4
*(Domain 1 — Hard)*

Your organization wants to enforce a policy that prevents any team from creating Cloud Storage buckets with uniform bucket-level access disabled (i.e., all buckets must have uniform bucket-level access enabled). They also want to ensure no bucket can ever be made publicly readable. Which combination of Organization Policy constraints achieves this?

A. Apply `constraints/storage.uniformBucketLevelAccess` (enforced: true) and `constraints/iam.allowedPolicyMemberDomains` at the Organization level.

B. Apply `constraints/storage.uniformBucketLevelAccess` (enforced: true) and `constraints/storage.publicAccessPrevention` (enforced: true) at the Organization level.

C. Apply `constraints/storage.publicAccessPrevention` (enforced: true) and configure a Cloud Storage lifecycle rule to remove public ACLs on all buckets.

D. Use a Cloud Function triggered on bucket creation to set uniform bucket-level access and remove public ACL entries automatically.

---

### Question 5
*(Domain 2 — Easy)*

A team wants to run a batch machine learning training job that requires 96 vCPUs and 624 GB of memory. The job runs for approximately 3 hours and does not need to be highly available during execution. Which Compute Engine configuration minimizes cost for this workload?

A. A standard `n2-standard-96` VM with on-demand pricing, stopped after the job completes.

B. A `c3-highmem-88` VM with committed use discounts (1-year CUD).

C. A custom machine type with 96 vCPUs and 624 GB RAM using a Spot VM, with the job designed to handle preemption and restart.

D. Four `n2-standard-32` VMs running in parallel, split the workload manually.

---

### Question 6
*(Domain 2 — Medium)*

Your application writes millions of small time-series sensor readings per day. Each reading consists of a device ID, timestamp, temperature, humidity, and pressure. Queries always filter by device ID and a time range, and must return results in under 100 milliseconds for the last 30 days of data. Historical data older than 90 days is rarely queried. Which database service is best suited for this workload?

A. Cloud SQL for PostgreSQL with a composite index on `(device_id, timestamp)`.

B. Bigtable with a row key designed as `device_id#reverse_timestamp`, storing sensor readings as column values.

C. Firestore in Datastore mode with a composite index on `device_id` and `timestamp`.

D. BigQuery with a partitioned and clustered table on `timestamp` and `device_id`.

---

### Question 7
*(Domain 2 — Medium)*

Your company runs a customer-facing e-commerce website hosted on Compute Engine VMs in `us-central1`. To improve performance for customers in Europe and Asia, you want to cache static assets (images, CSS, JS) at edge locations globally and route dynamic requests to the origin. Which Google Cloud service provides this capability?

A. Cloud DNS with geolocation routing policies.

B. Cloud CDN, enabled on an external HTTP(S) Load Balancer backend bucket or backend service.

C. Traffic Director with a global forwarding rule.

D. Cloud Interconnect with a Partner Interconnect attachment in each target region.

---

### Question 8
*(Domain 2 — Hard)*

You are designing a microservices architecture where Service A needs to send messages to Service B asynchronously. Service B is sometimes unavailable for maintenance windows of up to 20 minutes. During these windows, messages must not be lost, and Service A must not be blocked waiting for Service B to recover. Service B processes messages in order and must not process any message more than once. Which messaging pattern and configuration achieves this?

A. Use Cloud Tasks with HTTPS push targets; set the maximum retry attempts to 0 and use a 20-minute task TTL.

B. Use Pub/Sub with a subscription for Service B; configure the subscription's acknowledgement deadline to 30 minutes and enable exactly-once delivery on the subscription.

C. Use Memorystore (Redis) as a queue; Service A writes to a Redis list, Service B pops from the list. Configure Redis persistence to prevent data loss.

D. Use direct HTTP calls from Service A to Service B with an exponential backoff retry library; set max retries to 100.

---

### Question 9
*(Domain 2 — Medium)*

Your team needs to deploy a containerized application to Google Kubernetes Engine. The application requires GPUs for inference workloads and must schedule GPU pods only on nodes with attached GPUs, while CPU-only pods should run on standard nodes. Which GKE configuration supports this?

A. Create a single node pool with GPU-enabled machines; use resource requests of `nvidia.com/gpu: 1` on GPU pods only—GKE will place them on GPU nodes automatically.

B. Create two node pools: one with GPU machine types (e.g., `n1-standard-8` with `nvidia-tesla-t4`) and one with standard CPU machine types; use `nodeSelector` or node affinity on GPU pods targeting the GPU node pool's labels, and add a taint/toleration to prevent CPU pods from scheduling on GPU nodes.

C. Create a single node pool with GPU machines and use PodDisruptionBudgets to prevent CPU pods from being scheduled alongside GPU pods.

D. Use GKE Autopilot, which automatically selects GPU node types when `nvidia.com/gpu` resource requests are present, with no additional configuration needed.

---

### Question 10
*(Domain 2 — Hard)*

Your organization is running a production workload in `us-east1` and needs a disaster recovery (DR) environment in `us-west2` with an RTO of under 15 minutes and an RPO of under 5 minutes. The application uses Compute Engine VMs, Cloud SQL for MySQL, and Cloud Storage. Which DR strategy meets these targets with the lowest ongoing cost?

A. **Active-Active**: Run full production capacity in both regions simultaneously with global load balancing; synchronize Cloud SQL using bidirectional replication.

B. **Warm Standby**: Run scaled-down Compute Engine VMs in `us-west2`, configure a Cloud SQL cross-region read replica in `us-west2`, replicate Cloud Storage using multi-region buckets; use Cloud DNS failover health checks to redirect traffic upon failure; automate replica promotion with Cloud Monitoring alerting and a Cloud Run function.

C. **Cold Standby**: Take daily snapshots of Compute Engine disks, daily Cloud SQL exports to Cloud Storage, use a multi-region Cloud Storage bucket; restore everything from scratch in `us-west2` upon a disaster.

D. **Pilot Light**: Store only Compute Engine disk snapshots and Cloud SQL backups in `us-west2`; no running VMs or database in DR region; restore within 2 hours of declared disaster.

---

### Question 11
*(Domain 3 — Easy)*

You need to deploy a new version of an application to a Compute Engine Managed Instance Group (MIG) with zero downtime. The new version should be rolled out gradually—10% of traffic at a time—so that you can monitor for errors before fully rolling out. Which MIG update strategy supports this?

A. Replace the instance template, then delete all existing VMs and let the MIG recreate them from the new template.

B. Use a rolling update with a `maxSurge` of 1 and `maxUnavailable` of 0, and set `targetSize` to 10% per update cycle using canary deployments in the Cloud Console or `gcloud compute instance-groups managed rolling-action start-update`.

C. Manually SSH into each VM and update the application binary in place.

D. Create a new MIG with the new template and use Traffic Director to split traffic between old and new MIGs.

---

### Question 12
*(Domain 3 — Medium)*

A Cloud Run service is deployed in `us-central1`. After a code push, the new revision is deployed but some users are still hitting the old revision. The team wants 100% of traffic to go to the latest revision immediately after each deployment. Which Cloud Run traffic configuration achieves this?

A. Set the minimum instances to 1 so the latest revision is always warm and receives traffic first.

B. In the Cloud Run service traffic configuration, set the latest revision to receive 100% of traffic (either via `--traffic LATEST=100` in gcloud or the traffic split UI), so that promoting to 100% happens automatically on each new revision deployment.

C. Delete the previous revision after each deployment so only one revision exists.

D. Deploy each new revision with a unique service name to avoid traffic split issues.

---

### Question 13
*(Domain 3 — Medium)*

Your team manages a GKE cluster with 10 nodes. Node utilization averages 20% CPU and 15% memory. You are spending too much on underutilized nodes. Which GKE feature automatically removes underutilized nodes while ensuring running pods are rescheduled?

A. Horizontal Pod Autoscaler (HPA) — reduces the number of pod replicas, freeing node capacity.

B. Vertical Pod Autoscaler (VPA) — right-sizes pod resource requests, allowing the scheduler to pack more pods per node.

C. Cluster Autoscaler with a minimum node count of 1 — scales down underutilized nodes and reschedules pods onto remaining nodes.

D. Node auto-provisioning — creates optimally sized node pools based on pending pod requests.

---

### Question 14
*(Domain 3 — Hard)*

Your application stores user-uploaded files in a Cloud Storage bucket. Users report that file downloads are failing with `403 Forbidden` errors, but only for files uploaded in the last 24 hours. Files uploaded before that period download successfully. The bucket uses uniform bucket-level access. The application uses a service account to generate signed URLs for downloads. What is the most likely cause?

A. The Cloud Storage API has been temporarily disabled due to a billing issue.

B. The signed URLs are being generated using a service account key that has expired; generate a new key and redeploy.

C. The newly uploaded objects are missing the `roles/storage.objectViewer` IAM binding on the object level because uniform bucket-level access was recently enabled mid-migration.

D. The service account generating the signed URLs does not have the `iam.serviceAccounts.signBlob` permission (or `roles/iam.serviceAccountTokenCreator` on itself), causing the signing operation to fail for new URL generation requests; previously generated signed URLs for older files are still valid because they were signed successfully before the permission was removed.

---

### Question 15
*(Domain 3 — Medium)*

You want to set up an alerting policy in Cloud Monitoring that notifies your on-call team via PagerDuty when the 99th percentile latency of your Cloud Run service exceeds 2 seconds for more than 5 consecutive minutes. Which steps are required?

A. Create a log-based metric that counts log entries with `latency > 2s`; create an alerting policy on that metric with a threshold of 1 and 5-minute duration; add a PagerDuty notification channel.

B. In Cloud Monitoring, create an alerting policy on the `run.googleapis.com/request_latencies` metric using the 99th percentile aligner; set the threshold to 2000ms; set the duration to 5 minutes; add a PagerDuty notification channel (configured via the notification channels UI using a PagerDuty integration key).

C. Use Cloud Trace to set up a trace-based SLO with a latency threshold; configure a burn rate alert linked to PagerDuty.

D. Create a Cloud Scheduler job every minute that queries Cloud Monitoring for p99 latency and sends a PagerDuty alert if the value exceeds 2 seconds.

---

### Question 16
*(Domain 3 — Hard)*

Your Dataflow streaming pipeline reads from Pub/Sub and writes aggregated results to BigQuery. You notice that pipeline throughput has dropped significantly. Cloud Monitoring shows that the `dataflow.googleapis.com/job/system_lag` metric has been increasing for 2 hours and is now at 8 minutes. Worker CPU is at 35%. What is the most likely cause and remediation?

A. The pipeline is CPU-bound; increase the number of Dataflow workers using `--maxNumWorkers`.

B. Pub/Sub is throttling the subscription; increase the Pub/Sub subscription's message retention duration.

C. The pipeline has a data skew issue in the shuffle/grouping step, causing some workers to process disproportionately large key groups while others are idle; remediate by choosing a higher-cardinality key or adding a salt to the grouping key to distribute load more evenly.

D. BigQuery is rejecting writes due to streaming insert quota limits; switch from streaming inserts to Storage Write API.

---

### Question 17
*(Domain 4 — Easy)*

A Cloud Build pipeline needs to push Docker images to Artifact Registry and deploy them to Cloud Run. Following the principle of least privilege, which IAM roles should be granted to the Cloud Build service account?

A. `roles/owner` at the project level, so Cloud Build can perform any operation needed during the pipeline.

B. `roles/artifactregistry.writer` on the Artifact Registry repository and `roles/run.developer` on the Cloud Run service (or at the project level scoped to the target service).

C. `roles/editor` at the project level to ensure Cloud Build can push images and manage deployments without permission errors.

D. `roles/artifactregistry.admin` and `roles/run.admin` to ensure Cloud Build has full control over both services.

---

### Question 18
*(Domain 4 — Medium)*

Your organization stores sensitive customer PII in a BigQuery dataset. You need to ensure that analysts can run aggregate queries (e.g., `COUNT`, `AVG`) on the dataset but cannot see individual row values for columns containing email addresses or phone numbers. Which BigQuery feature enforces this with the least operational overhead?

A. Create a separate BigQuery view that excludes PII columns and grant analysts access only to the view.

B. Use BigQuery column-level security with policy tags: create a taxonomy with a `PII` policy tag, apply it to the email and phone columns, and grant analysts the `roles/bigquery.dataViewer` role on the dataset but **not** the `roles/datacatalog.categoryFineGrainedReader` role on the PII policy tag.

C. Export the dataset to a Cloud Storage bucket with PII columns redacted and grant analysts access to the exported file only.

D. Use BigQuery row-level security to create a row access policy that filters out rows where the email column is not null.

---

### Question 19
*(Domain 4 — Medium)*

A third-party auditing firm needs temporary, time-limited read access to your Cloud Logging logs for a compliance audit. They will use their own Google accounts. The access should automatically expire after 7 days without requiring manual IAM cleanup. Which IAM feature provides this?

A. Create a custom IAM role for the auditors, grant it at the project level, and set a reminder to delete it after 7 days.

B. Use IAM Conditions with a date/time condition expression (e.g., `request.time < timestamp("2026-07-12T00:00:00Z")`) on the IAM binding that grants `roles/logging.viewer` to the auditor accounts.

C. Create a Google Group for the auditors, add their accounts, grant `roles/logging.viewer` to the group, and remove members from the group after 7 days.

D. Use a service account with a 7-day key expiration and share the key with the auditing firm.

---

### Question 20
*(Domain 4 — Hard)*

Your organization uses Shared VPC. A host project contains the shared VPC network. Multiple service projects are attached to it. A Compute Engine VM in Service Project A needs to call a Cloud Storage bucket in Service Project B using Private Google Access, without the traffic leaving Google's network. Service Project A's VM has no external IP. What must be configured to ensure the VM can reach the Cloud Storage API privately?

A. Create a VPC peering connection between Service Project A's VPC and Service Project B's VPC, and enable Private Google Access on the peered subnets.

B. In the Shared VPC host project, enable Private Google Access on the subnet where the VM in Service Project A resides; ensure the subnet has a Cloud Router advertising the default route or the `restricted.googleapis.com` or `private.googleapis.com` IP range; configure DNS to resolve `storage.googleapis.com` to the private IP range (199.36.153.8/30 for restricted or 199.36.153.4/30 for private).

C. Assign an external IP to the VM in Service Project A temporarily to allow it to reach the Cloud Storage API, then remove it after the operation.

D. Create a Cloud NAT gateway in Service Project A to allow VMs without external IPs to reach external Google APIs through NAT.

---

---

# Answer Key and Explanations

---

## Question 1
**Correct Answer: B**

**Why B is correct:**
`gcloud init` is the single interactive command that performs all initialization steps in sequence: it authenticates the user (opening a browser for OAuth), lets the user select or create a Google Cloud project, sets a default compute region/zone, and writes these settings to the active configuration profile. It is the recommended first command after installing the Cloud CLI on a new workstation.

**Why A is incorrect:**
`gcloud auth login` handles authentication only, and `gcloud config set project` sets the project only. Running both achieves part of the initialization, but does not set a default compute region/zone interactively and requires multiple separate commands. `gcloud init` is the comprehensive, single-command solution.

**Why C is incorrect:**
`gcloud setup --interactive` is not a valid `gcloud` command. The correct initialization command is `gcloud init`. Running this command would produce an error.

**Why D is incorrect:**
`gcloud components install core` manages SDK component installation, not initialization. `gcloud configure` is not a valid top-level command in the Cloud CLI. The correct approach is `gcloud init`.

---

## Question 2
**Correct Answer: B**

**Why B is correct:**
Exporting Cloud Billing data to BigQuery is the standard Google-recommended approach for detailed cost analysis. Once exported, the billing data includes resource labels, project IDs, SKUs, and cost breakdown at the resource level. Analysts can query this data with SQL to filter, group, and aggregate by project, label, service, or any other dimension. Looker Studio (formerly Data Studio) can connect directly to BigQuery to build interactive dashboards and reports. This provides the most flexible and powerful cost analysis capability.

**Why A is incorrect:**
Cloud Monitoring provides some billing-related metrics (e.g., current charges), but it is not designed for detailed historical cost analysis with label-based filtering. Its primary purpose is infrastructure and application monitoring, not billing analytics.

**Why C is incorrect:**
The Cloud Console billing overview page shows high-level summaries and trends but lacks the ability to run custom queries, filter by arbitrary resource labels, or export data for further analysis. It is useful for a quick overview but insufficient for the finance team's detailed analytical requirements.

**Why D is incorrect:**
Cloud Asset Inventory is used to inventory and query Google Cloud resources (their existence, configuration, and IAM policies)—not billing cost data. It does not contain cost or spend information and cannot be used for billing analysis.

---

## Question 3
**Correct Answer: B**

**Why B is correct:**
Cloud Audit Logs automatically record administrative actions on Google Cloud resources. The **Admin Activity** audit log captures all operations that modify the configuration or metadata of resources, including firewall rule deletions. The log entry for a `compute.firewalls.delete` operation contains: the caller's identity (email/service account), the timestamp, the request parameters (which may include the prior rule configuration if it was a replace/update), the resource name, and the source IP. This is the authoritative, tamper-resistant record of who did what and when.

**Why A is incorrect:**
VPC Flow Logs capture network flow metadata (source/destination IPs, ports, bytes) for traffic flowing through the VPC. They record network connections, not API-level administrative actions. They would show changed traffic patterns after the deletion but cannot identify who deleted the firewall rule or its prior configuration.

**Why C is incorrect:**
Cloud Monitoring can be configured to alert on firewall rule changes by monitoring audit log metrics, but it does not store historical alert event details with the caller identity and request payload by default. The source of truth for who made the change is Cloud Audit Logs, not Monitoring alerts.

**Why D is incorrect:**
Network Intelligence Center provides network topology analysis, firewall insights (e.g., shadowed rules, overly permissive rules), and connectivity testing. It does not maintain a history of deleted firewall rules or record who performed administrative operations. It analyzes current configurations, not historical change events.

---

## Question 4
**Correct Answer: B**

**Why B is correct:**
Google Cloud provides two dedicated Organization Policy constraints for Cloud Storage security. `constraints/storage.uniformBucketLevelAccess` (when enforced) prevents creation of buckets with object-level ACLs enabled—all new buckets must use uniform (bucket-level) IAM only. `constraints/storage.publicAccessPrevention` (when enforced) prevents any bucket in scope from being made publicly readable by blocking ACL entries or IAM bindings that grant access to `allUsers` or `allAuthenticatedUsers`. Together, these two constraints satisfy both requirements through the Organization Policy Service, which enforces at the API level.

**Why A is incorrect:**
`constraints/iam.allowedPolicyMemberDomains` restricts which identity domains can be granted IAM roles on resources in the organization—it prevents adding users from outside specified domains as IAM members. While this reduces the risk of granting public access via IAM, it does not directly prevent bucket-level ACLs that grant `allUsers` access, and it does not enforce uniform bucket-level access. The correct companion constraint is `constraints/storage.publicAccessPrevention`.

**Why C is incorrect:**
`constraints/storage.publicAccessPrevention` alone addresses the public access requirement, but does not enforce uniform bucket-level access. Using a Cloud Storage lifecycle rule cannot enforce uniform bucket-level access—lifecycle rules manage object transitions and deletions (e.g., moving to Nearline after 30 days), not bucket IAM configuration.

**Why D is incorrect:**
A reactive Cloud Function approach has the same fundamental problem as all reactive detective controls: there is a time window between bucket creation and function execution during which a bucket may exist with ACLs enabled or public access allowed. Organization Policy constraints are enforced *synchronously* at the API level—the bucket creation request is rejected immediately if it violates the policy. This is the correct preventive control.

---

## Question 5
**Correct Answer: C**

**Why C is correct:**
Spot VMs (formerly preemptible VMs) are offered at up to 91% discount compared to on-demand prices. For a batch ML training job—which is fault-tolerant (can checkpoint and restart), short-lived (3 hours), and does not require high availability—Spot VMs provide maximum cost reduction. The key is that the job must be designed to handle preemption gracefully (e.g., checkpoint every N minutes and resume from checkpoint on restart). A custom machine type allows specifying exactly 96 vCPUs and 624 GB RAM, matching the requirement without paying for a larger standard machine type.

**Why A is incorrect:**
An `n2-standard-96` on-demand VM provides the right compute but at full on-demand pricing. For a fault-tolerant batch job, on-demand pricing is unnecessarily expensive compared to Spot pricing. Stopping the VM after completion avoids idle costs but does not reduce the per-hour cost during job execution.

**Why B is incorrect:**
Committed Use Discounts (CUDs) provide 37–55% discount but require a 1-year or 3-year commitment. CUDs make sense for steady-state, always-on workloads. For a batch job that runs for 3 hours, a 1-year CUD would only be beneficial if the job runs frequently enough to justify the commitment. Also, `c3-highmem-88` has 88 vCPUs, not the required 96, so this doesn't match the compute requirement.

**Why D is incorrect:**
Splitting the workload across four `n2-standard-32` VMs (128 vCPUs total, more than needed) adds significant complexity: the team must implement distributed training or workload partitioning, manage inter-VM communication, and handle partial failures. This is architecturally more complex and likely more expensive than a single optimally-sized Spot VM, unless the job is already designed for distributed execution.

---

## Question 6
**Correct Answer: B**

**Why B is correct:**
Cloud Bigtable is a managed, wide-column NoSQL database optimized for time-series, IoT, and high-throughput workloads with low-latency reads at scale. The key design principle for Bigtable time-series is the row key: `device_id#reverse_timestamp` (where reverse timestamp = `Long.MAX_VALUE - timestamp`) places the most recent readings first for each device, making range scans for "latest N readings for device X" extremely efficient. Bigtable delivers single-digit millisecond read latency even at billions of rows. It also natively supports data aging via garbage collection policies (removing data older than 90 days automatically), addressing the hot/cold data requirement.

**Why A is incorrect:**
Cloud SQL for PostgreSQL is a relational database well-suited for transactional workloads but not designed for millions of high-frequency writes per day at the scale described. Even with a composite index on `(device_id, timestamp)`, PostgreSQL's MVCC-based write path and B-tree index maintenance would become a bottleneck at very high write throughput. Sub-100ms read latency for range scans over millions of rows is achievable but requires careful tuning, and Cloud SQL does not scale horizontally.

**Why C is incorrect:**
Firestore in Datastore mode is a document database designed for transactional, flexible-schema application data. Its write throughput is limited (1 write per second per document, batch limits apply) and it is not optimized for the very high-frequency, append-heavy time-series write pattern described. Composite index queries in Datastore have additional constraints and latency overhead. It is not the right fit for IoT time-series at scale.

**Why D is incorrect:**
BigQuery is an excellent analytical database for complex queries over large historical datasets. However, it is not designed for sub-100ms latency on individual or small-range queries—its query engine is optimized for full-table scans with distributed processing, introducing seconds of latency per query. BigQuery is the right tool for ad-hoc analytics on historical sensor data but not for real-time, low-latency operational queries.

---

## Question 7
**Correct Answer: B**

**Why B is correct:**
Cloud CDN is Google's content delivery network, deeply integrated with Cloud Load Balancing. When enabled on an external HTTP(S) Load Balancer's backend bucket (for static assets in Cloud Storage) or backend service (for dynamic origins), Cloud CDN caches responses at Google's globally distributed Points of Presence (PoPs). Static assets (images, CSS, JS) are cached at the PoP nearest to each user, dramatically reducing latency and origin load. Dynamic requests that are not cacheable are forwarded to the origin. This is exactly the described use case.

**Why A is incorrect:**
Cloud DNS geolocation routing policies direct DNS queries to different IP addresses based on the requester's geographic location. This can route users to the nearest regional load balancer, but it does not cache content at edge locations—it is a DNS-level traffic routing feature, not a caching CDN. It does not address static asset caching.

**Why C is incorrect:**
Traffic Director is Google Cloud's managed service mesh control plane for advanced traffic management between microservices within a GCP network (typically for east-west, service-to-service traffic). It is not a CDN and does not cache or serve content to end users from edge locations globally.

**Why D is incorrect:**
Cloud Interconnect and Partner Interconnect provide dedicated or partner-managed private network connections between on-premises environments and Google Cloud's network. They are connectivity products, not content delivery or caching solutions. Setting up Interconnect in each target region would not cache content for end users—it would connect your on-premises data center to Google's network in those regions.

---

## Question 8
**Correct Answer: B**

**Why B is correct:**
Pub/Sub is designed exactly for this asynchronous decoupling pattern. When Service B is unavailable, Pub/Sub retains messages in the subscription until they are acknowledged (message retention is configurable up to 7 days by default). Service A publishes without being blocked by Service B's availability. The acknowledgement deadline (configurable up to 600 seconds / 10 minutes, with extension possible) gives Service B time to process a message before it is redelivered. Crucially, enabling **exactly-once delivery** on the subscription ensures that each message is delivered and processed exactly once, satisfying the "must not process more than once" requirement. Order can be maintained by enabling message ordering on the topic/subscription with an ordering key.

**Why A is incorrect:**
Cloud Tasks is appropriate for task queuing with specific HTTP targets, but setting maximum retry attempts to 0 means failed deliveries are discarded—not retained for 20 minutes. A 20-minute task TTL would cause tasks to expire if not processed within 20 minutes, which is the opposite of what's needed during a maintenance window. Cloud Tasks does not natively provide exactly-once delivery semantics.

**Why C is incorrect:**
Memorystore (Redis) can function as a queue via list data structures (LPUSH/BRPOP), but this requires managing the queue logic in application code, handling consumer failures, and dealing with visibility timeout semantics manually. Redis Streams are better suited for this, but even then, managing exactly-once semantics and durability across Redis restarts is complex. This is a valid pattern but involves significantly more operational overhead than Pub/Sub.

**Why D is incorrect:**
Direct HTTP calls with retry are a synchronous coupling pattern—Service A is blocked (or at least managing retries) while Service B is unavailable. During a 20-minute maintenance window, Service A would need to retry for 20 minutes, holding connections and blocking its own processing thread. This also requires Service A to have retry/backoff logic that handles extended outages, and achieving exactly-once semantics in a retry loop is very difficult without idempotency keys and state management.

---

## Question 9
**Correct Answer: B**

**Why B is correct:**
Two separate node pools is the standard GKE pattern for mixed GPU/CPU workloads. The GPU node pool has GPU-enabled machine types with NVIDIA drivers installed. Adding a **taint** (e.g., `nvidia.com/gpu=present:NoSchedule`) to GPU nodes prevents CPU-only pods (which have no matching toleration) from being scheduled there, preserving expensive GPU resources exclusively for GPU workloads. GPU pods have the matching **toleration** and a **nodeSelector** or **node affinity** targeting the GPU node pool's label, ensuring they land on GPU nodes. CPU pods run on the standard node pool without any taint/toleration configuration needed.

**Why A is incorrect:**
A single GPU node pool would work for GPU pod placement (via resource requests), but CPU-only pods could also be scheduled on expensive GPU nodes, wasting GPU node capacity. Without a taint, the GKE scheduler may place CPU pods on GPU nodes when they have available capacity, which is operationally and cost-inefficient.

**Why C is incorrect:**
PodDisruptionBudgets (PDBs) define the minimum number of pods that must remain available during voluntary disruptions (like node drains during upgrades). They do not control *scheduling* decisions—they cannot prevent the scheduler from placing CPU pods on GPU nodes. This is a fundamental misapplication of PDBs.

**Why D is incorrect:**
GKE Autopilot does support GPU workloads by automatically provisioning nodes with the appropriate GPU type when `nvidia.com/gpu` resource requests are present. However, in Autopilot mode, the user does not manage node pools—Google manages all node infrastructure. While this is a valid approach, the question asks specifically about GKE configuration with node pools, implying Standard mode. Additionally, Autopilot's behavior for GPU isolation (preventing CPU pods on GPU nodes) is managed by Google, not configurable by the user with taints/tolerations in the traditional sense.

---

## Question 10
**Correct Answer: B**

**Why B is correct:**
Warm Standby with Cloud DNS failover is the optimal balance of RTO/RPO and cost for the stated targets. A cross-region Cloud SQL read replica provides continuous, asynchronous replication with typically sub-minute replication lag (RPO < 5 min). Scaled-down VMs in `us-west2` are pre-configured and ready to scale up (RTO < 15 min, far faster than building from scratch). Cloud Storage multi-region buckets replicate data automatically with no additional configuration. Cloud DNS health checks detect failures in seconds and reroute traffic. An automated promotion workflow (via Cloud Monitoring alert + Cloud Run function) handles Cloud SQL replica promotion without manual intervention, keeping RTO well under 15 minutes.

**Why A is incorrect:**
Active-Active across two regions meets the RTO/RPO requirements with the best resilience, but it is the most expensive option (double the compute, storage, and data transfer costs). The question asks for the **lowest ongoing cost** solution that still meets the targets, making Active-Active more than necessary.

**Why C is incorrect:**
Cold Standby (daily snapshots + exports) would result in an RPO of up to 24 hours (data since the last snapshot is lost) and an RTO measured in hours (restoring and reconfiguring everything from snapshots and exports). This fails both the 5-minute RPO and 15-minute RTO targets significantly.

**Why D is incorrect:**
Pilot Light with no running VMs or database in the DR region means that upon a disaster, you must: restore disk snapshots (creating new VMs), restore the database from backup, reconfigure networking, and update DNS. This process realistically takes 1–4 hours, far exceeding the 15-minute RTO requirement.

---

## Question 11
**Correct Answer: B**

**Why B is correct:**
Compute Engine MIG rolling updates allow you to update instances gradually using `gcloud compute instance-groups managed rolling-action start-update`. By setting `maxSurge=1` (at most 1 extra instance created above target size) and `maxUnavailable=0` (no instances taken offline before a replacement is ready), you ensure zero downtime—new instances are created and verified healthy before old ones are removed. To achieve a 10% canary, you can target a subset of instances initially (using `--version` with a target size percentage) and monitor before proceeding with the full rollout. This is the built-in Google Cloud mechanism for zero-downtime rolling deployments on MIGs.

**Why A is incorrect:**
Deleting all existing VMs and letting the MIG recreate them is a disruptive replacement strategy, not a rolling update. All instances are terminated simultaneously, causing complete downtime during the recreation period. This is the opposite of zero-downtime deployment.

**Why C is incorrect:**
Manually SSH-ing into VMs and updating binaries in place is an anti-pattern: it bypasses the MIG's instance template, creates configuration drift (instances are no longer identical to the template), makes rollback difficult, and requires manual coordination across all VMs. This approach does not scale and violates immutable infrastructure principles.

**Why D is incorrect:**
Creating a new MIG and using Traffic Director to split traffic is a valid blue/green deployment approach, but it is significantly more complex than using the built-in MIG rolling update feature, requiring Traffic Director configuration, new load balancer backend service setup, and eventual cleanup of the old MIG. The built-in rolling update capability achieves the stated goal more simply.

---

## Question 12
**Correct Answer: B**

**Why B is correct:**
Cloud Run maintains multiple revisions of a service and allows configuring traffic splits between them (e.g., 80% to revision-1, 20% to revision-2). By default, a new revision may not automatically receive 100% of traffic if a custom traffic split is configured. To ensure every new deployment immediately receives 100% of traffic, configure the service with `--traffic LATEST=100` (using gcloud) or set the traffic to "latest revision: 100%" in the Cloud Console. This makes Cloud Run automatically direct all traffic to the newest revision on every deployment.

**Why A is incorrect:**
Minimum instances controls **cold start** behavior by keeping warm instances ready to serve requests. It has no effect on traffic routing between revisions. Setting minimum instances to 1 ensures the service is always warm, but does not determine which revision receives traffic.

**Why C is incorrect:**
Deleting the previous revision is operationally risky: if the new revision has a bug, there is no previous revision to roll back to without redeploying. Cloud Run retains old revisions for exactly this purpose—instant rollback. Deleting revisions is not a recommended traffic management strategy.

**Why D is incorrect:**
Deploying each revision as a separate Cloud Run service defeats the purpose of Cloud Run's revision management system, creates naming and endpoint management complexity, and prevents using Cloud Run's built-in traffic splitting, rollback, and revision history features. This is an antipattern.

---

## Question 13
**Correct Answer: C**

**Why C is correct:**
Cluster Autoscaler is the GKE feature that automatically adjusts the number of nodes in a node pool based on resource utilization and pending pod scheduling requirements. When nodes are underutilized (pods can be packed onto fewer nodes), Cluster Autoscaler identifies nodes that can be safely drained, cordons them, evicts their pods (which Kubernetes reschedules onto other nodes), and then deletes the empty nodes. With a minimum node count of 1, the cluster will scale down to the minimum while ensuring running pods are rescheduled. This directly addresses the cost overrun from underutilized nodes.

**Why A is incorrect:**
HPA scales the number of pod *replicas* based on CPU, memory, or custom metrics. Reducing replicas reduces pod count and frees node capacity, but does not *remove* nodes from the cluster. The nodes remain running and incur cost even with fewer pods—only Cluster Autoscaler removes nodes. HPA and Cluster Autoscaler work together but serve different functions.

**Why B is incorrect:**
VPA right-sizes pod resource *requests* (CPU and memory) based on historical usage. More accurately sized requests allow the scheduler to bin-pack pods more efficiently onto nodes, potentially enabling Cluster Autoscaler to scale down nodes indirectly. However, VPA alone does not remove nodes—it only adjusts resource requests. Cluster Autoscaler must be the component that actually deletes underutilized nodes.

**Why D is incorrect:**
Node auto-provisioning (NAP) is a GKE feature that *creates new node pools* with optimally-sized machines to accommodate pending pods that cannot be scheduled on existing node pools. It addresses the case where existing node pools don't have the right machine type or GPU for pending pods. It is complementary to Cluster Autoscaler but does not specifically address removing underutilized nodes from existing node pools.

---

## Question 14
**Correct Answer: D**

**Why D is correct:**
Signed URLs are generated by calling the Cloud Storage signing API, which requires the service account to have the `iam.serviceAccounts.signBlob` permission (included in `roles/iam.serviceAccountTokenCreator` when granted on the service account itself, or implicitly available when using a service account key). If this permission was recently removed, **new** signed URL generation requests fail—meaning files uploaded in the last 24 hours have no valid signed URLs. Older files have already-generated signed URLs that were created before the permission was revoked; those URLs contain a cryptographic signature and an expiration time baked in, so they remain valid until they expire. This perfectly explains the symptom: old files (with pre-existing signed URLs) work; new files (whose signed URLs failed to generate) return 403.

**Why A is incorrect:**
A billing issue disabling the Cloud Storage API would affect *all* objects in the bucket universally—both old and new files would fail. The problem is selectively affecting only recently uploaded files, ruling out a service-wide API disruption.

**Why B is incorrect:**
Service account keys have a maximum validity period set by the organization's policy, but they do not have a default 24-hour expiration. A newly expired key would again affect all signed URL generation uniformly. Also, the symptom is that *recently uploaded* files fail, not that the signing service stopped working for all files.

**Why C is incorrect:**
Uniform bucket-level access (UBLA) disables object-level ACLs when enabled and relies entirely on IAM for access control. If UBLA was recently enabled, it would invalidate pre-existing object ACLs—which would cause *older* files (that relied on object ACLs) to fail, not newer files. Additionally, signed URLs bypass ACL and IAM checks when the signing service account has `storage.objects.get` permission on the bucket—they do not depend on object-level ACL entries.

---

## Question 15
**Correct Answer: B**

**Why B is correct:**
Cloud Monitoring natively captures the `run.googleapis.com/request_latencies` distribution metric for Cloud Run services. Using a **percentile aligner** (specifically the 99th percentile) on this distribution metric allows you to monitor p99 latency directly. Setting a threshold of 2000ms (2 seconds) with a 5-minute duration means the alert fires only when p99 exceeds 2 seconds for 5 consecutive minutes—matching the requirement exactly. PagerDuty is supported as a native notification channel in Cloud Monitoring via a PagerDuty integration key configured in the notification channels UI.

**Why A is incorrect:**
A log-based metric counting log entries with `latency > 2s` would measure how many requests exceed 2 seconds in absolute count, not the 99th percentile of all requests. A count metric would trigger on a single slow request, producing too many false positives. The 99th percentile metric is the correct statistical measure for the stated requirement.

**Why C is incorrect:**
Cloud Trace SLOs and burn rate alerts are valid SRE tools for SLO-based alerting (e.g., "error budget burn rate exceeds X"). They are appropriate for long-term reliability tracking. However, a burn rate alert does not directly implement the specific "p99 > 2s for 5 minutes" threshold alerting requirement—burn rate calculates how quickly the error budget is consumed, which is a different operational concept.

**Why D is incorrect:**
Using Cloud Scheduler + Cloud Monitoring API queries + PagerDuty webhooks to build a custom alerting system is unnecessary, error-prone, adds latency (1-minute polling), and creates a system that must itself be monitored for failures. Cloud Monitoring's built-in alerting policies provide this exact capability natively with lower latency (sub-minute evaluation), higher reliability, and no custom code to maintain.

---

## Question 16
**Correct Answer: C**

**Why C is correct:**
High `system_lag` in a Dataflow streaming pipeline means the pipeline cannot keep up with incoming data—messages are accumulating in Pub/Sub faster than they're being processed. Low worker CPU (35%) despite high lag is the diagnostic signature of a **data skew** problem: most workers are waiting (low CPU) while a few workers are overwhelmed processing huge key groups (those few workers are the bottleneck). The remedy is to redistribute the load—using a higher-cardinality grouping key or adding a random salt to the key to spread the work across more workers. After aggregation, the salted partial results can be merged in a subsequent step.

**Why A is incorrect:**
If the pipeline were CPU-bound, worker CPU would be high (near 100%). At 35% CPU, workers have available capacity but are blocked on data distribution, not compute. Adding more workers with the same skewed key distribution would not solve the problem—the hot key would still overwhelm a single worker regardless of how many total workers exist.

**Why B is incorrect:**
Pub/Sub message retention duration controls how long unacknowledged messages are retained (default 7 days). Increasing retention does not affect throughput or the pipeline's ability to process messages faster. The subscription is receiving messages fine—the bottleneck is in the Dataflow processing step, not in Pub/Sub delivery.

**Why D is incorrect:**
BigQuery streaming insert quota limits would manifest as BigQuery write errors in the Dataflow job logs, not as system lag. System lag is measured upstream of the BigQuery sink—it reflects the gap between when messages arrive in Pub/Sub and when they're processed by Dataflow. BigQuery rejections would cause job-level errors and potentially cause the pipeline to retry writes, but system lag reflects the processing backlog, not write failures.

---

## Question 17
**Correct Answer: B**

**Why B is correct:**
Following least privilege, Cloud Build needs exactly two capabilities: (1) pushing container images to Artifact Registry, which requires `roles/artifactregistry.writer` on the specific repository (grants permission to upload/update artifacts but not delete or administer the registry); and (2) deploying to Cloud Run, which requires `roles/run.developer` (grants permission to deploy new revisions and manage traffic, without the ability to delete services or modify IAM). These are the minimum permissions for the described pipeline tasks.

**Why A is incorrect:**
`roles/owner` grants full administrative control over all resources in the project, including billing, IAM, and the ability to delete any resource. This is the maximum possible permission—a severe violation of least privilege. A compromised or misconfigured Cloud Build pipeline with Owner access could destroy the entire project.

**Why C is incorrect:**
`roles/editor` grants read and write access to nearly all GCP services but not IAM administration. While it would allow the pipeline to function, it grants far more access than needed—Cloud Build could modify databases, VMs, networking, and other sensitive resources. Least privilege requires scoping permissions to only what's needed.

**Why D is incorrect:**
`roles/artifactregistry.admin` grants full Artifact Registry administration (including deleting repositories and managing IAM on the registry), and `roles/run.admin` grants full Cloud Run administration (including deleting services and managing IAM). Both are more permissive than required for push-and-deploy operations. `roles/artifactregistry.writer` and `roles/run.developer` provide the same functional capability with fewer risk surface.

---

## Question 18
**Correct Answer: B**

**Why B is correct:**
BigQuery column-level security uses **policy tags** from Data Catalog to enforce access control on specific columns. By creating a `PII` policy tag and applying it to the email and phone columns, you create a fine-grained access boundary. Users with `roles/bigquery.dataViewer` on the dataset can run queries—including aggregate queries—but the BigQuery engine **masks or blocks** data in tagged columns for users who don't have the `roles/datacatalog.categoryFineGrainedReader` role on that policy tag. Aggregate functions like `COUNT(email)` return the count (not the value), satisfying the requirement. This is enforced automatically by BigQuery without any view logic.

**Why A is incorrect:**
Creating a view that excludes PII columns is a valid approach, but it requires maintaining the view definition whenever columns change, and it only hides columns entirely—analysts cannot run `COUNT(email)` or `COUNT(*)` across the full dataset if the email column is needed for counting. Column-level security via policy tags is more granular and maintainable. Also, if analysts have direct dataset access, they can query the base table directly, bypassing the view.

**Why C is incorrect:**
Exporting data with PII columns redacted is a manual, operationally burdensome process: every time new data arrives, you must re-export. Analysts are working on stale, out-of-sync data. This approach also doesn't leverage BigQuery's powerful query engine on the full live dataset. It creates data duplication and consistency challenges.

**Why D is incorrect:**
Row-level security (row access policies) controls *which rows* a user can see, not which *columns*. A row access policy filtering on `email IS NOT NULL` would hide rows where email is null but would still expose the email values in rows where the column is populated. This is the wrong dimension of access control for the stated requirement—the goal is to hide column *values*, not filter rows.

---

## Question 19
**Correct Answer: B**

**Why B is correct:**
IAM Conditions allow attaching attribute-based conditions to IAM role bindings. A date/time condition using `request.time < timestamp("2026-07-12T00:00:00Z")` makes the IAM binding automatically inactive after the specified date—the binding still exists in the policy but evaluates to "deny" for any request after that timestamp. This provides time-limited access without any manual cleanup: on day 8, the auditors' access automatically expires. The condition can be added to a standard IAM binding (`gcloud projects add-iam-policy-binding` with `--condition` flag) and does not require any cron job, reminder, or manual intervention.

**Why A is incorrect:**
Creating a custom role and setting a reminder to delete it relies on human follow-through, which is unreliable. If the team forgets to delete the binding, access persists indefinitely. This is not an automated, self-enforcing access control. IAM Conditions provide the automated expiration without any custom role overhead.

**Why C is incorrect:**
Google Groups with manual member removal requires someone to remember and execute the removal after 7 days. This is operationally error-prone. Additionally, Groups membership management requires separate Google Workspace/Cloud Identity administration, adding process overhead. Unlike IAM Conditions, this is not an automatically enforced expiration.

**Why D is incorrect:**
Service account keys should never be shared with external parties—doing so grants those parties the ability to impersonate the service account indefinitely (until the key is revoked). Service account key expiration policies exist but are not a standard native feature for automatic key expiration on a specific date in all configurations. More fundamentally, external auditors should use their own Google accounts for traceability and auditability; actions performed with a shared service account key are not attributable to an individual auditor.

---

## Question 20
**Correct Answer: B**

**Why B is correct:**
In a Shared VPC architecture, the host project owns the VPC network and subnets. Service projects use the shared subnets for their VM workloads. Private Google Access must be enabled on the **subnet** (which lives in the host project) where the VM resides—this allows VMs without external IPs to reach Google APIs via internal routing. Additionally, for truly private access (traffic never leaving Google's network), DNS must be configured to resolve `storage.googleapis.com` to the private IP ranges (`199.36.153.4/30` for `private.googleapis.com` or `199.36.153.8/30` for `restricted.googleapis.com`). Cloud Router in the host project advertises these routes. VPC Service Controls can optionally be layered on top for additional API-level access control. The Cloud Storage bucket in Service Project B is accessed via the Cloud Storage API—it doesn't matter which project the bucket is in for Private Google Access; what matters is that the VM's subnet has Private Google Access enabled.

**Why A is incorrect:**
VPC peering is used to connect *two separate VPCs* so resources in each VPC can communicate using internal IPs. In a Shared VPC model, Service Project A's VMs are already on the host project's shared VPC—they're in the same VPC as all other service projects. VPC peering between projects in a Shared VPC is not the mechanism for enabling Private Google Access to Google APIs; that is handled by subnet-level Private Google Access settings and DNS.

**Why C is incorrect:**
Assigning a temporary external IP address is the antithesis of private access—it routes VM traffic through the public internet to reach the Cloud Storage API. This violates the requirement to keep traffic within Google's network and is a security regression. External IPs also introduce additional attack surface and should be avoided for VMs that don't need them.

**Why D is incorrect:**
Cloud NAT allows VMs without external IPs to initiate outbound connections to the *public internet* by translating their internal IP to a shared external IP. Cloud NAT traffic goes through the public internet—it does not provide a private path to Google APIs. Private Google Access is the correct feature for keeping Google API traffic within Google's network. Cloud NAT is for reaching the public internet, not for private API access.

---

*End of ACE_Practice_Exam_02.md*

---

> **Disclaimer:** This practice exam is intended for study purposes only. Question content is derived from the official Google Cloud ACE Exam Guide (June 2026 version) and publicly available Google Cloud documentation. It is not affiliated with or endorsed by Google LLC. Google Cloud service features may change; always verify against current official Google Cloud documentation.