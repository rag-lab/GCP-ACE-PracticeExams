# Google Cloud Associate Cloud Engineer
# Practice Exam 09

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

Your organization wants to enforce a policy that prevents all projects under the `finance` folder from creating resources outside the `us-central1` and `us-east1` regions. Which Google Cloud feature should you use?

A. VPC firewall rules applied at the organization level  
B. Organization Policy Service with the `gcp.resourceLocations` constraint  
C. IAM Conditions attached to roles in the `finance` folder  
D. A Cloud Monitoring alert that triggers when out-of-region resources are detected  

---

### Question 2
*[Medium]*

A company is setting up its Google Cloud environment for the first time. They need to ensure that all new projects automatically inherit a set of approved billing budgets and organizational policies. What is the correct order of steps to implement this?

A. Create projects → Apply organizational policies → Link to billing account → Set budgets  
B. Create an Organization resource → Create folders → Set organizational policies → Create projects linked to billing  
C. Create a billing account → Create projects → Apply IAM roles → Set organizational policies  
D. Create projects → Create folders → Move projects into folders → Apply organizational policies  

---

### Question 3
*[Medium]*

Your security team requires that all administrative actions performed on Google Cloud resources be traceable to individual human users—not shared service accounts. Users currently authenticate with corporate Active Directory. Which solution satisfies this requirement with minimal additional infrastructure?

A. Create individual Google accounts for each employee and grant IAM roles directly  
B. Configure Cloud Identity with automated user provisioning via SCIM from Active Directory, and require users to log in with their corporate credentials using Workforce Identity Federation  
C. Create one shared Google account and distribute credentials to administrators  
D. Use a single service account with the `roles/owner` role and log all access via Cloud Audit Logs  

---

### Question 4
*[Hard]*

A startup recently exceeded its default quota for `CPUS_ALL_REGIONS` in their Google Cloud project. Their auto-scaling managed instance group cannot launch new instances during a peak traffic event. What is the correct immediate course of action?

A. Delete unused Compute Engine instances to free up quota, then re-trigger autoscaling  
B. Create a new project and migrate the managed instance group to obtain a fresh default quota  
C. Navigate to the **Quotas** page in the Cloud Console, filter for `CPUS_ALL_REGIONS`, and submit a quota increase request with business justification  
D. Contact your VPC administrator to expand the subnet IP range, which will automatically increase CPU quota  

---

## Section 2: Planning and Implementing a Cloud Solution

---

### Question 5
*[Easy]*

A development team needs to run a containerized web application that scales automatically to zero when there is no traffic and back up instantly when requests arrive. The team does not want to manage any server infrastructure. Which Google Cloud compute option is most appropriate?

A. Compute Engine with a managed instance group  
B. Google Kubernetes Engine (GKE) Autopilot  
C. Cloud Run  
D. Bare Metal Solution  

---

### Question 6
*[Medium]*

A data engineering team ingests large files (50–200 GB each) from an on-premises FTP server into Cloud Storage every night. The files must be encrypted in transit and at rest. Which combination of services provides the most operationally efficient solution?

A. `gsutil cp` run manually from a local machine each night  
B. Storage Transfer Service configured with a transfer job pointing to the on-premises SFTP server, using customer-managed encryption keys (CMEK) on the destination bucket  
C. A Dataflow pipeline that reads from FTP and writes to Cloud Storage  
D. BigQuery Data Transfer Service scheduled to pull files via HTTP  

---

### Question 7
*[Medium]*

Your company runs a three-tier web application. The frontend tier must be reachable from the public internet. The application and database tiers must only communicate with each other via private IP and must not be directly reachable from the internet. Which VPC design meets these requirements?

A. Place all tiers in a single subnet and use firewall rules to restrict inbound internet traffic to only the frontend  
B. Use a Shared VPC with a separate host project and three service projects, one per tier  
C. Create three separate VPCs, one per tier, and connect them with VPC Network Peering; apply ingress firewall rules to allow only frontend-to-application and application-to-database traffic  
D. Place the frontend in a public subnet and the application and database tiers in subnets with no external IP addresses; use Cloud NAT for outbound-only internet access for patching; restrict inter-tier traffic with VPC firewall rules  

---

### Question 8
*[Hard]*

A financial services company requires a relational database that can handle globally distributed transactions with strong consistency (ACID), auto-sharding, and 99.999% availability SLA without application-side sharding logic. Which Google Cloud database service best meets these requirements?

A. Cloud SQL for PostgreSQL with read replicas in multiple regions  
B. AlloyDB for PostgreSQL with regional clusters  
C. Cloud Spanner  
D. Bigtable with multi-cluster replication  

---

### Question 9
*[Medium]*

You are deploying a new microservice to GKE. The service requires access to a Cloud Storage bucket and must follow the principle of least privilege. What is the recommended approach?

A. Mount a service account key JSON file as a Kubernetes Secret and set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable  
B. Grant the GKE node pool's default service account `roles/storage.objectAdmin` on all buckets  
C. Create a dedicated IAM service account with `roles/storage.objectViewer` on the specific bucket, and bind it to a Kubernetes Service Account using Workload Identity Federation  
D. Configure the Cloud Storage bucket to allow `allUsers` read access and rely on VPC firewall rules to restrict access to the GKE node IP range  

---

### Question 10
*[Hard]*

Your team is deploying infrastructure using Terraform and wants changes to be automatically applied when code is merged to the main branch in your source repository. The deployment pipeline runs on Cloud Build. Which approach follows Google Cloud best practices for managing Terraform state and least-privilege execution?

A. Store the Terraform state file in the Cloud Build workspace directory; grant Cloud Build's service account `roles/owner` on the project  
B. Store the Terraform state file in a versioned Cloud Storage bucket; grant Cloud Build's service account only the specific IAM roles required to manage the resources defined in the Terraform configuration  
C. Store the Terraform state file in a Git repository alongside the code; grant Cloud Build's service account `roles/editor` on the project  
D. Use a local Terraform backend; run `terraform apply` from a developer's workstation after each merge  

---

## Section 3: Ensuring the Successful Operation of a Cloud Solution

---

### Question 11
*[Easy]*

You need to connect to a Compute Engine instance that has no external IP address and is located in a private subnet. SSH must not be exposed to the public internet. Which method should you use?

A. Assign a temporary external IP address, SSH in, then remove it  
B. Use the `gcloud compute ssh` command with the `--tunnel-through-iap` flag to connect via Identity-Aware Proxy  
C. Set up a bastion host with a public IP and SSH from it into the private instance  
D. Enable OS Login and use a public SSH key stored in your Google account  

---

### Question 12
*[Medium]*

A GKE cluster is running a stateful application using a StatefulSet. You need to scale the application horizontally based on a custom metric published to Cloud Monitoring. Which Kubernetes feature should you configure?

A. Cluster Autoscaler, configured to watch the custom metric  
B. Vertical Pod Autoscaler (VPA), with the custom metric as the target  
C. Horizontal Pod Autoscaler (HPA) with a Custom Metrics adapter backed by Cloud Monitoring  
D. GKE Autopilot automatic scaling, which handles all Pod scaling automatically  

---

### Question 13
*[Medium]*

You have a Cloud Run service currently receiving 100% of traffic on revision `v2`. You want to deploy revision `v3` and gradually shift traffic, sending 10% to `v3` while keeping 90% on `v2` to validate the new version before full rollout. Which command achieves this?

A. `gcloud run services update-traffic my-service --to-revisions=v3=100`  
B. `gcloud run deploy my-service --revision-suffix=v3 --no-traffic`  
C. `gcloud run services update-traffic my-service --to-revisions=v2=90,v3=10`  
D. `gcloud run services replace --traffic v3=10`  

---

### Question 14
*[Hard]*

Your team manages a large Cloud Storage bucket containing user-uploaded images. Images are accessed frequently for the first 30 days after upload, rarely between days 31–90, and almost never after 90 days. You want to minimize storage costs automatically without changing the application code. What should you configure?

A. Write a Cloud Run function triggered daily to move objects between storage classes using `gsutil rewrite`  
B. Set an Object Lifecycle Management policy on the bucket with two rules: transition to Nearline after 30 days and to Coldline after 90 days  
C. Manually move objects to Archive storage after 90 days using a scheduled Cloud Scheduler job and Cloud Run  
D. Create separate buckets for each storage class and use application logic to upload to the appropriate bucket based on object age  

---

### Question 15
*[Medium]*

A production Cloud SQL for PostgreSQL instance is experiencing intermittent slow queries. You need to identify which queries are consuming the most resources. Which combination of tools is most appropriate?

A. Enable Cloud Logging → export logs to BigQuery → write manual SQL queries to find slow statements  
B. Use Cloud SQL Query Insights and the index advisor to identify slow and high-CPU queries, then review the Cloud Monitoring dashboard for database metrics  
C. SSH into the Cloud SQL instance directly and review PostgreSQL's `pg_stat_statements` view  
D. Enable Cloud Trace on the Cloud SQL instance to capture per-query latency traces  

---

### Question 16
*[Hard]*

You are responsible for monitoring a multi-project GCP environment. You need to create a single dashboard that shows CPU utilization across all Compute Engine instances in all projects, and you want to receive an alert when any instance exceeds 85% CPU for more than 5 minutes. The projects belong to the same organization. What is the most efficient setup?

A. Deploy a Cloud Monitoring workspace in each project and create identical dashboards and alert policies in every project individually  
B. Create a metrics-scoped monitoring project (a "metrics scope") that monitors all target projects, then build a unified dashboard and alert policy in that scoped project  
C. Export all Compute Engine metrics to BigQuery and use Looker Studio to build a dashboard with scheduled query-based alerts  
D. Install the Ops Agent on every Compute Engine instance and configure it to push metrics directly to a central Cloud Pub/Sub topic for processing  

---

## Section 4: Configuring Access and Security

---

### Question 17
*[Easy]*

A developer needs to list and read objects in a specific Cloud Storage bucket but must not be able to write, delete, or modify objects. Which predefined IAM role should you grant at the bucket level?

A. `roles/storage.admin`  
B. `roles/storage.objectCreator`  
C. `roles/storage.objectViewer`  
D. `roles/storage.legacyBucketReader`  

---

### Question 18
*[Medium]*

Your security policy requires that a specific external vendor have temporary, time-limited access to a BigQuery dataset for a one-time audit. The vendor has a Google Workspace account. After the audit period, access must be automatically revoked without any manual intervention. Which approach satisfies this requirement?

A. Add the vendor's account to a Google Group with `roles/bigquery.dataViewer`, then remove them from the group after the audit  
B. Grant `roles/bigquery.dataViewer` directly to the vendor's account with an IAM Condition using a `request.time` attribute to set an expiry date  
C. Create a service account, download a JSON key, and share it with the vendor with instructions to delete it after the audit  
D. Grant `roles/bigquery.admin` to the vendor's account so they have full access during the audit, and then remove the role manually afterward  

---

### Question 19
*[Hard]*

A GKE workload running in namespace `payments` needs to read secrets from Secret Manager without storing any long-lived credentials in the cluster. The cluster is running on GKE with Workload Identity Federation enabled. Which sequence of steps is correct?

A. Create a Kubernetes Service Account (KSA) in the `payments` namespace → Create an IAM Service Account (GSA) → Grant the GSA `roles/secretmanager.secretAccessor` → Annotate the KSA to impersonate the GSA → Configure the Pod to use the KSA  
B. Create a Kubernetes Service Account (KSA) → Download a JSON key for a GSA → Store the JSON key as a Kubernetes Secret → Mount the Secret as an environment variable in the Pod  
C. Grant the GKE node pool's service account `roles/secretmanager.secretAccessor` on all secrets → No further configuration required  
D. Enable Workload Identity → Create an IAM Condition on the GSA that restricts access to the GKE cluster's IP range  

---

### Question 20
*[Hard]*

Your organization's security team has asked you to ensure that no service account in any project can create or upload service account keys, as part of a zero-trust posture. Individual project owners should not be able to override this setting. Which is the correct approach?

A. Create a custom IAM role in every project that excludes `iam.serviceAccountKeys.create` and assign it to all users  
B. Apply an Organization Policy constraint (`iam.disableServiceAccountKeyCreation`) at the organization node to prevent key creation across all projects and folders  
C. Enable VPC Service Controls and add `iam.googleapis.com` to a service perimeter that blocks external key creation  
D. Configure a Cloud Monitoring alert that triggers when a new service account key is created and automatically deletes it using a Cloud Run function  

---

---

# Answer Key and Explanations

---

## Question 1

**Correct Answer: B**

**Why B is correct:**  
The Organization Policy Service provides centralized, enforceable guardrails across an entire resource hierarchy. The `gcp.resourceLocations` constraint restricts which regions and zones resources can be deployed to. Applied at the `finance` folder level, it propagates to all child projects and cannot be overridden by project owners without the `orgpolicy.policy.set` permission at that node.

**Why A is incorrect:**  
VPC firewall rules control network traffic flow (layer 3/4), not resource creation location. A firewall rule cannot prevent a user from creating a Cloud SQL instance in an unauthorized region.

**Why C is incorrect:**  
IAM Conditions can restrict *when* or *from where* a principal can take an action based on attributes like date or resource name, but they are not designed to enforce geographic resource placement policies across an entire folder hierarchy in the same declarative, inherited way Organization Policy constraints are.

**Why D is incorrect:**  
A Cloud Monitoring alert is a reactive, detective control. By the time the alert fires, the out-of-region resource already exists. Organization Policy is a preventive control that blocks non-compliant resource creation before it happens.

---

## Question 2

**Correct Answer: B**

**Why B is correct:**  
Google Cloud resource hierarchy flows from Organization → Folders → Projects. The correct sequence is to first establish the Organization resource (created automatically when a Cloud Identity or Google Workspace domain is verified), create folders to group projects logically, set organizational policies at the appropriate folder or organization node (they inherit downward), and then create projects linked to a billing account. This ensures policies are in place before projects are created.

**Why A is incorrect:**  
Creating projects before establishing the folder structure and policies means projects exist without the inherited governance controls. Policies applied after project creation are valid, but this is not the recommended setup sequence for a greenfield environment.

**Why C is incorrect:**  
Creating a billing account first is possible but does not address the requirement of automatically inheriting policies. This sequence also skips the critical step of establishing the folder hierarchy before project creation.

**Why D is incorrect:**  
Moving projects into folders after they are created is possible, but organizational policies are best applied *before* project creation to ensure inherited policies are active from day one. This sequence also does not guarantee automatic inheritance at the time of project creation.

---

## Question 3

**Correct Answer: B**

**Why B is correct:**  
Workforce Identity Federation allows external identity providers (like Active Directory via SAML or OIDC) to authenticate users to Google Cloud without requiring a separate Google account. Combined with Cloud Identity and SCIM-based automated provisioning, it ensures individual human users authenticate with their existing corporate credentials. Cloud Audit Logs then records actions tied to each individual's identity, satisfying the traceability requirement.

**Why A is incorrect:**  
Creating separate Google accounts is possible but violates the principle of using existing corporate credentials and creates an identity management problem (two sets of credentials per user, complex lifecycle management when employees leave).

**Why C is incorrect:**  
A shared Google account fundamentally violates the traceability requirement. Audit logs would show actions taken by a shared account, not an individual user, making it impossible to attribute actions to specific people.

**Why D is incorrect:**  
Using a single service account with `roles/owner` is the worst possible approach: no individual traceability, excessive permissions (`roles/owner` violates least privilege), and service accounts are intended for application workloads, not human administrators.

---

## Question 4

**Correct Answer: C**

**Why C is correct:**  
Google Cloud quotas are project-level limits that can be increased via the Quotas page in the Cloud Console or via the Cloud Quotas API. When a quota is exceeded, you must submit a formal quota increase request, providing business justification. Google's quota team typically responds within 24–48 hours, though urgent requests can be expedited. This is the correct and only direct path to resolving a quota exhaustion issue.

**Why A is incorrect:**  
Deleting instances frees up *used* quota (current usage), which may temporarily allow autoscaling to resume—but only until usage hits the quota ceiling again during the next peak. This is a workaround, not a solution, and it causes service disruption.

**Why B is incorrect:**  
Creating a new project gives a fresh default quota, but migrating a managed instance group and all associated resources to a new project is operationally complex, risky during an active incident, and does not resolve the underlying quota limitation on the original project.

**Why D is incorrect:**  
Subnet IP address ranges and CPU quotas are entirely independent. Expanding a subnet allows more VM *IP addresses* to be allocated from that subnet, but it has absolutely no effect on the Compute Engine CPU quota, which is a separate, project-level resource limit.

---

## Question 5

**Correct Answer: C**

**Why C is correct:**  
Cloud Run is a fully managed serverless platform that automatically scales containers down to zero when there is no traffic and scales up instantly on demand. It is designed specifically for HTTP-driven workloads where the team does not want to manage infrastructure, nodes, or cluster configuration.

**Why A is incorrect:**  
Compute Engine with a managed instance group (MIG) does support autoscaling, but it does not scale to zero—a minimum of one instance is always running (unless explicitly configured as a preview feature). It also requires significant infrastructure management (OS, patching, network configuration).

**Why B is incorrect:**  
GKE Autopilot manages node infrastructure automatically, but it still runs a Kubernetes cluster that does not scale to zero between requests in the same way Cloud Run does. It is better suited for complex multi-service workloads that need Kubernetes features.

**Why D is incorrect:**  
Bare Metal Solution is used for specialized workloads that require direct hardware access (e.g., Oracle databases requiring specific hardware). It is the opposite of the serverless, zero-management solution required here.

---

## Question 6

**Correct Answer: B**

**Why B is correct:**  
Storage Transfer Service is the purpose-built Google Cloud service for large-scale, scheduled data transfers into Cloud Storage. It supports SFTP (secure FTP) as a source, handles encryption in transit natively, and can be configured to write to a bucket using CMEK for encryption at rest. It is fully managed, requires no compute resources, and is ideal for recurring nightly transfers.

**Why A is incorrect:**  
Running `gsutil cp` manually is operationally inefficient, error-prone, not scheduled, and relies on a developer being available every night. It is not suitable for a production recurring transfer workflow.

**Why C is incorrect:**  
Dataflow is designed for data *transformation* pipelines, not file transfers. While it could technically be used, it is over-engineered for a straightforward file copy task and would require custom pipeline code and incur higher costs.

**Why D is incorrect:**  
BigQuery Data Transfer Service is designed to move data from SaaS applications (Google Ads, YouTube, etc.) and other cloud data warehouses *into BigQuery*—not to move files from FTP servers into Cloud Storage. It is the wrong service for this use case.

---

## Question 7

**Correct Answer: D**

**Why D is correct:**  
This architecture correctly isolates tiers: the frontend has an external IP and is exposed to the internet through firewall rules allowing inbound HTTP/HTTPS; the application and database tiers have no external IPs (no way to route inbound internet traffic to them), use only private RFC 1918 IP addresses for inter-tier communication, and use Cloud NAT for outbound-only internet access (e.g., for OS patches). VPC firewall rules enforce which tier can communicate with which. This is the standard Google Cloud three-tier architecture pattern.

**Why A is incorrect:**  
Placing all tiers in a single subnet and relying solely on firewall rules can work but is not a defense-in-depth design. If a firewall rule is misconfigured, the database tier could be exposed. Subnets do not provide isolation between instances in the same subnet, and "public subnet" is not a formal concept in GCP (isolation comes from external IP assignment and firewall rules). This answer lacks the structural isolation of removing external IPs from inner tiers.

**Why B is incorrect:**  
Shared VPC is used to share network resources across multiple projects under the same organization—it is an administrative and billing isolation mechanism, not a security tier isolation mechanism. Using three Shared VPC service projects does not inherently prevent the database tier from being accessible from the internet.

**Why C is incorrect:**  
Using three separate VPCs connected by VPC Network Peering would work for tier isolation, but it is unnecessarily complex. VPC peering is non-transitive (if VPC-A peers with VPC-B and VPC-B peers with VPC-C, VPC-A cannot reach VPC-C), which could break the three-tier communication flow. Single VPC with private subnets and firewall rules is the standard and simpler recommended approach.

---

## Question 8

**Correct Answer: C**

**Why C is correct:**  
Cloud Spanner is Google's globally distributed, horizontally scalable relational database that provides ACID transactions across regions, automatic sharding (no application-side sharding required), and a 99.999% availability SLA for multi-region configurations. It is specifically designed for the requirements described: globally distributed, strongly consistent, relational workloads.

**Why A is incorrect:**  
Cloud SQL for PostgreSQL with read replicas provides high availability within a region (or cross-region with external replicas), but it does not provide automatic sharding or the 99.999% multi-region SLA. Write scaling is limited to a single primary instance, requiring application-side sharding for very large workloads.

**Why B is incorrect:**  
AlloyDB for PostgreSQL offers superior performance for analytical and transactional workloads compared to standard Cloud SQL and provides a regional 99.99% SLA, but it does not offer the global distribution, automatic sharding, or 99.999% multi-region SLA that Spanner provides.

**Why D is incorrect:**  
Bigtable is a NoSQL wide-column database optimized for high-throughput, low-latency workloads on massive datasets (time series, IoT, analytics). It does not support SQL, ACID transactions across rows in the relational sense, or relational joins, making it inappropriate for a transactional financial services use case.

---

## Question 9

**Correct Answer: C**

**Why C is correct:**  
Workload Identity Federation for GKE (formerly Workload Identity) is the recommended and most secure approach for granting GKE workloads access to Google Cloud services. It eliminates the need for static service account key files. The pattern is: create an IAM Service Account (GSA) with only the required permissions on the specific bucket, create a Kubernetes Service Account (KSA), and annotate the KSA to impersonate the GSA. Pods using the KSA automatically receive short-lived credentials. This follows the principle of least privilege with no long-lived secrets.

**Why A is incorrect:**  
Mounting a service account key JSON file as a Kubernetes Secret is an anti-pattern that Google explicitly discourages. JSON keys are long-lived, can be exfiltrated if the Secret is compromised, are difficult to rotate, and represent a significant security risk. This approach was common before Workload Identity was available but should not be used in new deployments.

**Why B is incorrect:**  
Granting `roles/storage.objectAdmin` to the *node pool's default service account* violates least privilege on two levels: (1) `objectAdmin` grants write and delete permissions in addition to read, which is more than the workload requires; and (2) granting permissions at the node pool level means *all* workloads on those nodes inherit the same permissions, not just the specific microservice.

**Why D is incorrect:**  
Making a Cloud Storage bucket public (`allUsers`) to avoid authentication is a severe security misconfiguration. Even with VPC firewall rules restricting network access, the bucket would be publicly accessible via direct HTTPS requests from any IP address. Firewall rules protect VM network interfaces, not Cloud Storage APIs.

---

## Question 10

**Correct Answer: B**

**Why B is correct:**  
A versioned Cloud Storage bucket as a Terraform remote backend is the Google Cloud best practice. Versioning protects against accidental state file corruption or deletion. The Cloud Build service account should be granted only the specific IAM roles it needs to create the exact resources defined in the Terraform configuration—not blanket `roles/editor` or `roles/owner`. This follows the principle of least privilege for CI/CD pipelines.

**Why A is incorrect:**  
The Cloud Build workspace directory is ephemeral—it is destroyed after each build. Storing the Terraform state file there would cause Terraform to lose all knowledge of managed resources after each run, leading to duplicate resource creation on subsequent runs. Granting `roles/owner` also violates least privilege.

**Why C is incorrect:**  
Storing the Terraform state file in a Git repository exposes sensitive resource metadata (including potential secrets stored as Terraform outputs) to anyone with repository access. It also causes merge conflicts when multiple pipelines run simultaneously. `roles/editor` still violates least privilege.

**Why D is incorrect:**  
Running `terraform apply` manually from a developer's workstation after a code merge defeats the purpose of CI/CD automation, introduces human error, is not reproducible, and breaks the principle that infrastructure changes should be applied through a controlled, auditable pipeline.

---

## Question 11

**Correct Answer: B**

**Why B is correct:**  
Identity-Aware Proxy (IAP) TCP forwarding allows you to SSH into a Compute Engine instance that has no external IP address by tunneling the connection through Google's infrastructure. The `gcloud compute ssh --tunnel-through-iap` flag establishes this tunnel. Access is authenticated and authorized by IAP (requiring the `roles/iap.tunnelResourceAccessor` IAM role), so SSH is never exposed to the public internet. This is the recommended Google Cloud approach for secure administrative access to private instances.

**Why A is incorrect:**  
Assigning a temporary external IP is a security risk: the instance is briefly exposed to the internet, the action requires remembering to remove the IP afterward (human error risk), and it is operationally cumbersome. It is not a recommended practice.

**Why C is incorrect:**  
A bastion host (jump host) is a valid legacy pattern, but it introduces additional infrastructure to maintain, patch, and secure. It also exposes an SSH port on the bastion's public IP to the internet. IAP TCP forwarding is the modern, Google-recommended alternative that eliminates the need for a bastion host.

**Why D is incorrect:**  
OS Login manages SSH key authorization (mapping SSH keys to IAM identities) and is often used *together* with IAP tunnel access, but OS Login alone does not solve the connectivity problem. If the instance has no external IP, you still cannot reach it from the internet with a public SSH key. A mechanism to *reach* the instance (like IAP) is still required.

---

## Question 12

**Correct Answer: C**

**Why C is correct:**  
The Horizontal Pod Autoscaler (HPA) scales the number of Pod replicas in a StatefulSet (or Deployment) based on metrics. For custom metrics from Cloud Monitoring, you deploy a Custom Metrics Adapter (such as the `gke-custom-metrics-adapter`) which implements the Kubernetes Custom Metrics API. The HPA is then configured to target this custom metric. This is the standard Kubernetes pattern for scaling on application-specific signals.

**Why A is incorrect:**  
The Cluster Autoscaler scales the number of *nodes* in a GKE node pool based on pending Pod scheduling constraints, not based on custom application metrics. It does not watch arbitrary Cloud Monitoring metrics.

**Why B is incorrect:**  
The Vertical Pod Autoscaler (VPA) adjusts *CPU and memory resource requests* of individual Pods (vertical scaling—making Pods bigger), not the number of replicas (horizontal scaling). It is not the right tool for scaling a stateful application in response to custom metrics.

**Why D is incorrect:**  
GKE Autopilot does handle Pod scaling, but it still uses HPA/VPA under the hood. More importantly, "Autopilot automatic scaling" does not autonomously watch custom Cloud Monitoring metrics—you still need to configure an HPA with a custom metrics adapter. Additionally, the question specifies the cluster is already running (not necessarily on Autopilot), and the answer is specific to the autoscaling feature, not the cluster mode.

---

## Question 13

**Correct Answer: C**

**Why C is correct:**  
The `gcloud run services update-traffic` command with the `--to-revisions` flag allows precise traffic splitting between named revisions. `--to-revisions=v2=90,v3=10` sends 90% of traffic to revision `v2` and 10% to revision `v3`, exactly implementing a canary deployment. Percentages must sum to 100.

**Why A is incorrect:**  
`--to-revisions=v3=100` would send 100% of traffic to `v3` immediately—a full cutover, not a gradual 10% canary rollout.

**Why B is incorrect:**  
`gcloud run deploy my-service --revision-suffix=v3 --no-traffic` deploys a new revision with the suffix `v3` but routes zero traffic to it. While this is sometimes used as a preparatory step (deploy first, then shift traffic), it does not by itself configure the 90/10 traffic split.

**Why D is incorrect:**  
`gcloud run services replace` is used to replace a Cloud Run service configuration using a YAML manifest file, not to directly configure traffic splits between existing revisions. The syntax shown is also incorrect.

---

## Question 14

**Correct Answer: B**

**Why B is correct:**  
Cloud Storage Object Lifecycle Management policies are the native, fully automated solution for transitioning objects between storage classes based on age (and other conditions). A policy with two `SetStorageClass` rules—`Nearline` after 30 days and `Coldline` after 90 days—runs automatically without any application code changes, compute resources, or scheduled jobs. This is exactly what lifecycle management was designed for.

**Why A is incorrect:**  
Using a Cloud Run function triggered daily to move objects with `gsutil rewrite` would work, but it is operationally complex to build and maintain, introduces potential failure points, requires managing a Cloud Scheduler trigger, and is entirely unnecessary when the built-in lifecycle management feature handles this automatically.

**Why C is incorrect:**  
Manually moving objects after 90 days (even with automation) only handles the 90-day transition and misses the 30-day Nearline transition. It also requires compute (Cloud Run) and scheduling (Cloud Scheduler) infrastructure for a task that lifecycle management handles natively.

**Why D is incorrect:**  
Creating separate buckets for each storage class and modifying application logic to route uploads to the correct bucket based on object age fundamentally changes the application architecture and introduces significant complexity. It does not address objects *aging through* storage classes after upload, only controls which class objects start in. This requires significant application code changes, violating the requirement to "not change the application code."

---

## Question 15

**Correct Answer: B**

**Why B is correct:**  
Cloud SQL Query Insights is a built-in feature specifically designed to identify slow queries, high-resource queries, and query patterns in Cloud SQL for PostgreSQL and MySQL. It provides a visual dashboard, top queries by CPU time and execution count, and direct integration with the index advisor, which recommends indexes to improve slow query performance. This is the purpose-built, lowest-effort solution for the described problem.

**Why A is incorrect:**  
Exporting logs to BigQuery and writing manual SQL queries to find slow statements is technically possible, but it is a cumbersome, high-effort approach when Cloud SQL Query Insights provides this functionality out of the box with a visual interface and no custom query writing required.

**Why C is incorrect:**  
You cannot SSH into a Cloud SQL instance—Cloud SQL is a fully managed service and Google does not provide OS-level access to the underlying database server. There is no way to directly connect to the instance's operating system.

**Why D is incorrect:**  
Cloud Trace is a distributed tracing service for applications, not for database-level query analysis. While it can show *application-level* latency that includes database call time, it does not provide per-query database performance analysis, query plans, or index recommendations.

---

## Question 16

**Correct Answer: B**

**Why B is correct:**  
Cloud Monitoring supports metrics scopes (formerly "Workspaces"), where a single "scoping project" can monitor metrics from multiple Google Cloud projects. By creating a metrics scope that includes all target projects, you can build a single unified dashboard showing Compute Engine CPU metrics from all projects, and create a single alert policy that fires when any instance exceeds 85% CPU for 5+ minutes—all from one place. This is the standard pattern for multi-project monitoring.

**Why A is incorrect:**  
Creating identical dashboards and alert policies in every individual project is operationally inefficient (multiply the maintenance burden by the number of projects), inconsistent (policies can drift), and defeats the goal of a single unified view.

**Why C is incorrect:**  
Exporting metrics to BigQuery and using Looker Studio provides reporting and analytics capabilities but is not suitable for real-time alerting. BigQuery exports have latency (minutes), Looker Studio doesn't natively support real-time alert notifications, and this architecture is significantly more complex than using Cloud Monitoring's native multi-project scoping feature.

**Why D is incorrect:**  
The Ops Agent collects OS-level and application metrics and sends them to Cloud Monitoring—it is not used to route metrics to Pub/Sub for custom alert processing. This approach requires building a custom alerting pipeline (Pub/Sub subscriber, alert logic, notification system) that duplicates what Cloud Monitoring's alert policies already provide natively.

---

## Question 17

**Correct Answer: C**

**Why C is correct:**  
`roles/storage.objectViewer` grants `storage.objects.get` and `storage.objects.list` permissions, allowing the holder to list and download objects within a bucket. It does not grant any write, delete, or administrative permissions. It should be granted at the bucket level (not the project level) to scope access to only the required bucket.

**Why A is incorrect:**  
`roles/storage.admin` grants full control over buckets and objects, including creating and deleting buckets, modifying IAM policies, and writing and deleting objects. This far exceeds the read-only requirement and violates least privilege.

**Why B is incorrect:**  
`roles/storage.objectCreator` grants only `storage.objects.create`—the ability to upload new objects. It does not grant `storage.objects.get` or `storage.objects.list`, so the developer couldn't read or list existing objects. It is the opposite of what is needed.

**Why D is incorrect:**  
`roles/storage.legacyBucketReader` grants `storage.buckets.get` and `storage.objects.list` (list objects in a bucket) but does *not* grant `storage.objects.get` (read/download object content). The developer could list objects but not access their contents. `roles/storage.objectViewer` is the correct role for both listing and reading.

---

## Question 18

**Correct Answer: B**

**Why B is correct:**  
IAM Conditions allow you to add attribute-based access control to IAM bindings. The `request.time` attribute supports a `before` timestamp, which effectively creates an expiry date on the role binding. When the expiry time passes, the condition evaluates to `false` and access is automatically denied—no manual intervention required. This is the purpose-built Google Cloud solution for time-limited access.

**Why A is incorrect:**  
Adding the vendor to a Google Group and then removing them manually still requires manual intervention after the audit. Google Groups membership management is not automated by default, and if the group removal is forgotten, access continues indefinitely. This does not satisfy the "automatically revoked without manual intervention" requirement.

**Why C is incorrect:**  
Sharing a service account JSON key with an external vendor is a serious security anti-pattern. The key can be copied, stored, and used indefinitely even after the vendor is asked to delete it. There is no reliable way to enforce key deletion, and long-lived credentials are inherently risky.

**Why D is incorrect:**  
Granting `roles/bigquery.admin` violates the principle of least privilege (the vendor only needs to *read* the dataset, not administer BigQuery), and manual role removal after the audit is subject to human error and delay. `roles/bigquery.dataViewer` with an IAM Condition expiry is the correct, minimal-privilege, automated approach.

---

## Question 19

**Correct Answer: A**

**Why A is correct:**  
This is the correct Workload Identity Federation flow for GKE:
1. Create an IAM Service Account (GSA) and grant it `roles/secretmanager.secretAccessor` on the required secrets.
2. Create a Kubernetes Service Account (KSA) in the `payments` namespace.
3. Annotate the KSA with `iam.gke.io/gcp-service-account=GSA_EMAIL` to bind it to the GSA.
4. Grant the GSA the `roles/iam.workloadIdentityUser` role, allowing the KSA to impersonate it.
5. Configure the Pod spec to use the KSA.
This eliminates any long-lived credentials from the cluster.

**Why B is incorrect:**  
Storing a JSON key as a Kubernetes Secret and mounting it as an environment variable is the legacy pattern that Workload Identity was designed to replace. JSON keys are long-lived, represent a security risk if the Secret is compromised, and require manual rotation. This directly contradicts the requirement for no long-lived credentials.

**Why C is incorrect:**  
Granting permissions to the GKE node pool's service account means *all* Pods on those nodes inherit the same permissions, not just the `payments` workload. This violates least privilege and means a compromised Pod in any other namespace could also access Secret Manager secrets.

**Why D is incorrect:**  
IAM Conditions can restrict access based on IP range using `request.ip` for some services, but this is not the correct mechanism for Workload Identity Federation. Workload Identity works through the GKE metadata server and token exchange, not IP-based conditions. An IP range condition on the GSA would not correctly scope access to only the GKE workload.

---

## Question 20

**Correct Answer: B**

**Why B is correct:**  
The `iam.disableServiceAccountKeyCreation` Organization Policy constraint, applied at the organization root node, prevents any principal in any project or folder from creating external (downloadable) service account keys. Crucially, because it is applied at the organization node, individual project owners cannot override it—they would need the `orgpolicy.policy.set` permission at the organization level, which they do not have. This is a preventive, policy-as-code control that enforces the zero-trust posture.

**Why A is incorrect:**  
Creating a custom IAM role in every project is operationally complex at scale (must be replicated to all current and future projects), can be changed by project owners with sufficient permissions, and does not prevent someone with `roles/owner` in a project from granting themselves a role that includes key creation. Organization Policy constraints are enforced above the IAM layer.

**Why C is incorrect:**  
VPC Service Controls create a security perimeter around APIs to prevent data exfiltration, primarily based on network identity and context. They are not designed to prevent service account key creation as a blanket policy across the organization. Adding `iam.googleapis.com` to a perimeter would restrict all IAM API access, which is far too broad and would break many legitimate operations.

**Why D is incorrect:**  
A Cloud Monitoring alert with a Cloud Run function to delete newly created keys is a detective and reactive control—the key is created first, exists for some period of time (potentially seconds to minutes), and then gets deleted. A key can be downloaded immediately upon creation. This approach does not prevent the key from being exfiltrated before deletion. Preventive controls (Organization Policy) are always preferred over reactive controls for security requirements like this.

---

*End of ACE_Practice_Exam_01.md*

---

> **Exam Series Notice:** This is Exam 01 of a planned 5-exam series (ACE_Practice_Exam_01 through ACE_Practice_Exam_05). No questions are duplicated across exams in this series.