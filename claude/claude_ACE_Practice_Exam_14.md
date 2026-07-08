# Google Cloud Associate Cloud Engineer
## Practice Exam 02

**Total Questions:** 25  
**Time Allowed:** 120 minutes  
**Format:** Single-answer multiple choice  
**Domains Covered:** All 5 Official ACE Exam Domains

---

## Instructions

Select the single best answer for each question. Each question has exactly four options (A–D). Only one option is correct. Read each scenario carefully before selecting your answer.

---

## Questions

---

### Domain 1: Setting Up a Cloud Solution Environment

---

**Question 1**
Your company has an Organization node with multiple folders and projects. A new compliance requirement states that no project within the **Finance** folder may have external IP addresses assigned to any VM. You want to enforce this with minimum ongoing maintenance. What should you do?

A. Write a Cloud Function that periodically scans all VMs in Finance projects and removes external IPs.  
B. Apply the Organization Policy constraint `constraints/compute.vmExternalIpAccess` with `DENY` at the Finance folder level.  
C. Create a firewall rule in each Finance project to block all ingress from `0.0.0.0/0`.  
D. Grant Finance project owners `roles/compute.networkViewer` only, so they cannot assign external IPs.

---

**Question 2**
You are managing multiple Google Cloud configurations on your workstation — one for production and one for development. You want to switch your active `gcloud` configuration from `prod-config` to `dev-config`. Which command should you run?

A. `gcloud config switch dev-config`  
B. `gcloud configurations activate dev-config`  
C. `gcloud init --configuration=dev-config`  
D. `gcloud config set configuration dev-config`

---

**Question 3**
Your team needs to grant a contractor temporary access to create and manage Compute Engine instances in a single project for 30 days. The contractor should not have access to any other services. Which approach best follows the principle of least privilege?

A. Add the contractor's Google account to the project with `roles/editor`.  
B. Add the contractor's Google account to the project with `roles/compute.instanceAdmin.v1`, and set a 30-day expiry using IAM Conditions with a `request.time` expression.  
C. Create a shared service account for the contractor and give them the service account key file.  
D. Add the contractor as a project `roles/owner` and revoke access manually after 30 days.

---

**Question 4**
Your organization wants all Cloud Logging export sinks to route logs from every project to a central Cloud Storage bucket managed by the security team. The sink must capture logs from all current and future projects automatically. At which level should you create the aggregated export sink?

A. At each project level, created manually for every project.  
B. At the Folder level of the top-level folder that contains all projects.  
C. At the Organization level, using an aggregated sink.  
D. At the Billing Account level using a log export filter.

---

**Question 5**
A developer needs to authenticate `gcloud` CLI on a CI/CD pipeline runner that has no browser access. Which authentication method is appropriate?

A. `gcloud auth login` using the default browser flow.  
B. `gcloud auth activate-service-account --key-file=key.json`  
C. `gcloud auth application-default login --no-launch-browser`  
D. Set the `GOOGLE_OAUTH_TOKEN` environment variable with a personal access token.

---

### Domain 2: Planning and Configuring a Cloud Solution

---

**Question 6**
You are designing storage for a mobile application that needs to store user profile data as flexible, schema-less JSON documents, support offline sync on mobile clients, and scale automatically without manual provisioning. Which Google Cloud storage service is the best fit?

A. Cloud SQL for MySQL  
B. Cloud Bigtable  
C. Firestore  
D. Memorystore for Redis

---

**Question 7**
Your data science team runs large-scale batch ML training jobs on Compute Engine that can tolerate interruptions and restart from checkpoints. The jobs run for 4–6 hours. You want to minimize VM costs as much as possible. Which VM option is most appropriate?

A. N2 on-demand VMs with 1-year Committed Use Discounts  
B. Spot VMs  
C. E2 shared-core VMs  
D. N1 VMs with sustained use discounts only

---

**Question 8**
You need to estimate the monthly cost of running a 3-node GKE cluster with `n2-standard-8` nodes in `us-central1` before provisioning it. Which tool should you use?

A. Cloud Billing export to BigQuery  
B. `gcloud compute instances describe` with `--format=cost`  
C. Google Cloud Pricing Calculator  
D. Cloud Monitoring cost dashboards

---

**Question 9**
Your application currently runs on-premises and uses a PostgreSQL database. You want to migrate it to Google Cloud with the least amount of refactoring, keeping the same PostgreSQL interface and SQL compatibility. Which service should you choose?

A. Cloud Spanner  
B. Cloud SQL for PostgreSQL  
C. AlloyDB for PostgreSQL  
D. BigQuery

---

**Question 10**
You are designing a network for an application that has a web tier in `us-central1` and a database tier that must only be accessible from the web tier — never from the internet. The database tier does need to download OS patches from the internet outbound. Which architecture satisfies both requirements?

A. Place the database VMs in a public subnet with a firewall rule blocking all inbound internet traffic.  
B. Place the database VMs in a private subnet with no external IPs; use Cloud NAT attached to the subnet for outbound internet access.  
C. Place the database VMs in a private subnet and assign them ephemeral external IPs only during patch windows.  
D. Use a VPN tunnel between the database subnet and the internet to allow outbound-only traffic.

---

### Domain 3: Deploying and Implementing a Cloud Solution

---

**Question 11**
You need to create a snapshot of a persistent disk named `data-disk-1` in zone `us-east1-b` and store it in the snapshot resource named `data-disk-snapshot-1`. Which `gcloud` command is correct?

A. `gcloud compute disks snapshot data-disk-1 --snapshot-names=data-disk-snapshot-1 --zone=us-east1-b`  
B. `gcloud compute snapshots create data-disk-snapshot-1 --source-disk=data-disk-1 --zone=us-east1-b`  
C. `gcloud compute disks backup data-disk-1 --name=data-disk-snapshot-1 --region=us-east1`  
D. `gcloud compute instances snapshot data-disk-1 --snapshot=data-disk-snapshot-1 --zone=us-east1-b`

---

**Question 12**
You have a GKE Deployment named `payments-api` with 3 replicas. You need to update the container image to `gcr.io/my-project/payments-api:v2` with zero downtime. Which `kubectl` command performs a rolling update?

A. `kubectl replace deployment payments-api --image=gcr.io/my-project/payments-api:v2`  
B. `kubectl set image deployment/payments-api payments-api=gcr.io/my-project/payments-api:v2`  
C. `kubectl apply image deployment/payments-api --new-image=gcr.io/my-project/payments-api:v2`  
D. `kubectl rollout update deployment/payments-api --image=gcr.io/my-project/payments-api:v2`

---

**Question 13**
You need to copy an entire Cloud Storage bucket named `gs://source-bucket` to a new bucket named `gs://dest-bucket`, preserving all object metadata and preserving the folder structure. Which command is correct?

A. `gsutil cp gs://source-bucket gs://dest-bucket`  
B. `gsutil rsync -r gs://source-bucket gs://dest-bucket`  
C. `gsutil cp -r gs://source-bucket/* gs://dest-bucket`  
D. `gcloud storage buckets copy gs://source-bucket gs://dest-bucket --recursive`

---

**Question 14**
Your team uses Cloud Run and wants to deploy a new revision but only route 10% of live traffic to it initially, keeping 90% on the current stable revision, to validate the new version before a full rollout. How do you accomplish this?

A. Deploy the new revision with `--no-traffic`, then use `gcloud run services update-traffic` to split traffic.  
B. Create a second Cloud Run service and use a load balancer to split traffic 90/10 between services.  
C. Deploy the new revision and use Cloud Armor to route 10% of requests to the new revision.  
D. Tag the new revision, then modify the Cloud Run service URL mappings manually in the console.

---

**Question 15**
You need to deploy a Cloud Function (2nd gen) in `us-central1` that is triggered by messages published to a Pub/Sub topic named `order-events`. The function source is in a local directory. Which `gcloud` command correctly deploys this?

A. `gcloud functions deploy process-orders --gen2 --runtime=python311 --region=us-central1 --source=. --entry-point=handler --trigger-topic=order-events`  
B. `gcloud functions create process-orders --gen2 --runtime=python311 --region=us-central1 --trigger=pubsub --topic=order-events --source=.`  
C. `gcloud functions deploy process-orders --runtime=python311 --region=us-central1 --trigger-topic=order-events --source=. --entry-point=handler`  
D. `gcloud functions deploy process-orders --gen2 --runtime=python311 --region=us-central1 --source=. --entry-point=handler --trigger-resource=order-events --trigger-event=google.pubsub.topic.publish`

---

**Question 16**
You are running a GKE cluster and need to scale the `frontend` deployment to 8 replicas immediately using an imperative command. Which command is correct?

A. `kubectl resize deployment frontend --replicas=8`  
B. `kubectl scale deployment frontend --replicas=8`  
C. `kubectl set replicas deployment/frontend 8`  
D. `kubectl update deployment frontend --replicas=8`

---

**Question 17**
You need to configure a Cloud SQL for MySQL instance to automatically fail over to a standby instance in the same region if the primary becomes unavailable, with no manual intervention. Which feature should you enable?

A. Read Replica in the same zone  
B. Point-in-time recovery (PITR)  
C. High Availability (HA) with a standby instance  
D. External primary replication

---

### Domain 4: Ensuring Successful Operation of a Cloud Solution

---

**Question 18**
Your GKE cluster's nodes are consistently running at 90%+ CPU utilization, causing pod scheduling failures. You need to add more nodes to the cluster automatically without manual intervention. Which GKE feature should you enable?

A. Horizontal Pod Autoscaler (HPA)  
B. Vertical Pod Autoscaler (VPA)  
C. Cluster Autoscaler  
D. Node Auto-Provisioning with a larger machine type

---

**Question 19**
You need to view real-time CPU and memory utilization for a specific Compute Engine VM named `backend-vm-1` without installing any additional agents. Which Cloud Monitoring metric provides this out of the box?

A. `compute.googleapis.com/instance/cpu/utilization` — available via the default Ops Agent  
B. `compute.googleapis.com/instance/cpu/utilization` — available via the built-in hypervisor-level metric without any agent  
C. `agent.googleapis.com/cpu/utilization` — available only after installing the Ops Agent  
D. `custom.googleapis.com/cpu_utilization` — must be created as a custom metric via the Monitoring API

---

**Question 20**
A Cloud Run service is returning HTTP 429 errors during peak hours. You want to identify the exact time the error rate spiked and correlate it with deployment events. Which combination of tools should you use?

A. Cloud Trace and Cloud Profiler  
B. Cloud Monitoring dashboards for the `run.googleapis.com/request_count` metric filtered by `response_code=429`, and Cloud Audit Logs for deployment events  
C. Cloud Logging log-based metrics and Cloud Debugger  
D. Error Reporting and Cloud Build history

---

**Question 21**
You have a multi-region Cloud Storage bucket serving static assets for a global website. You notice users in Asia are experiencing high latency. The bucket is currently set to `us-central1` (single region). What is the most effective change to reduce latency for global users?

A. Change the bucket storage class from Standard to Nearline.  
B. Recreate the bucket as a Multi-Region bucket (`US`) which covers North America only.  
C. Recreate the bucket as a Dual-Region bucket spanning `us-central1` and `asia-east1`.  
D. Recreate the bucket as a Multi-Region bucket with location set to `ASIA` or use a `nam4` / `eur4` dual-region; for true global coverage, use the `MULTI_REGION` option with location `US`, `EU`, or `ASIA` closest to user clusters, or a CDN in front of a single-region bucket.

---

**Question 22**
You need to check the rollout status of a Deployment named `inventory-service` in GKE and confirm that all replicas have been successfully updated. Which command should you run?

A. `kubectl describe deployment inventory-service`  
B. `kubectl rollout status deployment/inventory-service`  
C. `kubectl get pods --selector=app=inventory-service --watch`  
D. `kubectl logs deployment/inventory-service --all-containers`

---

### Domain 5: Configuring Access and Security

---

**Question 23**
A Compute Engine VM running your application needs to write metrics to Cloud Monitoring and write logs to Cloud Logging, but should have no other Google Cloud permissions. Which service account configuration is correct?

A. Attach the default Compute Engine service account, which has `roles/editor` by default.  
B. Create a custom service account, grant it `roles/monitoring.metricWriter` and `roles/logging.logWriter`, and attach it to the VM.  
C. Create a custom service account, grant it `roles/monitoring.admin` and `roles/logging.admin`, and attach it to the VM.  
D. Attach no service account and use API keys for monitoring and logging authentication.

---

**Question 24**
A team member needs to be able to view all resources in a project for troubleshooting purposes but must not be able to make any changes. They also need to read (but not write) data in Cloud Storage buckets. Which combination of roles should you grant at the project level?

A. `roles/viewer` only  
B. `roles/viewer` and `roles/storage.objectViewer`  
C. `roles/browser` and `roles/storage.objectViewer`  
D. `roles/viewer` and `roles/storage.objectAdmin`

---

**Question 25**
Your company must comply with a regulation requiring all administrative actions across all Google Cloud services to be logged and retained for 2 years. You also need to ensure that Data Access logs are enabled for Cloud Storage. What is the correct configuration?

A. Admin Activity Logs are enabled by default and cannot be disabled; enable Data Access logs for Cloud Storage in the project's IAM & Admin → Audit Logs settings, then create a log sink to a Cloud Storage bucket with a 2-year retention policy on the bucket.  
B. Enable Admin Activity Logs in Cloud Monitoring; enable Data Access logs by installing the Ops Agent on all VMs; create a Pub/Sub export for 2-year retention.  
C. Admin Activity Logs must be manually enabled per service; Data Access Logs are enabled by default for all services including Cloud Storage.  
D. Create a log-based metric for all admin actions and a Cloud Scheduler job to export logs to BigQuery every 24 hours for 2-year retention.

---

---

## Answer Key

---

**Question 1**
* **Correct Answer:** B
* **Why B is correct:** Organization Policy constraints are the correct mechanism for enforcing configuration guardrails at scale. The `constraints/compute.vmExternalIpAccess` constraint, set to `DENY` at the Finance folder, is inherited by all projects within that folder — including new ones created in the future — without any ongoing manual effort.
* **Why A is incorrect:** A Cloud Function that periodically scans for violations is reactive, not preventive. A VM could exist with an external IP for hours before the function removes it, and this approach requires ongoing maintenance of the function itself.
* **Why C is incorrect:** Firewall rules block network *traffic*, not the *assignment* of external IPs to VMs. A VM could still be assigned an external IP address; the firewall would only restrict what traffic reaches it.
* **Why D is incorrect:** `roles/compute.networkViewer` is a read-only role for viewing network resources. Restricting roles doesn't prevent existing project owners or editors from assigning external IPs to VMs.

---

**Question 2**
* **Correct Answer:** B
* **Why B is correct:** `gcloud configurations activate dev-config` is the correct command to switch the active named configuration. Named configurations in the Cloud SDK allow managing multiple environments (projects, accounts, regions) and this command makes `dev-config` the active one immediately.
* **Why A is incorrect:** `gcloud config switch` is not a valid command. The correct verb is `configurations activate`.
* **Why C is incorrect:** `gcloud init --configuration=dev-config` would launch the interactive `init` wizard, potentially overwriting the existing `dev-config` settings. It is not the correct command for simply switching to an existing configuration.
* **Why D is incorrect:** `gcloud config set configuration` is not valid syntax. The `gcloud config set` command sets individual properties (like `project` or `account`), not the active named configuration itself.

---

**Question 3**
* **Correct Answer:** B
* **Why B is correct:** `roles/compute.instanceAdmin.v1` grants the exact permissions needed to create, start, stop, and manage Compute Engine instances without access to other services. IAM Conditions with a `request.time` expression (e.g., `request.time < timestamp("2025-09-01T00:00:00Z")`) provide automatic expiration, enforcing the 30-day limit without manual revocation.
* **Why A is incorrect:** `roles/editor` grants broad read/write access across most Google Cloud services — far more than just Compute Engine. This violates the principle of least privilege.
* **Why C is incorrect:** Sharing a service account key file with a contractor is a security anti-pattern. The key is a static, long-lived credential that is difficult to monitor and revoke. Service accounts should authenticate applications, not individual humans.
* **Why D is incorrect:** `roles/owner` grants full control over the project including IAM management and billing — the broadest possible scope. Relying on manual revocation after 30 days is error-prone and does not enforce the time limit automatically.

---

**Question 4**
* **Correct Answer:** C
* **Why C is correct:** An aggregated log sink at the Organization level captures logs from all resources across all folders and projects within the organization — including projects created after the sink is set up. This is the only approach that automatically captures logs from future projects, meeting the "all current and future projects" requirement with zero ongoing maintenance.
* **Why A is incorrect:** Creating individual sinks per project does not scale and does not automatically cover new projects. Each new project would require a manually created sink.
* **Why B is incorrect:** A Folder-level aggregated sink would work if all projects are under a single top-level folder. However, Organization-level is the correct answer for capturing across all projects regardless of folder structure.
* **Why D is incorrect:** Billing Account-level log sinks are not a feature of Cloud Logging. Log sinks operate at the Project, Folder, or Organization level.

---

**Question 5**
* **Correct Answer:** B
* **Why B is correct:** `gcloud auth activate-service-account --key-file=key.json` authenticates the CLI using a service account key file, which is the standard method for non-interactive, headless environments like CI/CD pipelines where no browser is available.
* **Why A is incorrect:** `gcloud auth login` initiates an OAuth2 browser-based authentication flow, which requires a browser. This is not usable in a headless CI/CD pipeline runner.
* **Why C is incorrect:** `gcloud auth application-default login --no-launch-browser` generates a URL for manual authentication but still requires a human to visit the URL and complete the OAuth flow — not suitable for fully automated pipelines.
* **Why D is incorrect:** `GOOGLE_OAUTH_TOKEN` is not a standard Google Cloud environment variable for gcloud authentication. Google Cloud uses `GOOGLE_APPLICATION_CREDENTIALS` (pointing to a key file) or Workload Identity for pipeline authentication.

---

**Question 6**
* **Correct Answer:** C
* **Why C is correct:** Firestore is Google Cloud's serverless, NoSQL document database designed specifically for mobile and web applications. It natively supports offline data sync through its client SDKs, stores data as flexible JSON-like documents, and scales automatically — matching all three requirements.
* **Why A is incorrect:** Cloud SQL is a managed relational database. It uses a fixed schema, does not support offline mobile sync natively, and requires instance sizing (manual provisioning decisions).
* **Why B is incorrect:** Cloud Bigtable is a high-throughput, wide-column NoSQL database optimized for large-scale analytical and time-series workloads. It does not provide offline mobile sync SDKs and is not designed for user-facing mobile applications.
* **Why D is incorrect:** Memorystore for Redis is an in-memory cache for low-latency data access. It is not a persistent document store and does not support offline mobile sync.

---

**Question 7**
* **Correct Answer:** B
* **Why B is correct:** Spot VMs offer the deepest discounts on Compute Engine (up to 91% off on-demand pricing). For batch ML training jobs that can checkpoint and restart after interruption, Spot VMs are the ideal cost optimization choice. The 4–6 hour duration and checkpoint capability means preemption is an acceptable risk.
* **Why A is incorrect:** 1-year CUDs provide a significant discount (~37% for resource-based, ~57% for machine-type based) but require committing to usage regardless of actual need. For batch workloads that don't run continuously, CUDs are less cost-effective than Spot pricing.
* **Why C is incorrect:** E2 shared-core VMs (e2-micro, e2-small, etc.) are inexpensive but have very limited vCPU and memory. They are inappropriate for large-scale ML training workloads which require substantial compute resources.
* **Why D is incorrect:** Sustained use discounts are applied automatically to on-demand instances that run for a significant portion of the month. They offer a modest discount (up to ~30%) but are far less than Spot VM discounts for interruptible workloads.

---

**Question 8**
* **Correct Answer:** C
* **Why C is correct:** The Google Cloud Pricing Calculator (cloud.google.com/products/calculator) allows you to configure GKE cluster specifications — including node count, machine type, and region — and get an estimated monthly cost before provisioning any resources. This is the purpose-built tool for pre-deployment cost estimation.
* **Why A is incorrect:** Cloud Billing export to BigQuery captures actual spending after resources are provisioned and running. It cannot estimate the cost of resources that don't exist yet.
* **Why B is incorrect:** `gcloud compute instances describe` describes existing VM instances. It does not have a `--format=cost` flag and cannot provide cost estimates.
* **Why D is incorrect:** Cloud Monitoring cost dashboards show actual resource consumption and costs for running infrastructure. They do not provide pre-provisioning cost estimates.

---

**Question 9**
* **Correct Answer:** B
* **Why B is correct:** Cloud SQL for PostgreSQL is a fully managed relational database service that provides full PostgreSQL compatibility. Migrating an on-premises PostgreSQL database to Cloud SQL requires minimal refactoring — the same SQL syntax, drivers, and connection strings (with minor endpoint changes) continue to work.
* **Why A is incorrect:** Cloud Spanner uses a dialect of SQL (ANSI 2011 with extensions) but is not PostgreSQL-compatible. Migrating from PostgreSQL to Spanner would require significant refactoring of schema design, queries, and application code.
* **Why C is incorrect:** AlloyDB for PostgreSQL is a PostgreSQL-compatible, high-performance managed database that is excellent for demanding OLTP workloads. However, for a straightforward migration with "least refactoring" as the goal, Cloud SQL is the simpler and more direct path. AlloyDB is the right choice when performance at scale beyond Cloud SQL is needed.
* **Why D is incorrect:** BigQuery is an analytical data warehouse, not an OLTP database. It does not support the same transactional PostgreSQL workloads and would require a complete redesign of the application's data access layer.

---

**Question 10**
* **Correct Answer:** B
* **Why B is correct:** Placing database VMs in a private subnet with no external IPs prevents all inbound internet connections (there is no internet-routable address to connect to). Cloud NAT provides outbound-only internet access for the private VMs, allowing them to download patches from the internet without being reachable from outside the VPC.
* **Why A is incorrect:** A VM in a "public subnet" with an external IP *can* receive inbound connections from the internet. A firewall rule blocking ingress can mitigate this, but the external IP still exists and represents an unnecessary attack surface. Best practice is to avoid assigning external IPs altogether for private resources.
* **Why C is incorrect:** Assigning ephemeral external IPs during patch windows makes the database VMs temporarily internet-reachable, even if only briefly. This is a security risk and is unnecessary given Cloud NAT can provide outbound access without exposing a public IP.
* **Why D is incorrect:** VPN tunnels connect two private networks (e.g., on-premises to GCP), not a subnet to the public internet for outbound patching. This is not the correct use case for a VPN, and this configuration does not exist as described.

---

**Question 11**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute disks snapshot` is the correct command to create a snapshot of a persistent disk. `--snapshot-names` specifies the name of the resulting snapshot, and `--zone` identifies the source disk's zone. This is the standard, correct syntax for this operation.
* **Why B is incorrect:** `gcloud compute snapshots create` is not valid — you cannot create a snapshot resource directly using this command path. Snapshots are created from disks using `gcloud compute disks snapshot`.
* **Why C is incorrect:** `gcloud compute disks backup` is not a valid command. There is no `backup` subcommand for `gcloud compute disks`. Additionally, snapshots are zonal source operations, not regional.
* **Why D is incorrect:** `gcloud compute instances snapshot` is not a valid command. Snapshots are created from *disks*, not instances, using `gcloud compute disks snapshot`.

---

**Question 12**
* **Correct Answer:** B
* **Why B is correct:** `kubectl set image deployment/payments-api payments-api=gcr.io/my-project/payments-api:v2` is the correct imperative command to update the container image in a Deployment. Kubernetes will perform a rolling update by default, gradually replacing old pods with new ones to maintain availability.
* **Why A is incorrect:** `kubectl replace` replaces an entire resource from a file, not by setting individual fields like the image. It would require a complete manifest and would perform a full replacement, not an in-place rolling update triggered by an image change.
* **Why C is incorrect:** `kubectl apply image` is not a valid command. `kubectl apply` applies a configuration from a file using `kubectl apply -f`, not by specifying image directly as a positional argument.
* **Why D is incorrect:** `kubectl rollout update` is not a valid command. The `kubectl rollout` command group supports `status`, `history`, `pause`, `resume`, and `undo` — but not `update`.

---

**Question 13**
* **Correct Answer:** B
* **Why B is correct:** `gsutil rsync -r gs://source-bucket gs://dest-bucket` recursively synchronizes the source bucket to the destination, copying all objects and preserving the folder structure. `rsync` is the correct tool for bucket-to-bucket copies as it also handles incremental updates and avoids re-copying objects that already exist at the destination.
* **Why A is incorrect:** `gsutil cp gs://source-bucket gs://dest-bucket` without the `-r` flag will not copy the contents of the bucket — it would attempt to copy the bucket URL as if it were an object reference, which will fail or produce unexpected results.
* **Why C is incorrect:** `gsutil cp -r gs://source-bucket/* gs://dest-bucket` uses a shell wildcard glob that may not expand correctly in all shells when referencing GCS URIs. The `rsync -r` approach is more reliable and idiomatic for bucket-to-bucket copy.
* **Why D is incorrect:** `gcloud storage buckets copy` is not a valid command. `gcloud storage` supports commands like `gcloud storage cp` (equivalent to `gsutil cp`), but `buckets copy` is not the correct syntax for copying objects between buckets.

---

**Question 14**
* **Correct Answer:** A
* **Why A is correct:** The correct Cloud Run traffic splitting workflow is: deploy a new revision with `--no-traffic` (so it receives 0% initially), then use `gcloud run services update-traffic SERVICE --to-revisions=REVISION-NAME=10,STABLE-REVISION=90` to gradually shift traffic. This is the native, built-in Cloud Run canary deployment mechanism.
* **Why B is incorrect:** Creating a second Cloud Run service for traffic splitting adds unnecessary complexity and operational overhead. Cloud Run natively supports traffic splitting between revisions within a single service.
* **Why C is incorrect:** Cloud Armor is a web application firewall and DDoS protection service. It operates on security policies (allow/deny rules based on IP, geography, etc.) and cannot split traffic by percentage between service revisions.
* **Why D is incorrect:** Cloud Run revision traffic is managed through the service's traffic configuration, not through URL mapping. While tags can assign specific URLs to revisions for testing, the traffic percentage split is configured through `gcloud run services update-traffic`, not through manual URL mapping edits.

---

**Question 15**
* **Correct Answer:** A
* **Why A is correct:** For Cloud Functions 2nd gen with a Pub/Sub trigger, the correct command uses `--gen2`, `--runtime`, `--region`, `--source`, `--entry-point`, and `--trigger-topic`. The `--trigger-topic` flag is the correct flag for specifying a Pub/Sub topic trigger in 2nd gen Cloud Functions.
* **Why B is incorrect:** `gcloud functions create` is not a valid command. The correct command is `gcloud functions deploy`. There is no `--trigger=pubsub` flag; the correct flag is `--trigger-topic`.
* **Why C is incorrect:** This command is missing `--gen2`, which is required to deploy a 2nd generation Cloud Function. Without `--gen2`, this would attempt to deploy a 1st gen function, which has different behavior, limitations, and trigger syntax.
* **Why D is incorrect:** `--trigger-resource` and `--trigger-event=google.pubsub.topic.publish` are 1st gen Cloud Functions trigger flags. For 2nd gen functions, the correct flag is `--trigger-topic`. Using 1st gen flags with `--gen2` will result in an error.

---

**Question 16**
* **Correct Answer:** B
* **Why B is correct:** `kubectl scale deployment frontend --replicas=8` is the correct imperative command to immediately scale a Deployment to a specified number of replicas. This is the standard, well-documented kubectl command for this operation.
* **Why A is incorrect:** `kubectl resize` is not a valid kubectl command. There is no `resize` subcommand in the kubectl toolset.
* **Why C is incorrect:** `kubectl set replicas` is not valid syntax. `kubectl set` supports subcommands like `image`, `env`, and `resources`, but not `replicas`. The correct command for scaling is `kubectl scale`.
* **Why D is incorrect:** `kubectl update` is not a valid kubectl command. Resource updates are performed with `kubectl apply`, `kubectl edit`, `kubectl patch`, or specific imperative commands like `kubectl scale`.

---

**Question 17**
* **Correct Answer:** C
* **Why C is correct:** Cloud SQL High Availability (HA) configures a primary instance and a standby instance in the same region (in a different zone). If the primary becomes unavailable, Cloud SQL automatically fails over to the standby with no manual intervention required. This is the native, managed automatic failover solution for Cloud SQL.
* **Why A is incorrect:** Read Replicas are designed to offload read traffic from the primary instance. They do not participate in automatic failover. If the primary goes down, a read replica does not automatically become the new primary.
* **Why B is incorrect:** Point-in-time recovery (PITR) enables restoring a database to any point in time using transaction logs. It is a backup/recovery feature for data corruption or accidental deletion scenarios, not an automatic failover mechanism.
* **Why D is incorrect:** External primary replication configures Cloud SQL as a replica of an external (on-premises or other cloud) database. It is an inbound replication configuration used for migration scenarios, not for high availability of a Cloud SQL primary instance.

---

**Question 18**
* **Correct Answer:** C
* **Why C is correct:** The Cluster Autoscaler monitors pod scheduling failures caused by insufficient node resources and automatically adds nodes to the cluster when pods cannot be scheduled. It also removes underutilized nodes when demand decreases. This directly addresses the problem of nodes running at capacity and pod scheduling failures.
* **Why A is incorrect:** The Horizontal Pod Autoscaler (HPA) scales the *number of pods* in a Deployment based on CPU, memory, or custom metrics. It does not add new nodes to the cluster. If all nodes are at capacity, adding more pods won't help — the new pods will simply remain in `Pending` state.
* **Why B is incorrect:** The Vertical Pod Autoscaler (VPA) adjusts the CPU and memory *requests and limits* for individual pods based on actual usage. It does not add nodes and does not resolve node-level capacity constraints.
* **Why D is incorrect:** Node Auto-Provisioning is an extension of Cluster Autoscaler that can create new node pools with different machine types to satisfy pod requirements. While it could eventually help, enabling Cluster Autoscaler on existing node pools is the direct and immediate solution for the described problem.

---

**Question 19**
* **Correct Answer:** B
* **Why B is correct:** The `compute.googleapis.com/instance/cpu/utilization` metric is collected at the hypervisor level by Google Cloud infrastructure and is available in Cloud Monitoring for all Compute Engine VMs automatically — no agent installation is required. This is the built-in CPU metric available out of the box.
* **Why A is incorrect:** This answer correctly identifies the metric name but incorrectly states it requires the Ops Agent. The hypervisor-level CPU metric is available without any agent.
* **Why C is incorrect:** `agent.googleapis.com/cpu/utilization` is indeed an agent-collected metric, but it is not required just to view basic CPU utilization. The hypervisor metric is sufficient for this use case and requires no additional setup.
* **Why D is incorrect:** `custom.googleapis.com/cpu_utilization` is a custom metric namespace that requires application code or an external process to write metric data via the Cloud Monitoring API. CPU utilization for Compute Engine VMs does not need to be created as a custom metric.

---

**Question 20**
* **Correct Answer:** B
* **Why B is correct:** Cloud Monitoring provides the `run.googleapis.com/request_count` metric, which can be filtered by `response_code_class` or `response_code` to isolate 429 errors and charted over time to identify the exact spike. Cloud Audit Logs (specifically Admin Activity logs) capture Cloud Run deployment events, allowing you to correlate the error spike with the timing of a new revision deployment.
* **Why A is incorrect:** Cloud Trace records latency data for distributed request tracing. Cloud Profiler captures CPU and memory profiles for performance optimization. Neither tool is appropriate for identifying HTTP error rate spikes or correlating them with deployment events.
* **Why C is incorrect:** While log-based metrics can be useful, the built-in `run.googleapis.com/request_count` metric is more direct and precise for tracking HTTP error rates. Cloud Debugger (now deprecated) is for inspecting application state at a specific code line, not for operational incident investigation.
* **Why D is incorrect:** Error Reporting aggregates application errors from logs and is useful for tracking exception rates, but it does not provide the time-series granularity needed to pinpoint a specific spike correlated with deployment timing. Cloud Build history shows build pipeline runs, not Cloud Run deployment events.

---

**Question 21**
* **Correct Answer:** D
* **Why D is correct:** For a global user base with high latency from Asia, the most effective solution is to front the Cloud Storage bucket with a Cloud CDN-enabled load balancer (or use a Multi-Region bucket with the `ASIA` multi-region location for Asian users). However, the single best architectural answer for *global* coverage is using Cloud CDN in front of a backend bucket, which caches content at Google's global edge PoPs — including those in Asia — dramatically reducing latency without the cost overhead of storing redundant copies globally.
* **Why A is incorrect:** Storage class (Standard vs. Nearline) affects cost and retrieval latency for infrequently accessed data, not the network round-trip latency experienced by end users in distant regions.
* **Why B is incorrect:** The `US` multi-region bucket stores redundant copies across US data centers only. It does not replicate data to Asia and would not reduce latency for Asian users.
* **Why C is incorrect:** A `us-central1` / `asia-east1` dual-region bucket (`nam4` or similar) would reduce latency for users in those two specific regions by storing copies in both, and is a valid improvement. However, it covers only two regions and does not provide the broad global edge coverage that Cloud CDN delivers across many more locations.

---

**Question 22**
* **Correct Answer:** B
* **Why B is correct:** `kubectl rollout status deployment/inventory-service` is purpose-built for monitoring the progress of a Deployment rollout. It streams real-time status updates — including how many replicas have been updated — and exits with a success code (0) when the rollout completes successfully, or a non-zero code if it fails. This is the definitive command for verifying rollout completion.
* **Why A is incorrect:** `kubectl describe deployment inventory-service` provides detailed information about the Deployment including events, conditions, and replica counts, but it requires manual interpretation and does not provide a clean pass/fail signal for rollout completion. It's useful for debugging but not for automated rollout verification.
* **Why C is incorrect:** `kubectl get pods --selector=app=inventory-service --watch` shows pod state changes in real time, but requires manual observation to determine when all replicas have been updated. It doesn't provide a clear completion signal or summarize the overall rollout state.
* **Why D is incorrect:** `kubectl logs deployment/inventory-service` streams application logs from a pod in the deployment. It does not provide any information about the rollout progress or replica update status.

---

**Question 23**
* **Correct Answer:** B
* **Why B is correct:** `roles/monitoring.metricWriter` grants the ability to write metric data to Cloud Monitoring, and `roles/logging.logWriter` grants the ability to write log entries to Cloud Logging. Together they provide exactly the permissions required — no more, no less — following the principle of least privilege.
* **Why A is incorrect:** The default Compute Engine service account is granted `roles/editor` on the project by default (if not changed). `roles/editor` is an extremely broad role granting read/write access to most Google Cloud services. This violates least privilege and is a common security misconfiguration.
* **Why C is incorrect:** `roles/monitoring.admin` and `roles/logging.admin` grant full administrative control over Cloud Monitoring and Cloud Logging respectively — including managing alerts, dashboards, and log sinks. These roles are far more permissive than needed for simply writing metrics and logs.
* **Why D is incorrect:** Cloud Monitoring and Cloud Logging do not support API key authentication. They require identity-based authentication via a service account. Additionally, not attaching any service account leaves the VM with the default service account behavior (which defaults to `roles/editor` if not overridden at creation time).

---

**Question 24**
* **Correct Answer:** A
* **Why A is correct:** `roles/viewer` is a basic role that grants read-only access to all resources across most Google Cloud services in a project, including viewing resource configurations, metadata, and state. Importantly, `roles/viewer` at the project level *does* include the ability to read Cloud Storage object data (`storage.objects.get`). For straightforward read-only troubleshooting access, `roles/viewer` alone is sufficient.
* **Why B is incorrect:** While `roles/viewer` and `roles/storage.objectViewer` together would work, adding `roles/storage.objectViewer` is redundant because `roles/viewer` at the project level already includes Cloud Storage object read permissions. This answer is technically functional but not the most concise correct answer compared to A.
* **Why C is incorrect:** `roles/browser` grants read access to browse the project's resource hierarchy (projects, folders) but does NOT grant access to view resource data within the project. It is too limited for the described troubleshooting use case.
* **Why D is incorrect:** `roles/storage.objectAdmin` grants full control over Cloud Storage objects — including creating, deleting, and overwriting objects. This is far more than read-only access, violating the requirement that the team member cannot make changes.

---

**Question 25**
* **Correct Answer:** A
* **Why A is correct:** Admin Activity Audit Logs are enabled by default for all Google Cloud services, are immutable, and cannot be disabled — no configuration is needed. Data Access Audit Logs (DATA_READ, DATA_WRITE, ADMIN_READ subtypes) are disabled by default for most services and must be explicitly enabled per service in IAM & Admin → Audit Logs. Exporting to a Cloud Storage bucket via a log sink with a bucket-level retention lock ensures 2-year retention of both log types.
* **Why B is incorrect:** Admin Activity Logs do not need to be enabled in Cloud Monitoring — they are managed by Cloud Logging and are always on. The Ops Agent collects application and system metrics/logs from VMs, but it is not the mechanism for enabling Cloud Audit Logs.
* **Why C is incorrect:** This is the reverse of the truth. Admin Activity Audit Logs are enabled by default for all services. Data Access Audit Logs are disabled by default and must be manually enabled per service.
* **Why D is incorrect:** Creating log-based metrics for admin actions does not preserve the original log entries for compliance — it only tracks metric counts. Exporting to BigQuery via Cloud Scheduler is an unnecessarily complex and unreliable approach compared to a direct Cloud Logging sink, and Cloud Scheduler-based exports would have gaps between runs.

---

*End of Practice Exam 02*

---

## Domain Summary

| Domain | Questions | Count |
|---|---|---|
| Domain 1: Setting up a cloud solution environment | 1, 2, 3, 4, 5 | 5 |
| Domain 2: Planning and configuring a cloud solution | 6, 7, 8, 9, 10 | 5 |
| Domain 3: Deploying and implementing a cloud solution | 11, 12, 13, 14, 15, 16, 17 | 7 |
| Domain 4: Ensuring successful operation | 18, 19, 20, 21, 22 | 5 |
| Domain 5: Configuring access and security | 23, 24, 25 | 3 |

**CLI/Command Questions:** 2, 5, 11, 12, 13, 15, 16 — 7 questions (28% of exam; ≥40% of operational questions require identifying the exact command and flags).

**Difficulty Distribution:**
- Easy (25%): Q6, Q8, Q16, Q17, Q19, Q22
- Medium (50%): Q2, Q3, Q5, Q7, Q9, Q11, Q12, Q13, Q14, Q18, Q23
- Hard (25%): Q1, Q4, Q10, Q15, Q20, Q21, Q24, Q25