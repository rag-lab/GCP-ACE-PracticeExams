# Google Cloud Associate Cloud Engineer
# Practice Exam 10

---

**Total Questions:** 20  
**Time Limit (suggested):** 40 minutes  
**Passing Score (suggested):** 70% (14/20)  
**Exam Guide Version:** June 30, 2025 (063026)

---

> **Domain Coverage:**
> - Section 1 – Setting up a cloud solution environment (~20%): Questions 1–4
> - Section 2 – Planning and implementing a cloud solution (~30%): Questions 5–10
> - Section 3 – Ensuring the successful operation of a cloud solution (~30%): Questions 11–16
> - Section 4 – Configuring access and security (~20%): Questions 17–20

---

## Instructions

Select the **single best answer** for each question. Only one answer is correct per question unless otherwise noted.

---

## Section 1: Setting up a Cloud Solution Environment

---

### Question 1
*[Easy]*

A new engineer joins your team and needs read-only access to view all resources in a single Google Cloud project without the ability to make any changes. Which predefined IAM role should you grant at the project level?

A. `roles/editor`  
B. `roles/viewer`  
C. `roles/browser`  
D. `roles/iam.securityReviewer`  

---

### Question 2
*[Medium]*

Your company uses Google Cloud and has multiple teams, each with their own projects. The finance team is concerned about unexpected cost spikes. You need to ensure the finance team is automatically notified when their combined monthly spend across all their projects reaches 80% and 100% of a $10,000 budget. Which service should you configure?

A. Cloud Monitoring alerting policies with a billing metric  
B. Billing budgets and alerts in the Cloud Billing console, scoped to the finance folder  
C. An organization policy that blocks resource creation once a spending threshold is reached  
D. Cloud Scheduler jobs that run a billing export query in BigQuery and send notifications via Pub/Sub  

---

### Question 3
*[Medium]*

Your organization is migrating to Google Cloud. The security policy requires that all Google Cloud APIs be accessible only from your on-premises corporate network's IP range (`203.0.113.0/24`), not from the public internet. Which Google Cloud feature enforces this at the API level?

A. VPC firewall rules with ingress rules limiting source IP ranges  
B. Cloud Armor security policies attached to a global load balancer  
C. VPC Service Controls with an access policy that restricts API access based on IP address using an Access Level  
D. Private Google Access enabled on the relevant subnets  

---

### Question 4
*[Hard]*

A company has three separate Google Cloud organizations: one for development, one for staging, and one for production. Each has its own billing account. A central cloud operations team needs to manage resources across all three organizations from a single tooling layer without switching accounts. What is the most scalable and secure approach?

A. Create a single "super admin" Google account with `roles/owner` in all three organizations and share the credentials with the ops team  
B. Use Application Default Credentials (ADC) by running `gcloud auth login` on a shared VM that has access to all three organizations  
C. In each organization, grant the ops team's Google Group appropriate IAM roles at the organization level; use `gcloud config configurations` to switch between organization contexts in tooling  
D. Merge all three organizations into a single organization with three top-level folders (dev, staging, prod) and a single billing account  

---

## Section 2: Planning and Implementing a Cloud Solution

---

### Question 5
*[Easy]*

A retail company needs to run a batch job that processes daily sales data every night at 2:00 AM. The job takes approximately 45 minutes, uses a Docker container, and does not require any persistent state after completion. Which Google Cloud service is the most cost-effective and operationally simple choice?

A. A Compute Engine instance running 24/7 with a cron job  
B. Cloud Run Jobs triggered by Cloud Scheduler  
C. A GKE Deployment with a CronJob resource  
D. Dataproc cluster running continuously with a scheduled Spark job  

---

### Question 6
*[Medium]*

Your application stores user session data that must be accessible with sub-millisecond latency, is frequently read and written, and does not require complex querying or persistence beyond the session duration (typically 30 minutes). Which Google Cloud storage solution is most appropriate?

A. Cloud Spanner  
B. Firestore in Native mode  
C. Memorystore for Redis  
D. Cloud Bigtable  

---

### Question 7
*[Medium]*

A company is building a new application on GKE and wants to ensure that if a node fails, the application's Pods are rescheduled onto healthy nodes automatically, and that at least 2 replicas of the application are always running. Which Kubernetes resource configuration achieves this?

A. Deploy a DaemonSet with `replicas: 2` and enable node auto-repair on the GKE cluster  
B. Deploy a Deployment with `replicas: 3` and a PodDisruptionBudget with `minAvailable: 2`  
C. Deploy a StatefulSet with `replicas: 2` and configure liveness probes  
D. Deploy a Deployment with `replicas: 1` and enable Cluster Autoscaler to add nodes on demand  

---

### Question 8
*[Hard]*

Your team is deploying a latency-sensitive application that makes millions of small requests per second to a Cloud Storage bucket in `us-central1`. After load testing, you observe that a small percentage of requests experience significantly higher latency (tail latency). What is the most effective technique to reduce this tail latency while keeping costs reasonable?

A. Enable multi-regional redundancy on the Cloud Storage bucket  
B. Switch to a Nearline storage class to reduce retrieval costs and latency  
C. Use "request hedging" (sending the same request to multiple replicas and using the first response) by fronting Cloud Storage with a group of Cloud Run instances acting as a caching proxy  
D. Enable object versioning on the bucket to reduce write contention  

---

### Question 9
*[Medium]*

A startup wants to deploy a globally available REST API with automatic scaling, authentication management, logging, and rate limiting—without managing any server infrastructure. The API backend logic runs in Cloud Run. Which additional Google Cloud service should they place in front of Cloud Run to provide these API management features?

A. Cloud Load Balancing with a URL map  
B. Cloud Endpoints or API Gateway  
C. Cloud Armor  
D. Traffic Director  

---

### Question 10
*[Hard]*

You are architecting a real-time data pipeline. Sensors publish millions of events per minute to a message broker. A streaming processing job must enrich each event with reference data and write results to a data warehouse for analytics and to Cloud Storage for archival. Which combination of Google Cloud services best fits this architecture?

A. Cloud Pub/Sub → Cloud Dataflow → BigQuery + Cloud Storage  
B. Cloud Pub/Sub → Cloud Functions → Cloud SQL + Cloud Storage  
C. Cloud Tasks → App Engine → BigQuery + Cloud Spanner  
D. Kafka on Compute Engine → Cloud Dataproc → BigQuery + Nearline Storage  

---

## Section 3: Ensuring the Successful Operation of a Cloud Solution

---

### Question 11
*[Easy]*

A Compute Engine VM is running out of disk space on its boot disk. The application on the VM requires no downtime. What is the correct procedure to expand the boot disk?

A. Take a snapshot of the disk, delete the VM, create a new VM with a larger boot disk from the snapshot  
B. Stop the VM, resize the disk in the Cloud Console or via `gcloud compute disks resize`, start the VM, then resize the filesystem inside the OS  
C. Resize the disk using `gcloud compute disks resize` while the VM is running, then resize the filesystem inside the running OS without stopping the VM  
D. Attach a second persistent disk, copy all data to it, then detach and delete the original disk  

---

### Question 12
*[Medium]*

You have deployed a new version of your application to App Engine Standard and are receiving reports of errors. You need to immediately route all traffic back to the previous known-good version with zero downtime. What is the fastest approach?

A. Delete the new version in App Engine and redeploy the previous version  
B. Use the `gcloud app versions migrate` command to shift 100% of traffic back to the previous version  
C. Update your `app.yaml` to reference the old version and redeploy using `gcloud app deploy`  
D. Restart the App Engine service from the Cloud Console  

---

### Question 13
*[Medium]*

Your team uses Cloud Build for CI/CD. After a recent deployment, the application started returning 500 errors. You need to identify which specific commit introduced the regression and verify the Docker image layers built at that point. Which combination of tools should you use?

A. Cloud Logging filtered on `resource.type="build"` → review build logs → use Artifact Registry to inspect image layers  
B. Cloud Trace → identify the failing span → correlate with the Git commit SHA in the trace metadata  
C. Cloud Profiler → identify increased memory usage → roll back the most recent profiling session  
D. Error Reporting → view the error group → navigate to the source repository directly from the error stack trace  

---

### Question 14
*[Hard]*

A Cloud SQL for MySQL instance is serving a production application. The RTO (Recovery Time Objective) is 1 hour and the RPO (Recovery Point Objective) is 5 minutes. The database is 500 GB. Which configuration satisfies both objectives?

A. Enable automated backups with a 1-day retention window; restore from backup when needed  
B. Enable a high-availability (HA) configuration with a standby instance in the same region, enable binary logging, and configure automated backups every hour  
C. Enable a high-availability (HA) configuration with automatic failover and point-in-time recovery (PITR) enabled, with binary log retention sufficient to recover to any point within the last 7 days  
D. Create a manual snapshot every 5 minutes using a Cloud Scheduler job and store snapshots in Cloud Storage  

---

### Question 15
*[Medium]*

You manage a GKE cluster and notice that several Pods are in `CrashLoopBackOff` status. What is the most effective first step to diagnose the cause?

A. Delete the affected Pods so they are rescheduled onto different nodes  
B. Run `kubectl describe pod <pod-name>` to view events, then `kubectl logs <pod-name> --previous` to see the logs from the last crashed container  
C. Scale the Deployment to zero replicas and then back to the original count to force a clean restart  
D. SSH into the GKE node where the Pod is scheduled and inspect the container runtime logs  

---

### Question 16
*[Hard]*

Your organization runs workloads in `us-central1` only. A regional outage in `us-central1` causes your application to become unavailable. Leadership requires a disaster recovery plan with an RTO of under 4 hours and an RPO of under 1 hour, at minimal cost. Which DR strategy is most appropriate?

A. Active-active multi-region deployment with a global load balancer routing traffic to both `us-central1` and `us-east1` at all times  
B. Warm standby: replicate data continuously to `us-east1`, deploy infrastructure in `us-east1` at reduced capacity, and use Cloud DNS failover to redirect traffic during an outage  
C. Pilot light: store infrastructure-as-code in Cloud Source Repositories, take hourly Cloud Storage and database snapshots replicated to `us-east1`, and spin up the full environment from IaC during a disaster  
D. Backup and restore: take daily backups to a Coldline Cloud Storage bucket in `us-east1` and restore from backup when an outage occurs  

---

## Section 4: Configuring Access and Security

---

### Question 17
*[Easy]*

A Cloud Run service needs to call the Cloud Translation API. The service should authenticate automatically without any code changes or embedded credentials. What is the correct approach?

A. Download a service account JSON key, embed it in the container image, and set `GOOGLE_APPLICATION_CREDENTIALS`  
B. Assign a dedicated IAM service account with `roles/cloudtranslate.user` to the Cloud Run service revision; the service will use Application Default Credentials (ADC) automatically  
C. Grant `roles/cloudtranslate.user` to the `allUsers` principal on the Translation API  
D. Store the service account key in Secret Manager and fetch it at application startup  

---

### Question 18
*[Medium]*

Your company has acquired a startup. The startup's engineers have Google accounts under their own domain. For the next 90 days, they need read-only access to two specific BigQuery datasets in your organization while the migration is completed. Your organization policy prohibits adding external users directly to project-level IAM policies. Which approach complies with this policy while granting the necessary access?

A. Ask each startup engineer to create a new Google account under your organization's domain  
B. Grant `roles/bigquery.dataViewer` on the two datasets directly to each startup engineer's external Google account at the dataset level, not the project level  
C. Use VPC Service Controls to allow the startup's IP range to access your BigQuery datasets  
D. Create a temporary Google Group in your domain, add the startup engineers as external members, and grant `roles/bigquery.dataViewer` on the two datasets to the group  

---

### Question 19
*[Hard]*

A security audit finds that several Compute Engine instances have the default service account attached with the `https://www.googleapis.com/auth/cloud-platform` (full access) OAuth scope. The instances only need to write logs to Cloud Logging. What remediation steps should you take, following Google Cloud best practices?

A. Remove the full-access OAuth scope from each instance by editing the instance metadata in place  
B. Stop each instance, detach the default service account, create a new dedicated service account with `roles/logging.logWriter`, and restart the instance with the new service account and only the `https://www.googleapis.com/auth/logging.write` scope  
C. Create an organization policy that revokes the `cloud-platform` scope globally from all service accounts  
D. Add a VPC firewall rule blocking outbound traffic to all Google APIs except Cloud Logging endpoints  

---

### Question 20
*[Hard]*

Your security team wants to ensure that all data written to Cloud Storage buckets in a specific project is encrypted with customer-managed encryption keys (CMEK) stored in Cloud KMS. New buckets must inherit this requirement automatically, and bucket owners must not be able to override it. Which approach satisfies all requirements?

A. Create a Cloud KMS key ring and key; manually configure each new bucket to use CMEK at creation time; document the procedure for bucket owners  
B. Apply an Organization Policy constraint (`gcp.restrictNonCmekServices` or the Cloud Storage default key constraint) at the project level to require CMEK for all Cloud Storage resources; configure a project-level default Cloud KMS key for Cloud Storage  
C. Enable Customer-Supplied Encryption Keys (CSEK) on the project and rotate the keys every 90 days  
D. Configure a Pub/Sub notification on the Cloud Storage bucket that triggers a Cloud Run function to re-encrypt any new objects that were not encrypted with CMEK  

---

---

# Answer Key and Explanations

---

## Question 1

**Correct Answer: B**

**Why B is correct:**  
`roles/viewer` is the standard predefined role that grants read-only access to all resources within the scope it is assigned (in this case, the project). It includes permissions to `get` and `list` most Google Cloud resources across all services, with no permissions to create, update, or delete anything.

**Why A is incorrect:**  
`roles/editor` grants create and update permissions on most resources (though not IAM policy changes or billing). This far exceeds the read-only requirement.

**Why C is incorrect:**  
`roles/browser` grants only the ability to browse the resource hierarchy (view projects, folders, and organization structure) and read project metadata. It does not grant the ability to view resources such as Compute Engine instances, Cloud Storage contents, or BigQuery datasets within the project.

**Why D is incorrect:**  
`roles/iam.securityReviewer` grants read access specifically to IAM policies and security-related configurations, not to general resource viewing across all services. It is a narrower, security-focused role rather than a general read-only role.

---

## Question 2

**Correct Answer: B**

**Why B is correct:**  
Cloud Billing budgets and alerts are the purpose-built feature for cost notification. You can create a budget scoped to a billing account, specific projects, or a folder (such as the finance folder), set a budget amount of $10,000, and configure alert thresholds at 80% and 100%. Alerts are sent via email to billing account administrators and to Pub/Sub for programmatic handling. This is entirely managed, requires no custom code, and respects the project/folder scope.

**Why A is incorrect:**  
Cloud Monitoring does support billing metrics via the `billing.googleapis.com/billing/cost_after_discount` metric, but building alerting policies on top of this is significantly more complex than using the native billing budget feature. Budget alerts are the correct, simpler tool.

**Why C is incorrect:**  
Organization policies are preventive controls for governance (restricting resource types, locations, etc.), not cost management tools. There is no native organization policy that blocks resource creation based on spending thresholds. Budget alerts with Pub/Sub can trigger a Cloud Function to enforce spending caps programmatically, but an org policy alone cannot do this.

**Why D is incorrect:**  
Building a custom solution with Cloud Scheduler, BigQuery billing exports, Pub/Sub, and notification logic is technically possible but operationally complex, requires significant custom code, introduces failure points, and duplicates functionality already available natively in Cloud Billing budgets.

---

## Question 3

**Correct Answer: C**

**Why C is correct:**  
VPC Service Controls create a security perimeter around Google Cloud APIs and services. Access Levels within an access policy can specify conditions, including allowed IP address ranges (`ipSubnetworks`). By creating an Access Level that restricts access to `203.0.113.0/24` and attaching it to the service perimeter, you ensure that API requests originating from outside that IP range are denied—even if the caller has valid credentials. This operates at the Google API layer, not the network layer.

**Why A is incorrect:**  
VPC firewall rules control traffic to and from Compute Engine VM instances (and other GCP resources with network interfaces). They do not intercept or restrict calls made directly to Google Cloud APIs (e.g., `storage.googleapis.com`, `bigquery.googleapis.com`) from external clients. A developer calling the BigQuery API from their laptop bypasses VPC firewall rules entirely.

**Why B is incorrect:**  
Cloud Armor security policies are attached to Google Cloud Load Balancers and protect applications behind those load balancers from DDoS attacks and IP-based threats. They do not protect Google Cloud service APIs (like Cloud Storage or BigQuery APIs) from direct access.

**Why D is incorrect:**  
Private Google Access allows VM instances *without external IP addresses* to reach Google APIs via private routing (without traversing the internet). It does not restrict *who* can call Google APIs or enforce IP-based allow lists on those APIs. It is about routing, not access control.

---

## Question 4

**Correct Answer: C**

**Why C is correct:**  
Granting the ops team's Google Group appropriate IAM roles at the organization level of each of the three organizations provides proper, auditable, least-privilege access. Using `gcloud config configurations` allows engineers to define named configurations (each pointing to a different organization/project) and switch between them without sharing credentials. This is scalable, auditable, and does not require credential sharing.

**Why A is incorrect:**  
Sharing a single "super admin" Google account with `roles/owner` across all three organizations violates every principle of least privilege, individual accountability, and secure credential management. If the shared credentials are compromised, all three organizations are exposed. Cloud Audit Logs would attribute all actions to a single account, making attribution impossible.

**Why B is incorrect:**  
Running `gcloud auth login` authenticates the *user* running the command on a specific machine. Sharing a VM with a single authenticated gcloud session still means multiple engineers share one identity. There is no individual auditability, and the session can be used by anyone with access to the VM.

**Why D is incorrect:**  
Merging three separate organizations is a significant, potentially irreversible architectural change with legal, contractual, billing, and compliance implications. It goes far beyond the stated requirement of enabling the ops team to manage across organizations. Organizations in different regulatory environments, with different ownership structures, or with different compliance requirements may not be able to be merged.

---

## Question 5

**Correct Answer: B**

**Why B is correct:**  
Cloud Run Jobs is designed exactly for this use case: running containerized workloads to completion on a schedule. Paired with Cloud Scheduler (which sends an HTTP request to trigger the job at 2:00 AM), it is fully serverless, you pay only for the compute time during the 45-minute run, there is no infrastructure to manage, and the job terminates cleanly when complete.

**Why A is incorrect:**  
A Compute Engine instance running 24/7 with a cron job keeps a VM running for 23 hours and 15 minutes each day doing nothing. This wastes significant cost (you pay for idle compute) and requires OS maintenance, patching, and monitoring.

**Why C is incorrect:**  
A GKE CronJob is a valid solution but requires maintaining a GKE cluster (even with Autopilot, there are cluster management considerations and minimum costs). For a single nightly batch job, Cloud Run Jobs is operationally simpler and more cost-effective than maintaining a full Kubernetes cluster.

**Why D is incorrect:**  
Dataproc is designed for Apache Spark and Hadoop workloads—distributed, large-scale data processing frameworks. Running a Dataproc cluster continuously for a 45-minute nightly job is massively over-engineered and expensive unless the job specifically requires Spark or Hadoop capabilities.

---

## Question 6

**Correct Answer: C**

**Why C is correct:**  
Memorystore for Redis is a fully managed, in-memory data store optimized for sub-millisecond read/write latency. It is the standard solution for session caching in Google Cloud. Data is stored entirely in RAM, making it orders of magnitude faster than any disk-based database. Session expiration can be managed natively with Redis TTL (time-to-live) settings, eliminating the need for application-level cleanup.

**Why A is incorrect:**  
Cloud Spanner is a globally distributed relational database optimized for strongly consistent transactions at scale. While it offers high availability and low latency globally, it is far too expensive and complex for ephemeral session data. Its latency, while good for a relational database, is in the single-digit millisecond range—not sub-millisecond. It is also designed for persistent, structured data.

**Why B is incorrect:**  
Firestore in Native mode is a fully managed NoSQL document database with real-time sync capabilities. While it has low latency (single-digit to tens of milliseconds), it is disk-backed and does not achieve sub-millisecond latency. It is better suited for semi-structured persistent data (user profiles, product catalogs) than for high-frequency, ephemeral session caching.

**Why D is incorrect:**  
Cloud Bigtable is a high-throughput, low-latency NoSQL wide-column database optimized for very large datasets (petabyte scale) with time-series or analytical access patterns. While it offers low latency, it has a higher minimum cost (requires at least one node), is designed for persistent large-scale workloads, and is over-engineered for session storage compared to Memorystore for Redis.

---

## Question 7

**Correct Answer: B**

**Why B is correct:**  
A Deployment with `replicas: 3` ensures that if one node fails and its Pod is rescheduled, there are still 2 other replicas running during the transition (satisfying the "at least 2 always running" requirement). The PodDisruptionBudget (PDB) with `minAvailable: 2` formalizes this guarantee during voluntary disruptions (like node upgrades or drains), preventing Kubernetes from evicting more Pods than the budget allows. GKE's node auto-repair handles failed nodes by repairing them and allowing rescheduling. Together, these provide robust availability guarantees.

**Why A is incorrect:**  
A DaemonSet runs exactly one Pod per node (not a configurable replica count). You cannot set `replicas: 2` on a DaemonSet—the replica count equals the number of nodes. DaemonSets are used for per-node infrastructure tasks (logging agents, monitoring agents), not for application availability guarantees.

**Why C is incorrect:**  
A StatefulSet is designed for stateful applications that require stable network identities and persistent storage (databases, message queues). While it supports `replicas`, using a StatefulSet for a stateless application adds unnecessary complexity around Pod naming, headless services, and persistent volume claims. Liveness probes restart unhealthy containers but do not enforce minimum replica availability.

**Why D is incorrect:**  
A Deployment with `replicas: 1` means only one Pod is ever running. Cluster Autoscaler adds *nodes*, not Pod replicas. If the single Pod fails during node repair, the application is briefly unavailable. This does not satisfy the "at least 2 replicas always running" requirement.

---

## Question 8

**Correct Answer: C**

**Why C is correct:**  
Tail latency in distributed storage systems (like Cloud Storage) is caused by occasional slow backend requests. Request hedging—sending a duplicate request after a short delay and using whichever response arrives first—is a well-known technique for reducing tail latency. A caching proxy layer (Cloud Run) can also cache frequently accessed objects in memory, further reducing round trips to Cloud Storage. This is a validated pattern for latency-sensitive, high-QPS workloads.

**Why A is incorrect:**  
Multi-regional Cloud Storage redundancy improves *availability and durability* (data is stored in multiple regions), not request latency within a single region. For a workload already in `us-central1` reading from a `us-central1` bucket, switching to multi-regional adds cost with no latency benefit.

**Why B is incorrect:**  
Nearline is a storage class designed for data accessed less than once per month. It has a *higher* per-operation cost and potentially higher latency than Standard storage for frequent access. Switching to Nearline for a high-frequency, latency-sensitive workload would increase both latency and cost.

**Why D is incorrect:**  
Object versioning keeps historical versions of objects when they are overwritten or deleted. It has no effect on read latency or write tail latency caused by backend storage variability. Enabling versioning actually adds a small amount of overhead to write operations.

---

## Question 9

**Correct Answer: B**

**Why B is correct:**  
Cloud Endpoints and API Gateway are Google Cloud's API management platforms. They sit in front of your backend services (including Cloud Run) and provide: authentication (API keys, JWT, Google Identity), rate limiting, request logging to Cloud Logging, monitoring via Cloud Monitoring, and developer portal features. These are purpose-built API management features that complement Cloud Run without requiring the team to build these capabilities themselves.

**Why A is incorrect:**  
Cloud Load Balancing with URL maps provides HTTP routing, SSL termination, and traffic distribution, but does not provide API-level features like authentication management, rate limiting, or API key validation. It is an infrastructure-level component, not an API management plane.

**Why C is incorrect:**  
Cloud Armor provides DDoS protection and WAF (Web Application Firewall) rules—security features focused on blocking malicious traffic patterns, SQL injection, XSS, etc. It does not provide API key authentication, rate limiting per API consumer, or API documentation features. It is often used *alongside* API management solutions, not instead of them.

**Why D is incorrect:**  
Traffic Director is a service mesh control plane for advanced traffic management within a GKE cluster (service-to-service traffic routing, circuit breaking, retries). It is not an external API management gateway and does not provide the consumer-facing API management features described in the question.

---

## Question 10

**Correct Answer: A**

**Why A is correct:**  
This is the canonical Google Cloud real-time streaming architecture:
- **Cloud Pub/Sub** acts as the durable, scalable message broker for millions of events per minute, decoupling producers from consumers.
- **Cloud Dataflow** (based on Apache Beam) is the managed stream processing service for enriching events, joining with reference data, and routing output to multiple sinks simultaneously.
- **BigQuery** is the serverless data warehouse for analytics queries.
- **Cloud Storage** provides durable, cost-effective archival.
All four services are fully managed and integrate natively.

**Why B is incorrect:**  
Cloud Functions are event-driven and can consume Pub/Sub messages, but they are stateless and not designed for stateful stream processing (like enriching events with reference data via joins). At millions of events per minute, Cloud Functions would face cold start overhead and cost inefficiencies. Cloud SQL is a relational database not optimized for high-throughput analytics writes.

**Why C is incorrect:**  
Cloud Tasks is a managed task queue for asynchronous work distribution, not a high-throughput event streaming system. App Engine is an application hosting platform, not a stream processing engine. Cloud Spanner is a transactional database, not an analytics warehouse. This combination does not fit the real-time streaming pattern.

**Why D is incorrect:**  
While technically viable, running Kafka on Compute Engine requires significant infrastructure management (VM provisioning, Kafka cluster operations, ZooKeeper/KRaft, network configuration). This is the "lift and shift" approach that loses the benefits of managed services. Dataproc running Spark Streaming is also viable but adds management overhead compared to the fully managed Dataflow. This option sacrifices operational simplicity without adding meaningful capability.

---

## Question 11

**Correct Answer: C**

**Why C is correct:**  
Google Cloud Persistent Disk supports online resizing—you can increase the disk size while the VM is running using `gcloud compute disks resize DISK_NAME --size NEW_SIZE --zone ZONE`. After the resize operation completes at the Google Cloud layer, you resize the partition and filesystem inside the running OS (using `growpart` and `resize2fs` on Linux, or Disk Management on Windows) without any downtime.

**Why A is incorrect:**  
Taking a snapshot, deleting the VM, and creating a new one from the snapshot achieves the goal but involves complete downtime (the VM is deleted and recreated). The question specifically states no downtime is required, making this approach incorrect even though it would technically work.

**Why B is incorrect:**  
This answer correctly identifies that a disk resize followed by in-OS filesystem resize is required, but incorrectly states you must stop the VM. Persistent Disk online resizing is supported and the VM does not need to be stopped. Stopping the VM causes downtime.

**Why D is incorrect:**  
Attaching a second disk, copying data, then deleting the original is a high-risk, high-complexity operation for a boot disk. It requires application changes (or careful fstab reconfiguration), potential boot configuration changes, and could result in data loss if performed incorrectly. It also causes downtime while copying and reconfiguring.

---

## Question 12

**Correct Answer: B**

**Why B is correct:**  
`gcloud app versions migrate` is designed specifically for zero-downtime traffic migration between App Engine versions. It gradually shifts traffic from the current serving version to the target version (or immediately, depending on the flag). Running it with the previous version as the target immediately sends 100% of traffic to the known-good version, completing the rollback without any restart or redeployment.

**Why A is incorrect:**  
Deleting the new version and redeploying the old one requires a full redeployment cycle, which takes several minutes. During this time, traffic may continue hitting the broken version. This is not the fastest approach and introduces unnecessary deployment risk.

**Why C is incorrect:**  
Updating `app.yaml` and running `gcloud app deploy` deploys the codebase again, creating a new version. This takes several minutes, involves a build and deployment cycle, and may create a new version artifact unnecessarily. Traffic migration can be done without redeployment.

**Why D is incorrect:**  
There is no "restart" function for App Engine services in the traditional sense. App Engine is a fully managed service that manages its own instance lifecycle. You manage traffic via version routing, not restarts.

---

## Question 13

**Correct Answer: A**

**Why A is correct:**  
Cloud Build logs captured in Cloud Logging are searchable and filterable by build ID, trigger, commit SHA, and other metadata. Build logs show exactly which steps succeeded or failed and which Docker layers were built. Artifact Registry stores the Docker images produced by Cloud Build, and its image details view shows layer history, which matches to the build. Correlating build logs with the Git commit SHA identifies the regression-inducing commit. This is the purpose-built toolchain for this task.

**Why B is incorrect:**  
Cloud Trace captures distributed trace data for application requests (showing latency across service calls). It does not capture build pipeline information, Docker image composition, or Git commit metadata. Correlating deployment regressions with Git commits is not a Cloud Trace use case.

**Why C is incorrect:**  
Cloud Profiler continuously captures CPU and memory profiling data from *running applications* to identify performance bottlenecks. It does not provide information about Docker image layers, build pipelines, or commit history. A 500 error may not be a performance issue at all.

**Why D is incorrect:**  
Cloud Error Reporting groups and analyzes application errors (stack traces, error rates, first/last seen times). While it can show stack traces and link to source code in some configurations, it does not directly correlate errors with Cloud Build logs or Docker image layers. It is useful for understanding *what* is failing in the application, but not for identifying *which build or commit* introduced the regression.

---

## Question 14

**Correct Answer: C**

**Why C is correct:**  
- **RTO (1 hour):** A Cloud SQL HA configuration with automatic failover provides failover in 1–2 minutes—well within the 1-hour RTO. The standby instance is always ready.
- **RPO (5 minutes):** Point-in-time recovery (PITR), enabled by binary logging, allows recovery to any second within the retention window. Since binary logs are written continuously (near real-time), the actual data loss is typically seconds, far better than the 5-minute RPO requirement.
This combination satisfies both objectives with the native Cloud SQL managed service features.

**Why A is incorrect:**  
Automated backups take daily snapshots (by default). The RPO from a daily backup is up to 24 hours—dramatically worse than the 5-minute requirement. Without HA and PITR, failover also requires restoring from backup, which for a 500 GB database could take hours, violating the 1-hour RTO.

**Why B is incorrect:**  
HA with automatic failover satisfies the RTO. Binary logging (enabled separately from HA in Cloud SQL) enables PITR for RPO. However, "automated backups every hour" is the backup *frequency*, which by itself only achieves a 1-hour RPO—not the 5-minute RPO. PITR (point-in-time recovery) using continuous binary logs is what achieves sub-5-minute RPO, not hourly backups. This answer conflates backup frequency with PITR capability.

**Why D is incorrect:**  
Cloud SQL does not support taking manual snapshots via Cloud Scheduler in the same way as Compute Engine disks. Cloud SQL "backups" are managed internally. More importantly, taking a new backup every 5 minutes would generate enormous storage and API costs for a 500 GB database, and the backup process itself (not instant) would likely miss the 5-minute RPO window. This is not a supported or practical approach.

---

## Question 15

**Correct Answer: B**

**Why B is correct:**  
`kubectl describe pod <pod-name>` shows the full event history for the Pod, including the reason for restarts, OOMKilled status, image pull failures, liveness probe failures, and scheduling events. `kubectl logs <pod-name> --previous` retrieves the logs from the *previous* (crashed) container instance—critical because `CrashLoopBackOff` means the container keeps restarting, and the current container's logs may be empty. Together, these two commands provide the most direct path to understanding the crash cause.

**Why A is incorrect:**  
Deleting the affected Pods causes them to be rescheduled, but since the crash is caused by the application (not the node), the new Pods will crash on the new node as well. You have not diagnosed anything and have now lost the event history associated with the original Pod.

**Why C is incorrect:**  
Scaling to zero and back forces all Pods to restart, which will also trigger new `CrashLoopBackOff` cycles without providing diagnostic information. Like option A, this destroys the existing Pod event history without gathering logs first.

**Why D is incorrect:**  
While technically possible, SSHing into a GKE node and inspecting container runtime logs is a low-level approach that bypasses the Kubernetes management plane. It is complex, requires node-level access (which may not be permitted), and the same information is far more easily accessible through `kubectl`. In GKE Autopilot, nodes are not directly accessible at all.

---

## Question 16

**Correct Answer: C**

**Why C is correct:**  
The pilot light strategy stores infrastructure-as-code (Terraform in Cloud Source Repositories) so the full environment can be provisioned quickly in a secondary region. Hourly snapshots and database backups replicated to `us-east1` give an RPO of under 1 hour. When a disaster occurs, the team runs the IaC to provision the `us-east1` environment (within ~4 hours for a practiced runbook), restores the latest backup, and updates Cloud DNS. This achieves the RTO and RPO objectives at minimal ongoing cost (no idle standby compute, only storage for IaC and backups).

**Why A is incorrect:**  
Active-active multi-region deployment with a global load balancer provides near-zero RTO and RPO but at nearly double the ongoing infrastructure cost. The question specifies "minimal cost"—running two full production environments 24/7 satisfies the RTO/RPO but is far more expensive than required.

**Why B is incorrect:**  
A warm standby with reduced-capacity infrastructure running in `us-east1` at all times meets the RTO (infrastructure is pre-deployed, just scale up and redirect DNS) and RPO (continuous replication). However, maintaining running infrastructure in a standby region continuously has higher ongoing costs than the pilot light approach (option C), which keeps standby cost to only storage. The question asks for "minimal cost."

**Why D is incorrect:**  
A daily backup to Coldline with a restore-from-backup approach gives an RPO of up to 24 hours—far worse than the 1-hour requirement. Restoring a large environment from daily backups also takes many hours, violating the 4-hour RTO. This strategy does not meet either objective.

---

## Question 17

**Correct Answer: B**

**Why B is correct:**  
Cloud Run revisions can be configured with a specific IAM service account. When code running in that revision makes an API call, the Google Cloud client libraries automatically use Application Default Credentials (ADC), which detects the attached service account and obtains short-lived access tokens from the metadata server. No credentials need to be embedded in the code or container image. Granting `roles/cloudtranslate.user` to the service account gives the minimal necessary permission.

**Why A is incorrect:**  
Embedding a JSON key in a container image is a severe security anti-pattern. The key is baked into the image layer, where it can be extracted by anyone with access to pull the image from Artifact Registry. JSON keys are long-lived and difficult to rotate. The whole point of the metadata server and ADC is to eliminate the need for embedded credentials.

**Why C is incorrect:**  
Granting `roles/cloudtranslate.user` to `allUsers` makes the Translation API publicly accessible to anyone on the internet without authentication. This would result in unauthorized usage and significant unexpected charges.

**Why D is incorrect:**  
Storing the service account key in Secret Manager and fetching it at startup is slightly better than embedding it in the image (the key is not in the image layer), but it is still unnecessary and introduces the same long-lived key management problems. The metadata server approach (option B) eliminates the need for any key storage entirely.

---

## Question 18

**Correct Answer: D**

**Why D is correct:**  
The organization policy prohibits adding *external users directly to project-level IAM policies*. Creating a Google Group within your organization's domain and granting the group access to specific BigQuery datasets (not project-level IAM) addresses both constraints. Groups can have external members (Google accounts from other domains), and dataset-level IAM grants are not project-level policy bindings. This is also the most operationally efficient approach: access is revoked by removing the group binding after 90 days.

**Why A is incorrect:**  
Asking startup engineers to create new Google accounts under your organization's domain creates identity management complexity, requires provisioning and later deprovisioning accounts, and may conflict with the startup's own identity systems. It is an over-engineering solution for a temporary 90-day access requirement.

**Why B is incorrect:**  
The organization policy explicitly prohibits adding external users directly to project-level IAM policies. Dataset-level IAM grants bypass project-level IAM and may technically comply with the policy wording, but this approach requires managing individual bindings for every external engineer on every dataset—operationally complex and error-prone. The Google Group approach (option D) is cleaner and more manageable.

**Why C is incorrect:**  
VPC Service Controls restrict API access based on network identity and context (IP range, device posture, etc.). They are not a mechanism for granting data access permissions to specific users. Allowing an IP range to reach BigQuery does not grant permission to read specific datasets—IAM permissions are still required.

---

## Question 19

**Correct Answer: B**

**Why B is correct:**  
OAuth scopes on Compute Engine instances *cannot be changed on a running instance*—the instance must be stopped to modify scopes. The correct remediation is: stop the instance, detach (or reconfigure) the default service account, create a new dedicated service account with only `roles/logging.logWriter` (least privilege), and configure the instance with only the `https://www.googleapis.com/auth/logging.write` OAuth scope. This satisfies both the scope restriction and the least-privilege requirement for the service account itself.

**Why A is incorrect:**  
OAuth access scopes on a Compute Engine instance *cannot be modified in place on a running instance*. Editing instance metadata does not change OAuth scopes. Scope changes require stopping the instance and modifying the instance configuration.

**Why C is incorrect:**  
There is no organization policy constraint that revokes specific OAuth scopes globally. OAuth scopes are set at instance creation/configuration time and are not a resource-level policy that can be governed through Organization Policy Service constraints. This is not a valid Google Cloud feature.

**Why D is incorrect:**  
Blocking outbound traffic via VPC firewall rules to all APIs except Cloud Logging endpoints is a network-layer control that does not remove the `cloud-platform` OAuth scope from the instances. The instances could still attempt to call any Google API; the firewall would block the network packets, but the underlying permission misconfiguration (broad OAuth scope and default service account) remains. Firewall rules are also difficult to maintain as Google API endpoint IP ranges are large and change over time.

---

## Question 20

**Correct Answer: B**

**Why B is correct:**  
Google Cloud provides organization policy constraints specifically for enforcing CMEK requirements. The `gcp.restrictNonCmekServices` constraint (or the Cloud Storage-specific default key constraint) can be applied at the project level to require that all Cloud Storage resources use CMEK. Additionally, configuring a project-level default Cloud KMS key for Cloud Storage ensures that new buckets inherit CMEK encryption automatically. Because organization policy constraints override project owner permissions (project owners cannot disable org-level constraints without org-level `orgpolicy.policy.set`), bucket owners cannot override this requirement.

**Why A is incorrect:**  
Manual configuration and documentation are procedural controls, not technical controls. They depend on bucket owners following the procedure correctly. A bucket owner could create a bucket without CMEK and it would succeed. This does not satisfy the "bucket owners must not be able to override it" requirement.

**Why C is incorrect:**  
Customer-Supplied Encryption Keys (CSEK) require the caller to provide the encryption key with every API request. Unlike CMEK (where the key is stored in Cloud KMS and Google manages the encryption/decryption process), CSEK requires the application to hold and manage the raw key material—significantly more complex and error-prone. CSEK also does not allow project-level policy enforcement in the same way CMEK with org policies does.

**Why D is incorrect:**  
A reactive Cloud Run function that re-encrypts non-CMEK objects is a detective and corrective control, not a preventive control. The window between object creation and re-encryption means data exists briefly without the required encryption. Additionally, re-encrypting objects requires a `rewrite` operation and incurs additional API costs and complexity. Organization Policy constraints prevent the non-compliant resource from being created in the first place.

---

*End of ACE_Practice_Exam_02.md*

---

> **Exam Series Notice:** This is Exam 02 of a planned 5-exam series (ACE_Practice_Exam_01 through ACE_Practice_Exam_05). No questions are duplicated across exams in this series.