# Google Cloud Associate Cloud Engineer (ACE) - Practice Exam 3

## Questions

### Question 1
You are migrating several legacy applications to Compute Engine. These applications require a fully managed, shared file system that can be mounted by multiple virtual machines simultaneously using the NFS protocol. Which Google Cloud storage service should you choose?

A. Cloud Storage
B. Persistent Disk
C. Local SSD
D. Filestore

### Question 2
Your development team wants to deploy a containerized application to Google Kubernetes Engine (GKE). However, they lack experience in managing Kubernetes infrastructure and want Google Cloud to handle node provisioning, scaling, and security patching automatically. Which mode of GKE is most appropriate?

A. GKE Standard
B. GKE Autopilot
C. Cloud Run
D. Anthos

### Question 3
You have a hybrid cloud environment. Your on-premises applications need to resolve internal DNS names hosted in your Google Cloud VPC, and your Google Cloud VMs need to resolve internal on-premises DNS names. What should you configure in Cloud DNS?

A. Public DNS zones
B. DNSSEC
C. DNS forwarding zones and Cloud DNS inbound/outbound server policies
D. Cloud NAT

### Question 4
You are working on your local workstation and need to run a `gcloud` command with the permissions of a specific service account. Security policies strictly prohibit downloading service account JSON keys. What is the recommended way to execute the command?

A. Ask the project owner to grant your personal user account the required permissions permanently.
B. Temporarily disable the security policy, download the key, run the command, and delete the key.
C. Use the `--impersonate-service-account` flag in your `gcloud` command.
D. SSH into a Compute Engine VM that has the service account attached and run the command there.

### Question 5
You have deployed a globally accessible web application. You want to ensure the application is continuously reachable from multiple locations around the world, and you want to be alerted if it stops responding to HTTP requests. Which Cloud Monitoring feature should you use?

A. Alerting on CPU utilization
B. Uptime Checks
C. Cloud Trace
D. VPC Flow Logs

### Question 6
You need to migrate 50 TB of data from an Amazon S3 bucket to a Google Cloud Storage bucket. The migration needs to be scheduled to run nightly until all data is synchronized. Which Google Cloud service is designed for this task?

A. Storage Transfer Service
B. Transfer Appliance
C. `gcloud storage rsync` running on a local cron job
D. Cloud Data Fusion

### Question 7
A critical Compute Engine virtual machine was unexpectedly deleted from your project. You need to determine exactly which user or service account initiated the deletion. Where should you look in the Google Cloud Console?

A. Logs Explorer, filtering for Data Access Audit Logs
B. Logs Explorer, filtering for Admin Activity Audit Logs
C. Error Reporting
D. Security Command Center

### Question 8
You have configured several firewall rules in your VPC network. Some legitimate traffic seems to be dropping, but you aren't sure which firewall rule is blocking it. How can you gain visibility into the allowed and denied network traffic at the VM interface level?

A. Enable Uptime Checks.
B. Enable Cloud Intrusion Detection System (Cloud IDS).
C. Enable VPC Flow Logs for the subnet.
D. Check the Serial Console output of the VM.

### Question 9
Your App Engine application consists of multiple microservices: a default service, a `catalog` service, and a `cart` service. You want to route user requests ending in `/catalog` to the catalog service, and `/cart` to the cart service. What file must you configure and deploy to achieve this routing?

A. `app.yaml`
B. `index.yaml`
C. `cron.yaml`
D. `dispatch.yaml`

### Question 10
You have a large CSV file stored in a Cloud Storage bucket, and you need to load this data into an existing BigQuery table using the command line. Which command is correct?

A. `bq load <dataset>.<table> gs://<bucket>/<file>.csv`
B. `gcloud bigquery import gs://<bucket>/<file>.csv <dataset>.<table>`
C. `bq query "LOAD DATA FROM gs://<bucket>/<file>.csv INTO <table>"`
D. `gsutil cp gs://<bucket>/<file>.csv bq://<dataset>.<table>`

### Question 11
Your organization shares a single Google Cloud project across the Finance and Marketing departments. Both departments spin up their own Compute Engine instances. You need to generate a billing report that clearly separates the costs incurred by the Finance VMs from the Marketing VMs. What is the best approach?

A. Place Finance VMs in one zone and Marketing VMs in another zone, then filter billing by zone.
B. Apply resource labels (e.g., `dept: finance` and `dept: marketing`) to the VMs and filter the billing reports by label.
C. Assign different service accounts to the VMs and filter billing by service account.
D. You cannot separate costs within the same project; you must create separate projects.

### Question 12
You are managing a Cloud SQL for PostgreSQL instance. To protect against accidental data corruption by a flawed application update, you want the ability to restore the database to any specific point in time within the last 7 days. What must you enable?

A. High Availability (HA)
B. Read Replicas
C. Automated backups and point-in-time recovery (binary logging)
D. Cloud Storage exports

### Question 13
Your web application runs on a Managed Instance Group (MIG). Sometimes, the web server process hangs; the VM is still running, but it returns HTTP 502 errors to users. You want the MIG to automatically recreate VMs when the application freezes. What should you configure?

A. A load balancing health check.
B. An application-based autohealing health check on the MIG.
C. A Cloud Monitoring alert policy.
D. A custom startup script.

### Question 14
You have two firewall rules applied to your VPC network. Rule A has a priority of 1000 and allows TCP port 80 from all IPs. Rule B has a priority of 500 and denies TCP port 80 from all IPs. What will happen to incoming HTTP traffic on port 80?

A. Traffic will be allowed because Allow rules always override Deny rules.
B. Traffic will be denied because Rule B has a lower priority number, meaning it is evaluated first.
C. Traffic will be allowed because Rule A has a higher priority number, meaning it is evaluated first.
D. The firewall rules conflict, causing an error and dropping all traffic.

### Question 15
Your security compliance team requires that absolutely no Compute Engine virtual machines in your entire organization be allowed to have external IP addresses. How can you enforce this globally across all current and future projects?

A. Create an IAM policy at the organization level denying the `roles/compute.networkAdmin` role.
B. Set an Organization Policy constraint for `compute.vmExternalIpAccess`.
C. Delete the default VPC in every project.
D. Write a Cloud Function that triggers on VM creation and removes external IPs.

### Question 16
You need to process massive streams of real-time telemetry data coming from IoT devices. The processing pipeline requires complex windowing and aggregations using Apache Beam. Which Google Cloud managed service is specifically designed to execute Apache Beam pipelines for streaming data?

A. Cloud Dataproc
B. Cloud Data Fusion
C. Cloud Dataflow
D. BigQuery

### Question 17
You have a pod running in a Google Kubernetes Engine (GKE) cluster that needs to securely read objects from a Cloud Storage bucket. Following best practices for GKE security, how should you grant the pod access to the bucket?

A. Export a service account key as a Kubernetes Secret and mount it to the pod.
B. Use Workload Identity to bind a Kubernetes Service Account to a Google Cloud Service Account.
C. Grant the underlying Compute Engine Node's service account access to the bucket.
D. Configure the Cloud Storage bucket to allow public reads.

### Question 18
Your company runs a steady, predictable workload on 50 Compute Engine instances 24/7. This workload will remain identical for the next 3 years. You want to significantly reduce your compute costs without changing the machine types. What should you do?

A. Convert the instances to Spot VMs.
B. Purchase a 3-year Committed Use Discount (CUD).
C. Rely on Sustained Use Discounts (SUDs).
D. Move the workload to App Engine Flexible.

### Question 19
Your database VM is running out of disk space. You need to increase the size of its attached Persistent Disk from 100 GB to 500 GB. The database must remain online during this process with zero downtime. What is the correct sequence of steps?

A. Take a snapshot, create a new 500 GB disk from the snapshot, attach it, and detach the old disk.
B. Stop the VM, resize the disk in the Google Cloud Console, start the VM, and resize the file system.
C. Resize the disk in the Google Cloud Console or CLI, then log into the VM and resize the operating system's file system.
D. Persistent Disks cannot be resized; you must create a new disk and copy the data over.

### Question 20
You store your application source code in Cloud Source Repositories. You want to automate the process so that every time a developer pushes a new commit to the `main` branch, a new Docker image is built and pushed to Artifact Registry. Which service should you configure?

A. Cloud Run
B. Cloud Build triggers
C. Compute Engine Managed Instance Groups
D. Cloud Functions

---

## Answer Key and Explanations

### Question 1
Correct Answer: D
Why D is correct:
Filestore is Google Cloud's fully managed file storage service. It provides Network File System (NFS) endpoints that can be mounted by multiple Compute Engine VMs simultaneously, making it ideal for shared file storage.
Why A is incorrect:
Cloud Storage is an object storage service. While it can be mounted using Cloud Storage FUSE, it is not a POSIX-compliant native file system and is not ideal for applications requiring standard NFS shared files.
Why B is incorrect:
Standard Persistent Disks generally cannot be attached to multiple VMs simultaneously in read-write mode (only in read-only mode). Multi-writer PDs exist but have strict limitations and are block storage, not a managed NFS service.
Why C is incorrect:
Local SSDs are ephemeral block storage attached directly to a single VM; they cannot be shared across VMs.

### Question 2
Correct Answer: B
Why B is correct:
GKE Autopilot is a mode of operation where Google fully manages the cluster infrastructure, including node provisioning, scaling, and security. Developers just deploy workloads (pods) without worrying about the underlying Compute Engine nodes.
Why A is incorrect:
GKE Standard requires the user to manage the node pools, including instance types and scaling configurations.
Why C is incorrect:
Cloud Run is a serverless platform for containers, but the team specifically wants to deploy to a Kubernetes (GKE) environment, likely because they rely on Kubernetes-specific manifests or APIs.
Why D is incorrect:
Anthos is a hybrid and multi-cloud platform, not a specific hands-off mode for a standard GKE cluster.

### Question 3
Correct Answer: C
Why C is correct:
Cloud DNS forwarding zones allow you to direct queries for specific domains to an on-premises DNS server. Conversely, inbound server policies allow on-premises systems to query Cloud DNS for cloud-internal names. This establishes hybrid DNS resolution.
Why A is incorrect:
Public DNS zones are for domains accessible over the public internet, not for internal VPC or on-premises resolution.
Why B is incorrect:
DNSSEC secures DNS data cryptographically to prevent spoofing; it does not route queries between hybrid networks.
Why D is incorrect:
Cloud NAT translates internal IPs to public IPs for outbound internet access; it has nothing to do with DNS resolution.

### Question 4
Correct Answer: C
Why C is correct:
Service Account Impersonation (`--impersonate-service-account`) allows your user account (if granted the `roles/iam.serviceAccountTokenCreator` role) to temporarily act as a service account and run `gcloud` commands without ever generating, downloading, or managing long-lived JSON keys.
Why A is incorrect:
Granting permanent elevated permissions to personal accounts violates the principle of least privilege.
Why B is incorrect:
Temporarily disabling security policies to download keys is a severe security risk and bad practice.
Why D is incorrect:
While SSHing into a VM works, it is operationally inefficient and unnecessary when impersonation is natively supported by `gcloud`.

### Question 5
Correct Answer: B
Why B is correct:
Uptime Checks in Cloud Monitoring periodically send HTTP, HTTPS, or TCP requests to your endpoints from multiple global locations. You can attach alerting policies to notify you if the checks fail.
Why A is incorrect:
CPU utilization monitoring tells you if your servers are busy, but it doesn't confirm if the web application is actually reachable from the internet.
Why C is incorrect:
Cloud Trace is for distributed tracing to identify performance bottlenecks within microservices, not for external uptime monitoring.
Why D is incorrect:
VPC Flow Logs record network packet metadata; they do not actively probe HTTP endpoints for uptime.

### Question 6
Correct Answer: A
Why A is correct:
Storage Transfer Service is specifically designed to orchestrate and schedule the secure transfer of large amounts of data from external sources (like AWS S3, Azure, or on-premises) into Google Cloud Storage.
Why B is incorrect:
Transfer Appliance is a physical hardware appliance shipped to your datacenter for offline data transfer. It is not used for cloud-to-cloud transfers like S3 to GCS.
Why C is incorrect:
While `gsutil`/`gcloud storage` can transfer data, relying on a local cron job for 50 TB of data is slow, unreliable, consumes local bandwidth, and requires custom error handling. Storage Transfer Service is fully managed.
Why D is incorrect:
Cloud Data Fusion is an ETL/data integration platform, not a raw file transfer orchestration tool.

### Question 7
Correct Answer: B
Why B is correct:
Admin Activity Audit Logs record administrative actions that modify the configuration or metadata of resources (e.g., creating, deleting, or updating a VM). These logs are always enabled by default.
Why A is incorrect:
Data Access Audit Logs record actions that read metadata or read/write user-provided data (e.g., reading a file from a bucket). Deleting a VM is an administrative action.
Why C is incorrect:
Error Reporting tracks application crashes and exceptions, not API audit trails.
Why D is incorrect:
Security Command Center detects vulnerabilities and threats, but Logs Explorer is where you query raw audit logs for specific actions like a VM deletion.

### Question 8
Correct Answer: C
Why C is correct:
VPC Flow Logs record a sample of network flows sent from and received by VM instances, including whether a specific flow was allowed or denied by firewall rules. This makes it the ideal tool for troubleshooting dropped network traffic.
Why A is incorrect:
Uptime Checks only verify if an endpoint is reachable; they do not provide detailed network flow or firewall evaluation data.
Why B is incorrect:
Cloud IDS detects network-based threats and intrusions; it is not a primary tool for debugging standard firewall rule behavior.
Why D is incorrect:
The VM Serial Console shows OS boot logs and kernel messages, not network flow metadata.

### Question 9
Correct Answer: D
Why D is correct:
In App Engine, the `dispatch.yaml` file allows you to override default routing rules. You can define routing logic to send specific incoming URL patterns (like `*/catalog*`) to specific App Engine services.
Why A is incorrect:
`app.yaml` configures the deployment settings (runtime, scaling, handlers) for a single specific service, but it cannot route traffic between *different* services.
Why B is incorrect:
`index.yaml` defines Datastore indexes.
Why C is incorrect:
`cron.yaml` schedules recurring tasks.

### Question 10
Correct Answer: A
Why A is correct:
The standard BigQuery CLI command to load data from Cloud Storage into a table is `bq load`. The syntax takes the target table first, followed by the source URI.
Why B is incorrect:
The command `gcloud bigquery import` does not exist; data operations are handled by the `bq` CLI.
Why C is incorrect:
While you can run SQL queries in BigQuery, `LOAD DATA FROM` is a valid SQL statement, but the command `bq query "LOAD DATA..."` is overly complex when `bq load` is the dedicated utility for this exact purpose.
Why D is incorrect:
`gsutil cp` cannot convert or load data into BigQuery; it only copies objects between storage locations.

### Question 11
Correct Answer: B
Why B is correct:
Resource labels are key-value pairs you can attach to Google Cloud resources like VMs. These labels are exported to Cloud Billing, allowing you to easily group, filter, and report on costs based on the labels (e.g., by department, environment, or project).
Why A is incorrect:
While you can filter by zone, forcing infrastructure architecture (zones) to match billing requirements is an anti-pattern and highly inflexible.
Why C is incorrect:
Service accounts are for security and authentication, not for grouping billing charges.
Why D is incorrect:
You can definitely separate costs within the same project using labels.

### Question 12
Correct Answer: C
Why C is correct:
To achieve point-in-time recovery in Cloud SQL, you must enable automated backups and enable point-in-time recovery (which turns on binary logging in MySQL/PostgreSQL). This allows you to restore the database to a specific second in time.
Why A is incorrect:
High Availability protects against zone failures by maintaining a standby instance; it does not protect against logical data corruption or allow historical rollbacks.
Why B is incorrect:
Read Replicas replicate data in real-time. If you accidentally delete data, the deletion is immediately replicated to the replica.
Why D is incorrect:
Cloud Storage exports are manual or scheduled dumps (like SQL files). They do not allow for continuous point-in-time recovery.

### Question 13
Correct Answer: B
Why B is correct:
An autohealing health check configured on a MIG verifies that the application is actually healthy (e.g., returning an HTTP 200 OK). If the application hangs and returns 502, the autohealer detects the failure and automatically recreates the specific VM.
Why A is incorrect:
A load balancing health check stops routing traffic to the unhealthy instance, but it does *not* automatically recreate or reboot the VM.
Why C is incorrect:
An alert policy only sends notifications; it does not fix the problem automatically.
Why D is incorrect:
A startup script runs only when a VM is explicitly started; it does not monitor ongoing health.

### Question 14
Correct Answer: B
Why B is correct:
In Google Cloud VPC Firewall rules, priority numbers determine the order of evaluation. A lower number represents a higher priority. Therefore, Priority 500 (Deny) is evaluated before Priority 1000 (Allow). The traffic will be denied.
Why A is incorrect:
Allow rules do not inherently override Deny rules. Priority determines the outcome.
Why C is incorrect:
A higher number means a *lower* priority.
Why D is incorrect:
Firewall rules with overlapping IP ranges do not conflict or cause errors; the routing engine simply evaluates them strictly in priority order.

### Question 15
Correct Answer: B
Why B is correct:
Organization Policies allow administrators to set centralized, programmatic restrictions on resource configurations across the entire organization. Setting the `compute.vmExternalIpAccess` constraint to "Deny all" strictly prevents anyone, even project owners, from assigning public IPs to VMs.
Why A is incorrect:
IAM policies govern *who* can perform actions, but they cannot dictate the *configuration* of resources (like restricting an IP property).
Why C is incorrect:
Deleting the default VPC doesn't prevent users from creating a new custom VPC and spinning up VMs with external IPs.
Why D is incorrect:
Using a Cloud Function as a reactive security control is slow, error-prone, and a terrible architectural pattern when native Organization Policies exist.

### Question 16
Correct Answer: C
Why C is correct:
Cloud Dataflow is a fully managed, serverless service specifically built for executing Apache Beam pipelines for both stream and batch data processing.
Why A is incorrect:
Dataproc is for running Hadoop and Spark clusters, not specifically for native Apache Beam execution (though Beam can technically run on Spark, Dataflow is the native Google Cloud runner).
Why B is incorrect:
Data Fusion is a visual GUI-based data integration tool.
Why D is incorrect:
BigQuery is a data warehouse. While it supports streaming inserts, the pipeline aggregations and processing using Apache Beam happen in Dataflow before landing in BigQuery.

### Question 17
Correct Answer: B
Why B is correct:
Workload Identity is the recommended way to access Google Cloud services from applications running within GKE. It maps Kubernetes Service Accounts (KSAs) to Google Cloud Service Accounts (GSAs), eliminating the need to manage static credentials or json keys.
Why A is incorrect:
Exporting and mounting JSON keys as Kubernetes Secrets is strongly discouraged because keys are long-lived, hard to rotate, and pose a massive security risk if leaked.
Why C is incorrect:
Granting permissions to the Node's service account violates the principle of least privilege, as *every* pod running on that node would then have access to the bucket.
Why D is incorrect:
Allowing public reads exposes your data to the internet, which is insecure.

### Question 18
Correct Answer: B
Why B is correct:
Committed Use Discounts (CUDs) offer up to 57-70% savings on Compute Engine in exchange for committing to pay for specific resources for 1 or 3 years. For identical, 24/7 predictable workloads over 3 years, a 3-year CUD is the most cost-effective choice.
Why A is incorrect:
Spot VMs are preemptible and can be terminated at any time. They are not suitable for stable, 24/7 workloads that must run continuously.
Why C is incorrect:
Sustained Use Discounts apply automatically, offering up to 30% off, but a 3-year CUD offers much deeper savings for a known long-term workload.
Why D is incorrect:
Moving to App Engine Flexible requires re-architecting the application to containers, which violates the requirement to not change the environment/machine types unnecessarily.

### Question 19
Correct Answer: C
Why C is correct:
Google Cloud allows you to dynamically increase the size of a Persistent Disk while the VM is running. You first increase the disk size at the infrastructure layer (via Cloud Console or CLI), and then you must log into the VM OS (Linux/Windows) to expand the file system to recognize the new space.
Why A is incorrect:
This process requires downtime and is unnecessary because live resizing is supported.
Why B is incorrect:
You do not need to stop the VM to resize a Persistent Disk.
Why D is incorrect:
Persistent disks *can* be resized dynamically (though they can only be increased in size, never decreased).

### Question 20
Correct Answer: B
Why B is correct:
Cloud Build triggers can be configured to watch a repository (like Cloud Source Repositories, GitHub, or Bitbucket) and automatically initiate a build pipeline (e.g., building a Docker image and pushing it) whenever changes are pushed to a specific branch.
Why A is incorrect:
Cloud Run hosts the containers; it does not build them from source automatically based on git events.
Why C is incorrect:
Compute Engine MIGs host VMs, not CI/CD pipelines.
Why D is incorrect:
While Cloud Functions can be triggered by some events, Cloud Build is the purpose-built Continuous Integration (CI) service for building container images.
