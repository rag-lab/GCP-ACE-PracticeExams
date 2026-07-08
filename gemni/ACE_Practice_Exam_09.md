# Google Cloud Associate Cloud Engineer (ACE) - Practice Exam 4

## Questions

### Question 1
You have a static website consisting of HTML, CSS, and images hosted in a Cloud Storage bucket, served via an External HTTP(S) Load Balancer. You want to reduce latency for global users and reduce egress costs. What should you enable on the Load Balancer?

A. Cloud NAT
B. Cloud Armor
C. Cloud CDN
D. Identity-Aware Proxy

### Question 2
You are migrating a legacy application that requires exactly 5 vCPUs and 20 GB of RAM. None of the predefined Compute Engine machine types match these exact specifications. What is the most cost-effective solution?

A. Choose the smallest predefined machine type that is larger than your requirements (e.g., 8 vCPUs, 32 GB RAM).
B. Create a Custom Machine Type with exactly 5 vCPUs and 20 GB of RAM.
C. Deploy the application to a Google Kubernetes Engine cluster and set resource requests.
D. Use a Sole-tenant node to define custom hardware.

### Question 3
Your team uses a Cloud Storage bucket to store critical architectural diagrams. Recently, a team member accidentally uploaded an older version of a file over a newer version, effectively destroying the new file. How can you prevent this from happening in the future without restricting write access?

A. Enable Object Versioning on the bucket.
B. Implement an Object Lifecycle rule to delete older objects.
C. Use a Retention Policy with a retention period of 1 year.
D. Change the IAM permissions to grant `roles/storage.objectViewer` only.

### Question 4
You have a web application running on Compute Engine VMs on a private network. You want to allow your remote employees to access this web application securely over the internet without using a traditional VPN. You also want to enforce access using Google identities. What should you configure?

A. Identity-Aware Proxy (IAP)
B. Cloud Interconnect
C. VPC Network Peering
D. Cloud Endpoints

### Question 5
You are designing an architecture for an IoT platform that will ingest millions of time-series sensor readings per second. The data requires high-throughput, low-latency writes and will be used for analytical dashboards. Which database is the best fit for this use case?

A. Cloud SQL
B. Cloud Spanner
C. Cloud Bigtable
D. Firestore

### Question 6
You are spinning up instances for a new machine learning project and attempt to create 20 VMs with NVIDIA T4 GPUs. You receive an error stating "Quota exceeded for quota metric 'GPUs'." What is the proper way to resolve this?

A. Change the zone to one that has unlimited GPUs.
B. Upgrade your Google Cloud Support plan.
C. Request a quota limit increase via the IAM & Admin > Quotas page in the Google Cloud Console.
D. Create multiple smaller projects to bypass the quota.

### Question 7
You have a Cloud Function that needs to write data to a Cloud SQL instance. The Cloud SQL instance has only a private IP address and is located in a VPC network. How do you enable the Cloud Function to communicate with the private database?

A. Enable public IP on the Cloud SQL instance.
B. Configure a Serverless VPC Access connector.
C. Set up Cloud NAT in the VPC.
D. Establish a Cloud VPN from the Cloud Function.

### Question 8
You are assigned to audit your company's Google Cloud IAM policies. You notice several users are assigned the primitive `roles/editor` role at the project level. According to Google Cloud security best practices, what should you do?

A. Leave them as is; `roles/editor` is the recommended role for developers.
B. Replace the primitive role with predefined or custom roles that grant only the specific permissions needed for their tasks.
C. Upgrade them to `roles/owner` to avoid permission errors during development.
D. Remove all IAM roles and manage permissions entirely via service account JSON keys.

### Question 9
You need to copy a local directory called `data-files` containing hundreds of nested folders and files to a Cloud Storage bucket named `my-company-archive`. Which command accomplishes this most efficiently?

A. `gsutil cp data-files gs://my-company-archive/`
B. `gcloud storage cp -r data-files/ gs://my-company-archive/`
C. `bq load gs://my-company-archive/ data-files`
D. `gcloud compute scp data-files gs://my-company-archive/`

### Question 10
You are running multiple microservices within a single Google Kubernetes Engine (GKE) cluster. You want to expose all these services to the public internet using a single External IP address, routing traffic to different services based on the URL path (e.g., `/api` and `/web`). Which Kubernetes resource should you configure?

A. LoadBalancer Service
B. NodePort Service
C. Ingress
D. ClusterIP Service

### Question 11
You need to ensure that every time a specific Compute Engine VM starts up, it automatically downloads the latest configuration file from a Cloud Storage bucket and restarts the local web server. How should you implement this?

A. Use a cron job inside the VM.
B. Configure an Instance Template with a rolling update policy.
C. Add a `startup-script` to the VM's custom metadata.
D. Use Cloud Scheduler to trigger a Cloud Function.

### Question 12
You have a private Compute Engine VM that does not have an external IP address. The VM needs to download security patches from an API hosted at `googleapis.com`. How can you allow this VM to reach Google's APIs securely without routing traffic over the public internet?

A. Assign a temporary external IP address to the VM.
B. Enable Private Google Access on the subnet where the VM resides.
C. Create a Cloud VPN connection to Google's public network.
D. Configure VPC Peering with the default network.

### Question 13
Your team is using Terraform to manage Google Cloud infrastructure. You need a secure, centralized place to store the Terraform state file so that multiple engineers can collaborate without corrupting the state. What is the recommended backend for Terraform on Google Cloud?

A. A shared Compute Engine VM with NFS.
B. Google Source Repositories.
C. Cloud Storage bucket with Object Versioning enabled.
D. Cloud SQL.

### Question 14
You deployed a non-critical, fault-tolerant batch processing job on Spot VMs (Preemptible instances). When Google Cloud needs the resources back, what exactly happens to your Spot VM?

A. The VM is paused, and its memory is written to disk.
B. The VM is sent an ACPI power-off signal, giving it 30 seconds to run a shutdown script before it is put into the TERMINATED state.
C. The VM is instantly deleted along with its boot disk.
D. The VM is migrated to a different zone transparently.

### Question 15
You manage a team of 50 developers whose members change frequently as contractors join and leave. You need to assign them viewer access to a specific Google Cloud project. What is the most operationally efficient way to manage their IAM permissions?

A. Grant the `roles/viewer` role individually to each user's email address in IAM.
B. Create a Google Group (e.g., `devs@company.com`), add the developers to the group, and grant the `roles/viewer` role to the group.
C. Create a shared Google account (e.g., `shared-dev@company.com`) and give them all the password.
D. Create a custom service account for the developers to impersonate.

### Question 16
Your company has a strict compliance requirement to retain all Cloud Audit Logs for 5 years. By default, Google Cloud retains these logs for only 400 days. How can you automate the long-term retention of these logs?

A. Manually download the logs as CSVs every month.
B. Create a Cloud Logging sink that routes the logs to a Cloud Storage bucket with a 5-year Retention Policy.
C. Create a Log-based metric to store the data in Cloud Monitoring indefinitely.
D. Upgrade your Cloud Logging tier to Enterprise to get 5-year retention natively.

### Question 17
You are designing a globally distributed banking application. The database backend must support fully relational schemas, standard SQL queries, ACID transactions, and must scale horizontally across multiple continents with 99.999% availability. Which database is appropriate?

A. Cloud SQL
B. Cloud Spanner
C. Cloud Bigtable
D. Firestore

### Question 18
You have 100 PB (Petabytes) of legacy data sitting in an air-gapped, on-premises data center with a very slow internet connection. You need to move this data to Cloud Storage. What is the only practical way to migrate this volume of data?

A. Storage Transfer Service
B. Dedicated Interconnect
C. Transfer Appliance
D. `gcloud storage cp`

### Question 19
Your financial services company has strict compliance regulations stating that your virtual machines cannot run on the same physical server hardware as other Google Cloud customers' virtual machines. How can you satisfy this requirement?

A. Deploy instances using the E2 machine family.
B. Use Shielded VMs.
C. Deploy the instances on Sole-tenant nodes.
D. Use Confidential VMs.

### Question 20
You are setting up a Highly Available (HA) Cloud VPN between your on-premises router and Google Cloud. You need the routes to update dynamically if a new subnet is created in either network, without manual intervention. Which Google Cloud service must be used alongside the VPN?

A. Cloud DNS
B. Cloud NAT
C. Cloud Router
D. VPC Peering

---

## Answer Key and Explanations

### Question 1
Correct Answer: C
Why C is correct:
Cloud CDN (Content Delivery Network) integrates with the External HTTP(S) Load Balancer to cache static content at Google's global edge locations. This drastically reduces latency for users and lowers egress costs since traffic is served from the edge rather than the backend buckets.
Why A is incorrect:
Cloud NAT is for allowing private internal VMs to access the outbound internet.
Why B is incorrect:
Cloud Armor provides DDoS protection and WAF capabilities; it does not cache content.
Why D is incorrect:
Identity-Aware Proxy secures applications by verifying user identity; it does not accelerate static content delivery.

### Question 2
Correct Answer: B
Why B is correct:
Google Cloud allows you to create Custom Machine Types, where you can specify exactly the number of vCPUs and amount of memory your workload needs. This is the most cost-effective option because you only pay for exactly what you use, avoiding overprovisioning.
Why A is incorrect:
Choosing a larger predefined type forces you to pay for unused compute resources.
Why C is incorrect:
Migrating to GKE just to solve a VM sizing issue introduces massive unnecessary complexity.
Why D is incorrect:
Sole-tenant nodes dedicate physical hardware to you, which is highly expensive and meant for strict compliance/licensing needs, not for right-sizing a single VM.

### Question 3
Correct Answer: A
Why A is correct:
Object Versioning in Cloud Storage keeps a history of an object whenever it is overwritten or deleted. If a file is accidentally overwritten, you can easily retrieve the previous version, protecting against human error.
Why B is incorrect:
Object Lifecycle rules delete or transition data based on age; they do not preserve overwritten data.
Why C is incorrect:
A Retention Policy prevents data from being deleted or overwritten entirely. The question specifies "without restricting write access" (users still need to be able to upload new versions).
Why D is incorrect:
Granting only `objectViewer` completely restricts write access, preventing the team from uploading anything.

### Question 4
Correct Answer: A
Why A is correct:
Identity-Aware Proxy (IAP) acts as a central authorization layer for applications accessed by HTTPS, allowing you to enforce context-aware access policies (like Google Workspace identities and groups) without requiring a VPN.
Why B is incorrect:
Cloud Interconnect is a physical network connection between an on-prem data center and Google Cloud.
Why C is incorrect:
VPC Network Peering connects internal Google Cloud VPCs.
Why D is incorrect:
Cloud Endpoints is an API management system, not a zero-trust proxy for remote employee web access.

### Question 5
Correct Answer: C
Why C is correct:
Cloud Bigtable is a fully managed, scalable NoSQL wide-column database ideal for low-latency, high-throughput workloads like IoT time-series data, operational analytics, and financial data processing.
Why A is incorrect:
Cloud SQL is a relational database designed for transactional (OLTP) workloads; it struggles with "millions of writes per second."
Why B is incorrect:
Cloud Spanner is a globally consistent relational database. While scalable, Bigtable is the designated service for raw, massive-scale IoT time-series ingestion.
Why D is incorrect:
Firestore is a NoSQL document database optimized for mobile/web app state, not massive high-throughput IoT telemetry.

### Question 6
Correct Answer: C
Why C is correct:
Google Cloud enforces quotas on resources (like GPUs, CPUs, or IP addresses) to prevent accidental runaway costs. To exceed the default limit, you must submit a Quota Limit Increase request via the Google Cloud Console.
Why A is incorrect:
Quotas are usually regional or global. Switching zones within a region doesn't bypass regional quotas, and finding an "unlimited" zone is not a real concept.
Why B is incorrect:
Support plans do not dictate quota limits. Free/basic support can still request quota increases.
Why D is incorrect:
Creating multiple projects to bypass quotas is a violation of Terms of Service and an architectural anti-pattern.

### Question 7
Correct Answer: B
Why B is correct:
Serverless VPC Access connectors allow serverless environments (like Cloud Functions, Cloud Run, and App Engine) to connect directly to your VPC network, enabling them to communicate securely with internal resources like private Cloud SQL instances using internal IP addresses.
Why A is incorrect:
Enabling a public IP exposes the database to the internet, which violates the security posture of keeping it private.
Why C is incorrect:
Cloud NAT allows VPC resources to access the *external* internet; it does not allow external serverless resources to access the *internal* VPC.
Why D is incorrect:
Cloud VPN is for connecting external corporate networks, not internal Google serverless products.

### Question 8
Correct Answer: B
Why B is correct:
Primitive roles (`owner`, `editor`, `viewer`) provide excessively broad permissions across all services in a project. Security best practices dictate using the Principle of Least Privilege by replacing primitive roles with predefined or custom roles tailored to exact job functions.
Why A is incorrect:
Primitive roles are strongly discouraged for production or active development environments due to their massive scope.
Why C is incorrect:
Upgrading to `roles/owner` makes the security situation even worse, granting billing access and IAM control.
Why D is incorrect:
Using service account JSON keys for human users is a massive security risk and an anti-pattern.

### Question 9
Correct Answer: B
Why B is correct:
The `gcloud storage cp` (or the older `gsutil cp`) command with the `-r` (recursive) flag is the correct way to upload an entire directory and its contents to Cloud Storage.
Why A is incorrect:
Without the `-r` flag, the command will fail when attempting to copy a directory.
Why C is incorrect:
`bq load` is for loading data into BigQuery, not copying files to Cloud Storage.
Why D is incorrect:
`gcloud compute scp` is used to copy files between your local machine and a Compute Engine VM, not Cloud Storage.

### Question 10
Correct Answer: C
Why C is correct:
A Kubernetes Ingress is an API object that manages external access to multiple services in a cluster. It provides Layer 7 (HTTP/HTTPS) routing, allowing you to use a single external IP and route traffic to different backend services based on the URL path.
Why A is incorrect:
A LoadBalancer Service provisions a separate Layer 4 external load balancer (and IP) for *each* individual service, which is inefficient and expensive.
Why B is incorrect:
NodePort opens a port on every node's IP, which is not suitable for single-IP public internet routing.
Why D is incorrect:
ClusterIP is internal only.

### Question 11
Correct Answer: C
Why C is correct:
Custom metadata `startup-script` (or `startup-script-url`) allows you to define a script that runs natively as root every time the VM boots or restarts. This is the exact feature designed for bootstrapping instances.
Why A is incorrect:
A cron job runs on a schedule (e.g., every 5 minutes), not specifically triggered by the boot process.
Why B is incorrect:
An Instance Template update policy is used for MIGs to update images, not to run dynamic configuration pulls on boot.
Why D is incorrect:
Cloud Scheduler triggers on a time schedule, not when a specific VM boots.

### Question 12
Correct Answer: B
Why B is correct:
Private Google Access allows instances that only have private internal IP addresses to reach the external IP addresses of Google APIs and services (like Cloud Storage, BigQuery, or specific Google APIs) by routing the traffic internally through Google's backbone.
Why A is incorrect:
Assigning an external IP violates the security requirement to keep the VM private.
Why C is incorrect:
Cloud VPN connects to on-prem networks, not to Google APIs.
Why D is incorrect:
VPC Peering connects to other VPCs, not to Google's public API endpoints.

### Question 13
Correct Answer: C
Why C is correct:
The standard, secure, and highly available best practice for storing Terraform state in Google Cloud is to use a Cloud Storage bucket backend. Enabling Object Versioning ensures that previous state files can be recovered in case of corruption.
Why A is incorrect:
A shared VM with NFS creates a single point of failure and operational overhead.
Why B is incorrect:
Git repositories (like Cloud Source Repositories) should store Terraform *code*, not Terraform *state files*, which often contain sensitive secrets in plain text.
Why D is incorrect:
While Cloud SQL *could* technically act as a Postgres backend, Cloud Storage is the vastly cheaper, simpler, and native recommendation.

### Question 14
Correct Answer: B
Why B is correct:
When Google Cloud needs to preempt a Spot VM (or older Preemptible VM), it sends an ACPI power-off signal to the OS. You have a 30-second window to run an optional shutdown script. After 30 seconds, the instance is transitioned to the `TERMINATED` state (it is not deleted).
Why A is incorrect:
Spot VMs are stopped, not "paused" to memory (Suspend/Resume is a different feature).
Why C is incorrect:
The VM is stopped, not instantly deleted. The boot disk and configuration remain.
Why D is incorrect:
Live migration happens to standard VMs during maintenance. Spot VMs are simply preempted, never live-migrated.

### Question 15
Correct Answer: B
Why B is correct:
When managing permissions for a team, best practice is to bind IAM roles to a Google Group. You then add or remove members from the Google Group. This decouples IAM policy management from personnel management, preventing policy bloat and making onboarding/offboarding trivial.
Why A is incorrect:
Managing individual emails creates massive IAM policy lists and is an operational nightmare for a fluctuating team.
Why C is incorrect:
Sharing passwords is a severe security violation that breaks auditability and non-repudiation.
Why D is incorrect:
Human developers should use their own user identities, not impersonate service accounts for basic console viewing access.

### Question 16
Correct Answer: B
Why B is correct:
To achieve long-term retention of logs, you create a Log Sink in Cloud Logging that exports the logs to a Cloud Storage bucket. You can configure a Retention Policy on that bucket to guarantee the logs cannot be deleted for 5 years, meeting compliance rules.
Why A is incorrect:
Manual downloads are not automated and are prone to human error and tampering.
Why C is incorrect:
Log-based metrics extract numerical data (like counting errors); they do not store the actual log text/payload indefinitely.
Why D is incorrect:
While custom retention exists in Logging, storing large volumes of audit logs in Cloud Storage is vastly more cost-effective for compliance archival than keeping them hot in Log Analytics for 5 years.

### Question 17
Correct Answer: B
Why B is correct:
Cloud Spanner is Google Cloud's enterprise-grade, globally distributed, strongly consistent relational database. It is the only service that provides standard SQL, relational schemas, and ACID transactions while scaling horizontally across continents with up to 99.999% SLA.
Why A is incorrect:
Cloud SQL is regional and scales vertically; it cannot scale writes horizontally across multiple continents.
Why C is incorrect:
Cloud Bigtable is NoSQL and does not support relational schemas or standard SQL.
Why D is incorrect:
Firestore is a NoSQL document database.

### Question 18
Correct Answer: C
Why C is correct:
Transfer Appliance is a high-capacity storage server that Google ships to your data center. You load your data onto it locally, ship it back, and Google uploads it to Cloud Storage. It is designed precisely for massive datasets (PB scale) or very slow/air-gapped networks.
Why A is incorrect:
Storage Transfer Service runs over the network. 100 PB over a "very slow internet connection" would take decades.
Why B is incorrect:
Dedicated Interconnect requires time to provision physical fiber, and an air-gapped network by definition has no external connections.
Why D is incorrect:
`gcloud storage cp` runs over the internet and would fail/timeout on 100 PB.

### Question 19
Correct Answer: C
Why C is correct:
Sole-tenant nodes are dedicated physical Compute Engine servers designed for your exclusive use. Your VMs run on hardware completely isolated from other Google Cloud customers, meeting strict compliance and licensing requirements.
Why A is incorrect:
The E2 family runs on multi-tenant hardware.
Why B is incorrect:
Shielded VMs protect against rootkits and boot-level malware; they still run on shared multi-tenant hardware.
Why D is incorrect:
Confidential VMs encrypt data in use (in memory) to prevent anyone (even Google) from viewing it, but they still run on shared hardware.

### Question 20
Correct Answer: C
Why C is correct:
Cloud Router enables dynamic routing using BGP (Border Gateway Protocol) for your VPC networks. When used with HA VPN, it automatically learns and advertises subnet routes between your Google Cloud VPC and your on-premises network.
Why A is incorrect:
Cloud DNS handles name resolution, not IP routing.
Why B is incorrect:
Cloud NAT translates internal IPs to public IPs for internet access.
Why D is incorrect:
VPC Peering connects two Google Cloud VPCs, not an on-premises network via VPN.
