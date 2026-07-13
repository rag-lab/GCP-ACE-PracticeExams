# Google Cloud Associate Cloud Engineer
# Practice Exam 01
❌ Error
---

**Total Questions:** 20  
**Time Allowed:** 40 minutes (suggested)  
**Format:** Multiple choice, single correct answer  
**Domains Covered:** All four ACE exam domains  

---

## Domain Weightings (this exam)

| Domain | Weight | Questions |
|--------|--------|-----------|
| 1 – Setting up a cloud solution environment | ~20% | 4 |
| 2 – Planning and implementing a cloud solution | ~30% | 6 |
| 3 – Ensuring the successful operation of a cloud solution | ~30% | 6 |
| 4 – Configuring access and security | ~20% | 4 |

---

## Questions

---

### Question 1
*(Difficulty: Easy | Domain 1 – Setting up a cloud solution environment)*

Your organization is adopting Google Cloud and needs to create a resource hierarchy that reflects the company's department structure. The finance department must be isolated so that its resources are never shared with or visible to other departments. Which resource hierarchy structure best supports this requirement?

A. Create a single project for the entire organization and use labels to separate finance resources from other departments.

    B. Create an Organization node, then create separate Folders for each department (including Finance), and place department-specific projects inside their respective folders.

C. Create separate Google accounts for each department and use VPC Network Peering to connect them.

D. Create all projects under the Organization node without folders and rely on IAM policies on each project to enforce isolation.

---

### Question 2
*(Difficulty: Easy | Domain 1 – Setting up a cloud solution environment)*

A developer on your team reports that an API call to the Cloud Natural Language API is failing with a `403 PERMISSION_DENIED` error indicating the API is not enabled. What is the correct action to resolve this?

A. Grant the developer the `roles/serviceusage.serviceUsageAdmin` IAM role at the organization level.

    B. Navigate to **APIs & Services > Library** in the Google Cloud console and enable the Cloud Natural Language API for the relevant project.

C. Create a new service account and assign it the `roles/editor` role so the API can be accessed.

D. Submit a support ticket to Google to have the API enabled on the account.

---

### Question 3
*(Difficulty: Medium | Domain 1 – Setting up a cloud solution environment)*

Your company has 500 employees managed in an existing Microsoft Active Directory. You need to allow these employees to use their existing corporate credentials to authenticate to Google Cloud without manually creating Cloud Identity accounts for each user. What should you configure?

A. Create a Cloud Identity account for each user manually, then configure SAML federation to sync passwords.

    B. Configure Workforce Identity Federation to connect your external identity provider (IdP) to Google Cloud, allowing users to authenticate using existing corporate credentials.

C. Use Google Cloud Directory Sync (GCDS) to export Google Cloud credentials into Active Directory.

D. Create a service account for each department and distribute the key files to employees.

---

### Question 4
*(Difficulty: Medium | Domain 1 – Setting up a cloud solution environment)*

Your team needs to ensure that no Compute Engine VM instances in your organization can have external IP addresses assigned, regardless of the project or individual developer actions. What is the most effective way to enforce this?

A. Train all developers and rely on code review processes to catch any VMs with external IPs before deployment.

B. Set a VPC firewall rule in every project to block all ingress traffic from the internet.

    C. Create an Organization Policy using the `compute.vmExternalIpAccess` constraint and set it to `Deny All` at the Organization node.

D. Use a Cloud Monitoring alert that notifies you when a VM is created with an external IP, and then delete the VM manually.

---

### Question 5
*(Difficulty: Easy | Domain 2 – Planning and implementing a cloud solution)*

A startup needs to deploy a stateless REST API that only receives occasional traffic, sometimes with no requests for hours. The team wants to minimize operational overhead and pay only when the API is actively handling requests. Which compute option is most appropriate?

A. A Compute Engine VM instance with a startup script to launch the API server.

B. A Google Kubernetes Engine (GKE) Autopilot cluster with a Deployment and a Service of type LoadBalancer.

    C. Cloud Run, deploying the API as a container image with automatic scaling to zero.

D. A Managed Instance Group (MIG) with autoscaling configured to scale down to a minimum of 1 instance.

---

### Question 6
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

You are architecting a globally distributed web application that requires a relational database with strong consistency, horizontal scaling, and the ability to survive a regional outage without data loss. Which Google Cloud database service best meets these requirements?

A. Cloud SQL with a read replica in a second region.

    B. Cloud Spanner with a multi-region instance configuration.

C. Firestore in Datastore mode with multi-region replication.

D. BigQuery with a multi-region dataset.

---

### Question 7
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

Your application running on Compute Engine needs to store user-uploaded images that must be accessible globally with low latency. You expect large volumes of uploads initially, but after 30 days, files are rarely accessed, and after 90 days, they are almost never accessed. You want to minimize storage costs while maintaining accessibility. What is the best approach?

A. Store all images in a Cloud Storage bucket with the Standard storage class and manually move old files to cheaper tiers.

    B. Store images in a Cloud Storage bucket with the Standard storage class and configure Object Lifecycle Management rules to transition objects to Nearline after 30 days and to Coldline after 90 days.

C. Store images in a Filestore instance and use a cron job to compress files older than 30 days.

D. Store images in a regional Persistent Disk attached to your Compute Engine instance and take daily snapshots.

---

### Question 8
*(Difficulty: Hard | Domain 2 – Planning and implementing a cloud solution)*

You need to deploy a multi-tier application where the web tier must communicate with the database tier. The database VMs must not be reachable from the internet or from any other VMs outside the web tier. You are designing the VPC firewall rules. Which configuration correctly enforces this isolation?

A. Create a deny-all ingress rule on the database VMs. Create an allow rule for the web tier's external IP addresses.

B. Place the database VMs in a separate subnet with no internet gateway. Rely on subnet isolation for security.

    C. Create a firewall rule allowing ingress to the database VMs on the required port, with the target set to the database VMs' service account and the source set to the web tier VMs' service account.

D. Use Cloud NAT on the database subnet to prevent inbound connections while allowing outbound connections.

---

### Question 9
*(Difficulty: Hard | Domain 2 – Planning and implementing a cloud solution)*

You are migrating an on-premises Hadoop workload to Google Cloud. The job runs nightly, processes 10 TB of data, and the results are stored in Cloud Storage. The cluster is only needed during the job execution window (approximately 3 hours). What is the most cost-effective architecture?

A. Provision a permanent Dataproc cluster sized for peak load and keep it running 24/7 to avoid startup latency.

B. Use Cloud Dataflow with a batch pipeline, storing intermediate results in Cloud Storage.

    C. Create an ephemeral Dataproc cluster at job start using a workflow template or startup script, run the job, store output to Cloud Storage, and delete the cluster upon completion.

D. Migrate the Hadoop cluster to Compute Engine VMs using Lift & Shift, keeping the same architecture as on-premises.

---

### Question 10
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

Your team manages infrastructure with Terraform. After upgrading a module, running `terraform plan` shows that a Cloud SQL instance will be destroyed and recreated, which would cause significant downtime. What should you do before applying the change to prevent accidental destruction?

    A. Add a `prevent_destroy = true` lifecycle rule to the Cloud SQL resource in the Terraform configuration.

B. Run `terraform destroy` first to clean up old resources, then `terraform apply`.

C. Manually delete the Cloud SQL instance from the Google Cloud console before running `terraform apply`.

D. Comment out the Cloud SQL resource block, run `terraform apply`, then uncomment it and run `terraform apply` again.

---

### Question 11
*(Difficulty: Easy | Domain 3 – Ensuring the successful operation of a cloud solution)*

A junior engineer accidentally deleted a Compute Engine VM. The VM had a boot disk that was set to **not** be auto-deleted. What is the fastest way to restore the workload to a running state?

A. Restore the VM from a Cloud Storage backup using `gsutil`.

    B. Create a new VM instance and attach the existing persistent disk as a boot disk.

C. Contact Google Cloud Support to undelete the VM instance.

D. Recreate the VM from scratch and redeploy the application using the CI/CD pipeline.

---

### Question 12
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

Your GKE application is experiencing increased traffic. You want Kubernetes to automatically add more Pod replicas when CPU utilization across existing Pods exceeds 70%. Which resource should you configure?

A. A Kubernetes `VerticalPodAutoscaler` (VPA) targeting the Deployment.

    B. A Kubernetes `HorizontalPodAutoscaler` (HPA) targeting the Deployment with a CPU utilization target of 70%.

C. Modify the GKE node pool to enable cluster autoscaling with a minimum of 1 and maximum of 10 nodes.

D. Add a `resources.limits.cpu` field to the Pod spec to cap CPU usage and trigger a scale event.

---

### Question 13
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

You have deployed a new version of a Cloud Run service and want to test it with 10% of live traffic before fully rolling it out, while keeping the current version serving 90% of traffic. How do you achieve this?

A. Deploy the new version as a separate Cloud Run service and use a Cloud Load Balancer to split traffic 90/10 between the two services.

    B. Use Cloud Run traffic splitting by tagging the new revision and configuring traffic to allocate 10% to the new revision and 90% to the current revision.

C. Deploy the new version alongside the old version in GKE and use an Istio virtual service to split traffic.

D. Use a Cloud CDN policy to route 10% of requests to a different backend.

---

### Question 14
*(Difficulty: Hard | Domain 3 – Ensuring the successful operation of a cloud solution)*

Your team receives an alert that a Cloud SQL instance is running out of disk space. The instance is configured with a 100 GB SSD disk. The application cannot have downtime. What is the best immediate action?

A. Take a snapshot of the disk, delete the instance, and recreate it with a larger disk size, then restore from snapshot.

    B. Enable automatic storage increase on the Cloud SQL instance from the console or via `gcloud`, which expands storage online without downtime.

C. Export the Cloud SQL database to Cloud Storage, delete the instance, and import into a new larger instance.

D. Connect to the instance and delete old log files to free up space temporarily.

---

### Question 15
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

You need to identify why a Compute Engine VM is showing high memory usage. You check Cloud Monitoring but notice no memory metrics are available for this instance. What is the most likely reason, and how do you fix it?

A. Memory metrics require a paid Cloud Monitoring subscription. Upgrade to a premium tier.

    B. The VM does not have the Ops Agent installed. Install the Ops Agent on the VM to enable memory, disk, and process metrics collection.

C. Memory metrics are only available for GKE nodes, not standalone VMs.

D. The Cloud Monitoring API is not enabled in the project. Enable it in the APIs & Services console.

---

### Question 16
*(Difficulty: Hard | Domain 3 – Ensuring the successful operation of a cloud solution)*

You are troubleshooting latency issues in a microservices application deployed on GKE. You need to trace a specific request as it flows through multiple services to identify where the bottleneck occurs. Which Google Cloud tool is most appropriate for this use case?

A. Cloud Logging — filter logs by request ID across all services.

B. Cloud Monitoring — create a dashboard with latency metrics per service.

    C. Cloud Trace — view distributed traces to see end-to-end latency and identify slow service calls.

D. Cloud Profiler — analyze CPU and memory usage of individual service instances.

---

### Question 17
*(Difficulty: Easy | Domain 4 – Configuring access and security)*

You need to grant a team member the ability to view all resources in a project but not make any changes. Which IAM role should you assign?

A. `roles/editor`

B. `roles/owner`

    C. `roles/viewer`

D. `roles/browser`

---

### Question 18
*(Difficulty: Medium | Domain 4 – Configuring access and security)*

A Compute Engine VM needs to read objects from a Cloud Storage bucket in the same project. Following the principle of least privilege, what is the best approach?

A. Assign the `roles/storage.objectAdmin` role to the Compute Engine default service account at the project level.

    B. Create a dedicated service account, grant it the `roles/storage.objectViewer` role on the specific bucket, and attach the service account to the VM.

C. Generate a service account key file, copy it to the VM, and use it in the application code to authenticate.

D. Make the Cloud Storage bucket publicly accessible so the VM can read it without authentication.

---

### Question 19
*(Difficulty: Medium | Domain 4 – Configuring access and security)*

Your security team requires that all API calls to sensitive Google Cloud services be logged, including data read operations in Cloud Storage and BigQuery. Data access audit logs are currently not enabled. What must you configure?

A. Enable VPC Flow Logs on the relevant subnets to capture all network-level API traffic.

    B. In the IAM & Admin > Audit Logs section, enable `DATA_READ` and `DATA_WRITE` log types for the relevant services (e.g., Cloud Storage, BigQuery).

C. Install a third-party SIEM agent on all Compute Engine VMs to intercept API calls.

D. Enable Cloud Trace on the services to record all API request metadata.

---

### Question 20
*(Difficulty: Hard | Domain 4 – Configuring access and security)*

A GKE application needs to access the Google Cloud Pub/Sub API. Your security team prohibits the use of exportable service account keys (JSON key files). What is the recommended, most secure approach to granting the GKE workload access to Pub/Sub?

A. Mount the service account's JSON key as a Kubernetes Secret and reference it as an environment variable in the Pod spec.

B. Assign the `roles/pubsub.publisher` role to the GKE node pool's service account so all Pods on those nodes inherit access.

    C. Configure Workload Identity Federation for GKE, link a Kubernetes service account to a Google service account with the `roles/pubsub.publisher` role, and annotate the Pod with the Kubernetes service account.

D. Use the default Compute Engine service account and grant it `roles/owner` to ensure all required APIs are accessible.

---

## Answer Key

---

### Question 1
**Correct Answer: B**

**Why B is correct:**
The Google Cloud resource hierarchy consists of the Organization node at the top, followed by Folders, and then Projects. Folders act as grouping mechanisms that can reflect a company's departmental or team structure. Placing each department in its own folder allows IAM policies, Organization Policies, and billing configurations to be applied at the folder level, ensuring strict isolation between departments. Finance resources placed in a Finance folder will be governed by policies that don't affect other folders.

**Why A is incorrect:**
Labels are metadata tags used for cost attribution and filtering — they do not enforce security or access boundaries. A user with access to the project could still see or modify resources belonging to any department regardless of their labels.

**Why C is incorrect:**
Creating separate Google accounts introduces unmanageable identity fragmentation and is not how Google Cloud is designed to be used at the enterprise level. VPC Network Peering connects networks but does not provide organizational or IAM isolation.

**Why D is incorrect:**
While IAM policies on individual projects can restrict access, this approach requires manually configuring every project and is error-prone at scale. Folders allow inherited policy application and provide a structural boundary that is far more maintainable and auditable.

---

### Question 2
**Correct Answer: B**

**Why B is correct:**
Google Cloud APIs must be explicitly enabled per project before they can be used. The API library in the console (or the `gcloud services enable` command) is the standard method to enable an API. The `403 PERMISSION_DENIED` with an "API not enabled" message is a definitive indicator that the API needs to be enabled in the project, not that the user lacks IAM permissions.

**Why A is incorrect:**
Granting IAM roles at the organization level is a much broader action than necessary and does not address the root cause. The error is about the API being disabled in the project, not about the user's IAM permissions to call the API.

**Why C is incorrect:**
Creating a service account with `roles/editor` would not enable the API. A service account is an identity, and enabling APIs is a project-level configuration action separate from identity and permissions.

**Why D is incorrect:**
Enabling APIs is a self-service action in the Google Cloud console or via the CLI. Google Support tickets are not required or appropriate for this routine administrative task.

---

### Question 3
**Correct Answer: B**

**Why B is correct:**
Workforce Identity Federation allows organizations to use their existing external identity provider (such as Microsoft Active Directory via ADFS or Azure AD, or any SAML/OIDC-compliant IdP) to authenticate users to Google Cloud without creating Cloud Identity accounts for each user. This is the modern, scalable approach for enterprise identity federation.

**Why A is incorrect:**
Manually creating Cloud Identity accounts for 500 users defeats the purpose and introduces a dual-identity management burden. SAML federation alone to sync passwords is also architecturally incorrect — the flow involves tokens, not password syncing.

**Why C is incorrect:**
Google Cloud Directory Sync (GCDS) works in the opposite direction — it syncs from Google Workspace/Cloud Identity *into* other directories, or it syncs users *to* Google Workspace from an LDAP source. It also still requires Cloud Identity accounts and does not eliminate the need for them.

**Why D is incorrect:**
Service accounts are non-human identities for applications and services, not for individual user authentication. Distributing service account key files to employees is a serious security anti-pattern.

---

### Question 4
**Correct Answer: C**

**Why C is correct:**
Organization Policies provide guardrails that are enforced at the organization, folder, or project level and cannot be overridden by individual project owners or developers. The `constraints/compute.vmExternalIpAccess` constraint, when set to `Deny All` at the Organization node, ensures no VM in any project in the organization can be assigned an external IP address, regardless of who creates the VM.

**Why A is incorrect:**
Relying on human processes like training and code review is not a reliable enforcement mechanism. A single mistake or malicious action could result in a VM being exposed externally.

**Why B is incorrect:**
A firewall rule blocking internet ingress does not prevent a VM from *having* an external IP address — it only blocks traffic. The VM would still have a public IP visible to the outside world, and outbound connections from the VM could still reach the internet.

**Why D is incorrect:**
A reactive monitoring alert followed by manual remediation is not a preventative control. There is a window of time between VM creation and alert-triggered deletion during which the VM is exposed. Organization Policies are preventative and immediate.

---

### Question 5
**Correct Answer: C**

**Why C is correct:**
Cloud Run is a fully managed serverless compute platform that automatically scales containers up and down, including scaling to zero when there is no traffic. You pay only for CPU and memory consumed during request processing. This makes it ideal for stateless APIs with intermittent or unpredictable traffic patterns.

**Why A is incorrect:**
A Compute Engine VM runs continuously regardless of traffic, incurring costs even during idle periods. It also requires operational overhead for OS management, patching, and scaling configuration.

**Why B is incorrect:**
GKE Autopilot is a managed Kubernetes environment that reduces node management overhead but does not scale to zero by default. There is always at least one active node consuming compute costs, making it more expensive than Cloud Run for very low or zero-traffic periods.

**Why D is incorrect:**
A Managed Instance Group with a minimum of 1 instance means at least one VM is always running, incurring costs even when there is no traffic. This does not meet the "pay only when handling requests" requirement.

---

### Question 6
**Correct Answer: B**

**Why B is correct:**
Cloud Spanner is Google's globally distributed, horizontally scalable relational database service that provides strong consistency (external consistency), SQL support, and multi-region configurations. A multi-region Spanner instance replicates data synchronously across multiple regions, providing zero data loss (RPO=0) and automatic failover in the event of a regional outage (high RTO).

**Why A is incorrect:**
Cloud SQL read replicas are asynchronous and do not provide zero RPO. If the primary region fails before a replication flush occurs, some data can be lost. Cloud SQL also does not support horizontal write scaling across regions. Manual failover may also be required, increasing RTO.

**Why C is incorrect:**
Firestore supports multi-region replication with strong consistency for its operations, but it is a NoSQL document database, not a relational database with SQL support and transactional joins at scale. It does not fit "relational database" requirements.

**Why D is incorrect:**
BigQuery is a data warehouse optimized for analytical (OLAP) workloads — large-scale batch queries and reporting. It is not designed for transactional (OLTP) workloads requiring low-latency reads/writes by application users.

---

### Question 7
**Correct Answer: B**

**Why B is correct:**
Cloud Storage Object Lifecycle Management allows you to define rules that automatically transition objects to cheaper storage classes or delete them based on age or other conditions. Standard → Nearline after 30 days and Nearline → Coldline after 90 days is the textbook pattern for this access profile. This is fully automated, requires no manual intervention, and minimizes costs while keeping objects accessible at all times.

**Why A is incorrect:**
Storing all objects permanently in Standard class is the most expensive option. Manual migration is operationally burdensome, error-prone, and does not scale to high object volumes.

**Why C is incorrect:**
Filestore is a managed NFS file system designed for applications that need a file system interface. It is not optimized for object storage or global accessibility, and using cron jobs for compression is a fragile, manual solution that still doesn't reduce storage class costs.

**Why D is incorrect:**
Persistent Disks are block storage attached to specific VMs and are not designed for globally accessible file storage. Snapshots add cost and complexity and are not a substitute for object lifecycle management.

---

### Question 8
**Correct Answer: C**

**Why C is correct:**
Using service accounts as firewall rule sources and targets is a powerful and dynamic approach. By tagging web-tier VMs with one service account and database VMs with another, you can create a firewall rule that allows ingress to the database service account from the web-tier service account. This rule automatically applies to any new VM that uses the appropriate service account, making the configuration robust and scalable. It avoids relying on IP address ranges, which can change.

**Why A is incorrect:**
Using the web tier's *external* IP addresses as the firewall source is incorrect because web-tier VMs typically use internal IPs to communicate with the database tier. External IPs are not involved in internal VPC communication. Additionally, external IPs can change, making this brittle.

**Why B is incorrect:**
Subnets in a VPC are not isolated from each other by default — VMs in different subnets in the same VPC can communicate freely unless firewall rules explicitly block traffic. Subnet isolation alone does not provide security boundaries.

**Why D is incorrect:**
Cloud NAT provides outbound internet access for VMs without public IPs. It only handles outbound (egress) connections — it does not block or filter inbound traffic between VMs within the VPC.

---

### Question 9
**Correct Answer: C**

**Why C is correct:**
Ephemeral Dataproc clusters are the recommended pattern for batch workloads. Dataproc clusters can be created in 90 seconds and can read/write data directly from/to Cloud Storage (using the `gs://` URI), eliminating the need for HDFS. Creating the cluster only for the ~3-hour processing window and then deleting it means you pay only for compute during job execution, which is dramatically more cost-effective than a 24/7 cluster.

**Why A is incorrect:**
A permanent 24/7 cluster is extremely wasteful when the workload only runs for 3 hours per day. You would be paying for ~21 hours of idle compute every day. This is the most expensive option.

**Why B is incorrect:**
Cloud Dataflow (Apache Beam) is an excellent choice for streaming and batch ETL pipelines but requires rewriting the Hadoop MapReduce job in the Beam programming model. The question implies a Hadoop lift-and-shift migration where rewriting is not specified. Dataproc supports Hadoop natively with no code changes.

**Why D is incorrect:**
Lift & Shift to Compute Engine VMs means running a Hadoop cluster on self-managed VMs, which carries higher operational overhead than Dataproc (node management, Hadoop version upgrades, monitoring). It also does not address the cost concern of running the cluster 24/7.

---

### Question 10
**Correct Answer: A**

**Why A is correct:**
The `lifecycle` block in Terraform with `prevent_destroy = true` will cause Terraform to reject any plan that would destroy the resource, throwing an error before any destructive action is taken. This is the correct safety mechanism to prevent accidental deletion of critical stateful resources like Cloud SQL instances.

**Why B is incorrect:**
Running `terraform destroy` first would deliberately destroy all resources in the state, causing significant additional downtime and data loss. This is the opposite of what you want.

**Why C is incorrect:**
Manually deleting the resource from the console would put Terraform's state out of sync with real infrastructure, causing further issues. This action also directly causes the downtime you are trying to avoid.

**Why D is incorrect:**
Commenting out a resource block in Terraform and applying will cause Terraform to destroy that resource (since it is no longer declared). This would result in the very downtime you are trying to prevent.

---

### Question 11
**Correct Answer: B**

**Why B is correct:**
When a VM is deleted but its boot disk was configured with `auto-delete = false` (which must have been the case since the disk survived), the persistent disk remains in the project. You can create a new VM instance and during the "Boot disk" configuration step, select the existing persistent disk rather than creating a new one. The new VM will boot from the existing disk, restoring the workload to the previous state quickly.

**Why A is incorrect:**
This scenario does not mention that any backup was stored in Cloud Storage. Cloud Storage is not a VM backup solution by default. This option would require Backup and DR or a custom export process to have been set up beforehand.

**Why C is incorrect:**
Google Cloud does not offer a VM "undelete" function through Support or any other mechanism. Once a VM instance is deleted, the instance metadata is permanently gone. Only the persistent disk survives if `auto-delete` was set to false.

**Why D is incorrect:**
Recreating from scratch and redeploying via CI/CD is a valid strategy but is significantly slower than simply attaching the surviving persistent disk to a new VM. It should be used as a fallback if the disk were also deleted.

---

### Question 12
**Correct Answer: B**

**Why B is correct:**
A `HorizontalPodAutoscaler` (HPA) scales the number of Pod replicas in a Deployment based on observed metrics such as CPU utilization, memory utilization, or custom metrics. Setting the CPU utilization target to 70% means HPA will add or remove replicas to keep the average CPU utilization across all Pods at approximately 70%.

**Why A is incorrect:**
A `VerticalPodAutoscaler` (VPA) adjusts the CPU and memory *resource requests and limits* for individual Pod containers — it scales the *size* of existing Pods, not the *number* of Pods. It is the correct tool for right-sizing resources, not for handling increased traffic by adding replicas.

**Why C is incorrect:**
GKE Cluster Autoscaler scales the number of *nodes* in the cluster, not the number of Pods. It works in conjunction with HPA — when HPA needs to schedule new Pods but no nodes have available resources, the Cluster Autoscaler adds nodes. Configuring only the Cluster Autoscaler does not automatically add new Pods when CPU is high.

**Why D is incorrect:**
Adding `resources.limits.cpu` caps how much CPU a Pod can use but does not trigger any scaling event. If the Pod hits the CPU limit, it will be CPU-throttled, which may actually make the performance problem worse.

---

### Question 13
**Correct Answer: B**

**Why B is correct:**
Cloud Run natively supports traffic splitting between revisions. You can deploy a new revision and assign it a specific percentage of traffic (e.g., 10%), while the previous revision continues to serve the remaining traffic (e.g., 90%). This is configured in the Cloud Run service settings and requires no additional infrastructure. Tagging the revision with a named tag also allows you to test it directly via a unique URL.

**Why A is incorrect:**
Deploying a separate Cloud Run service and using a Cloud Load Balancer to split traffic between two services is a valid pattern in some advanced scenarios, but it introduces unnecessary operational complexity when Cloud Run's built-in traffic splitting feature already provides this capability natively.

**Why C is incorrect:**
While Istio can perform traffic splitting, GKE and Istio are not mentioned as the deployment target in this scenario. Cloud Run is the deployment target, and using GKE/Istio would require migrating the workload and introducing significant additional infrastructure complexity.

**Why D is incorrect:**
Cloud CDN is a content delivery network that caches content at edge locations. It is not designed to route a percentage of traffic to different backend service versions. Its primary purpose is latency reduction and cache management, not canary deployments.

---

### Question 14
**Correct Answer: B**

**Why B is correct:**
Cloud SQL supports automatic storage increase, which can be enabled at any time. When enabled (or triggered from the console), Cloud SQL will increase the disk size of the instance online without requiring a restart or causing downtime. This is the fastest and safest immediate action when a Cloud SQL instance is running low on disk space.

**Why A is incorrect:**
Taking a snapshot and recreating the instance requires the instance to be stopped and restarted, causing downtime. The question explicitly states the application cannot have downtime, so this option violates the constraint.

**Why C is incorrect:**
Exporting to Cloud Storage and importing to a new instance is a valid data migration technique but involves significant downtime. The export and import process for a large database can take minutes to hours, making this completely unacceptable when downtime is not allowed.

**Why D is incorrect:**
Connecting to a Cloud SQL instance to delete files directly is not possible in the standard managed Cloud SQL service — you do not have operating system-level access to the underlying VM. Even if it were possible, this would be a temporary fix and would not address the root cause. Transaction logs deleted manually may also corrupt the database.

---

### Question 15
**Correct Answer: B**

**Why B is correct:**
Cloud Monitoring does not collect memory, disk, or process metrics from Compute Engine VMs by default. The Ops Agent (the modern replacement for the legacy Stackdriver agent) must be installed on the VM to collect these operating system-level metrics. Once installed and running, the Ops Agent sends memory utilization, disk I/O, and other system metrics to Cloud Monitoring automatically.

**Why A is incorrect:**
Cloud Monitoring is included in the Google Cloud free tier with no premium subscription required for standard metrics. While some advanced features have costs, memory metrics from the Ops Agent are not behind a paywall.

**Why C is incorrect:**
GKE node-level metrics (CPU, memory) are available for nodes in a GKE cluster because GKE manages the Ops Agent installation. For standalone Compute Engine VMs, however, the Ops Agent must be installed manually. Memory metrics are available for both GKE nodes and standalone VMs, provided the agent is installed.

**Why D is incorrect:**
The Cloud Monitoring API being disabled would prevent all monitoring functions from working in the project, including CPU metrics. Since the question states that other metrics are available but memory is absent, the API is clearly enabled. The missing Ops Agent is the specific cause of missing memory metrics.

---

### Question 16
**Correct Answer: C**

**Why C is correct:**
Cloud Trace is Google Cloud's distributed tracing system. It captures latency data as requests propagate through different services and components of a distributed application. By viewing a trace, you can see the total end-to-end time for a request, the time spent in each individual service call, and which specific service is introducing the most latency — directly identifying the bottleneck.

**Why A is incorrect:**
Cloud Logging is excellent for viewing log messages and events, but correlating logs across many services for a single request trace requires careful log correlation by request ID. Even with this correlation, logs do not natively show timing spans between services — you would see events but not a visual timeline of latency breakdown. Cloud Trace provides a superior, purpose-built view for this.

**Why B is incorrect:**
Cloud Monitoring dashboards with latency metrics show aggregate statistics (average, P99 latency) per service, which helps identify *which services are generally slow* but does not allow you to trace a *specific request* through the system or see the breakdown of latency for that request across service calls.

**Why D is incorrect:**
Cloud Profiler continuously analyzes the CPU time and memory of running applications to identify resource-intensive code paths. It is useful for optimizing application code performance, but it does not trace individual requests across service boundaries or show inter-service communication latency.

---

### Question 17
**Correct Answer: C**

**Why C is correct:**
The `roles/viewer` role is a basic IAM role that grants read-only access to all resources in a project. It allows the holder to view (get and list) resources but not create, modify, or delete them. This is the appropriate role for a team member who only needs visibility into project resources.

**Why A is incorrect:**
`roles/editor` grants read and write access to most resources in a project, including the ability to create, modify, and delete resources. This violates the principle of least privilege for a user who only needs to view resources.

**Why B is incorrect:**
`roles/owner` grants full control over all resources in the project, including the ability to manage IAM policies and billing. This is far more permissive than required and poses a significant security risk.

**Why D is incorrect:**
`roles/browser` grants only the ability to *browse* the resource hierarchy, including projects, folders, and organizations. It does not grant the ability to view resource configurations (e.g., VM configurations, storage contents, network topology). It is more limited than `roles/viewer`.

---

### Question 18
**Correct Answer: B**

**Why B is correct:**
The principle of least privilege requires granting only the permissions necessary for a task. `roles/storage.objectViewer` on the specific bucket allows the service account to list and download objects from that bucket only — no broader project-level or write permissions are granted. Attaching a dedicated service account to the VM (rather than using the default service account) further limits the blast radius if the VM is compromised. The VM uses Application Default Credentials (ADC) to authenticate as the service account automatically.

**Why A is incorrect:**
`roles/storage.objectAdmin` grants read, write, and delete permissions on objects. The VM only needs to *read* objects, so granting Admin is a violation of least privilege. Assigning it at the project level means the service account has this permission on *every* bucket in the project, not just the target bucket.

**Why C is incorrect:**
Downloading a service account JSON key file and placing it on a VM is a security anti-pattern. Key files can be exfiltrated if the VM is compromised. Google recommends using attached service accounts with Application Default Credentials instead of key files wherever possible.

**Why D is incorrect:**
Making a Cloud Storage bucket publicly accessible exposes its contents to the entire internet, not just the VM. This is a serious security vulnerability and is never acceptable for data that should be restricted.

---

### Question 19
**Correct Answer: B**

**Why B is correct:**
Google Cloud generates three types of audit logs: Admin Activity logs (always on), Data Access logs, and System Event logs. Data Access audit logs — which include `DATA_READ` and `DATA_WRITE` operations — are disabled by default because they can generate high volumes of log data. They must be explicitly enabled per service in the **IAM & Admin > Audit Logs** section of the console (or via the `gcloud` CLI / Terraform). This is the correct and direct way to enable visibility into read and write operations on services like Cloud Storage and BigQuery.

**Why A is incorrect:**
VPC Flow Logs capture network-level IP traffic flowing to and from VM network interfaces. They record information about TCP/UDP connections but do not capture application-level API call details, request contents, or the identity of the caller making a Cloud Storage or BigQuery API call.

**Why C is incorrect:**
Installing third-party SIEM agents on Compute Engine VMs captures only traffic that passes through those specific VMs. API calls to managed services like Cloud Storage and BigQuery go directly to Google's APIs and are not routed through customer VMs, so this approach would miss the API calls entirely.

**Why D is incorrect:**
Cloud Trace captures latency information about API requests for performance analysis. It records timing data about requests but is not a security auditing tool and does not log the identity, action, or resource details needed for security compliance audit logs.

---

### Question 20
**Correct Answer: C**

**Why C is correct:**
Workload Identity Federation for GKE (also called Workload Identity) is the recommended and most secure way to grant GKE Pods access to Google Cloud APIs without using service account key files. It works by linking a Kubernetes Service Account (KSA) to a Google Service Account (GSA). Pods annotated with the KSA automatically receive short-lived, automatically-rotated credentials to authenticate as the GSA. No JSON key files are ever created or stored. This fully eliminates the risk associated with exportable key management.

**Why A is incorrect:**
Mounting a JSON key file as a Kubernetes Secret still involves creating an exportable key, which the security team has explicitly prohibited. Kubernetes Secrets, while base64-encoded, are not encrypted by default in etcd and can be extracted by anyone with access to the cluster or namespace.

**Why B is incorrect:**
Assigning a role to the node pool's service account means *every Pod running on that node pool* inherits that permission, regardless of whether the Pod needs it. This violates the principle of least privilege — a compromise of any Pod on the node could be used to access Pub/Sub.

**Why D is incorrect:**
Granting `roles/owner` to the default Compute Engine service account is a massive security risk. It violates the principle of least privilege by granting full control over all project resources. The question asks for the *most secure* approach, and this is the least secure option listed. Additionally, the default service account is shared across all VMs using it, so any compromise has wide impact.

---

*End of Practice Exam 01*

---

**Score Guide:**
- 18–20 correct: Exam Ready
- 15–17 correct: Nearly Ready — review missed domains
- 12–14 correct: Needs More Study — focus on weak domains
- Below 12: Significant Review Required
