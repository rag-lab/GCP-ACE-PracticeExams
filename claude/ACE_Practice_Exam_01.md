# Google Cloud Associate Cloud Engineer
# Practice Exam 01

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

Your organization is adopting Google Cloud for the first time. You need to create a resource hierarchy that enforces company-wide security policies while allowing individual business units to manage their own projects independently. Which hierarchy structure best meets these requirements?

A. Create separate Google Cloud accounts for each business unit and manage them independently.

    B. Create an Organization node, place folders for each business unit under it, and create projects inside each folder.

C. Create all projects directly under the Organization node and use labels to distinguish business units.

D. Create a single project for the entire organization and use namespaces to isolate business unit resources.

---

### Question 2
*(Section 1 | Easy)*

A developer on your team accidentally deleted a critical BigQuery dataset. You want to ensure that no team member can delete any production datasets in the future, regardless of their individual IAM roles. Which approach should you take?

A. Grant all developers a custom IAM role that omits the `bigquery.datasets.delete` permission.

    B. Apply an Organization Policy constraint that prevents dataset deletion on the production folder.

C. Enable VPC Service Controls around the BigQuery API to restrict deletions.

D. Revoke all developer IAM roles and re-grant them with read-only access.

---

### Question 3
*(Section 1 | Medium)*

Your company uses Cloud Identity to manage user accounts. You are onboarding 500 new employees from an acquired company. Their accounts already exist in an on-premises Active Directory. You need to provision these accounts in Cloud Identity with the least administrative effort. What should you do?

A. Manually create each user account in the Google Admin console.

B. Export user accounts to a CSV file and import them using the Admin SDK bulk upload feature.

    C. Configure Google Cloud Directory Sync (GCDS) to synchronize users from Active Directory to Cloud Identity automatically.

❌ Error    D. Use Workforce Identity Federation to federate the on-premises Active Directory directly with Google Cloud without creating Cloud Identity accounts.

---

### Question 4
*(Section 1 | Medium)*

You have enabled several APIs in a Google Cloud project and want to monitor all resource changes across the entire resource hierarchy for compliance purposes. You need to view a complete inventory of all Google Cloud assets (current and historical) across all projects. Which tool should you use?

A. Cloud Monitoring with a custom dashboard

    B. Cloud Asset Inventory with export to BigQuery

C. Cloud Logging with a log sink to Cloud Storage

D. Security Command Center with asset discovery enabled

---

### Question 5
*(Section 2 | Easy)*

Your team needs to run a stateless web application that receives unpredictable traffic spikes. The application is packaged as a Docker container. You want automatic scaling to zero when there is no traffic, and you do not want to manage any underlying infrastructure. Which compute option is most appropriate?

❌ Error    A. Compute Engine Managed Instance Group with autoscaling

B. Google Kubernetes Engine (GKE) Autopilot

    C. Cloud Run

D. Cloud Run functions

---

### Question 6
*(Section 2 | Easy)*

You are running a batch workload on Compute Engine that can be interrupted and restarted without data loss. The job runs for about 6 hours and must complete within 24 hours. You want to minimize cost. Which VM type should you use?

A. On-demand N2 standard VM

B. Committed-use discount (CUD) N2 standard VM

    C. Spot VM

D. Sole-tenant node VM

---

### Question 7
*(Section 2 | Medium)*

A startup is building a global, highly available application that requires a relational database capable of horizontal scaling, strong consistency, and multi-region writes with 99.999% availability. Which Google Cloud database service best meets these requirements?

 ❌ Error   A. Cloud SQL for PostgreSQL with read replicas in multiple regions

B. Firestore in Native mode with multi-region configuration

    C. Cloud Spanner with a multi-region instance configuration

D. AlloyDB for PostgreSQL with a regional cluster

---

### Question 8
*(Section 2 | Medium)*

Your application running on GKE needs to expose an internal microservice only to other services within the same cluster. No external traffic should reach this service. Which Kubernetes Service type should you configure?

A. LoadBalancer

B. NodePort

    C. ClusterIP

D. ExternalName

---

### Question 9
*(Section 2 | Hard)*

Your organization needs to deploy infrastructure to Google Cloud in a repeatable, version-controlled, and auditable manner across 20 projects. The platform team uses Terraform. Individual project teams should be able to propose changes via pull requests, but only approved changes should be applied. Which approach best meets these requirements?

A. Give each project team Owner access to their projects and let them apply Terraform locally.

B. Use Terraform Cloud with workspaces per project and require manual approval before `terraform apply`.

    C. Implement a CI/CD pipeline (e.g., Cloud Build) that runs `terraform plan` on pull requests and `terraform apply` only on merges to the main branch, using a least-privilege service account.

D. Store all Terraform state files in Cloud Storage buckets and run `terraform apply` manually from each developer's workstation.

---

### Question 10
*(Section 2 | Hard)*

You are designing network connectivity for a GKE cluster. The cluster must meet these requirements: (1) nodes must not have public IP addresses, (2) workloads must be able to pull container images from Artifact Registry, and (3) workloads must reach external APIs on the internet. Which combination of features satisfies all three requirements?

    A. Deploy a private GKE cluster, enable Private Google Access on the subnet, and configure Cloud NAT on the subnet's Cloud Router.

B. Deploy a standard GKE cluster with public nodes and restrict access using firewall rules.

C. Deploy a private GKE cluster and use a proxy VM with an external IP to relay all outbound traffic.

❌ Error    D. Deploy a private GKE cluster, configure VPC Network Peering to a DMZ VPC, and route internet traffic through it.

---

### Question 11
*(Section 3 | Easy)*

A junior engineer reports that a Compute Engine VM is not accessible via SSH. The VM is running, has a public IP address, and the SSH key is correctly configured in OS Login. Which is the most likely cause and first step to investigate?

A. The VM's disk has run out of space, preventing the SSH daemon from starting.

    B. A VPC firewall rule is blocking TCP port 22 from the engineer's IP address.

C. The engineer's SSH key was not added to the project-level metadata.

D. The VM's external IP address was recently changed, invalidating the existing SSH session.

---

### Question 12
*(Section 3 | Easy)*

You want to automatically delete objects in a Cloud Storage bucket that are older than 90 days to reduce storage costs. What is the simplest way to implement this?

A. Write a Cloud Run function triggered by a Cloud Scheduler job that lists and deletes old objects.

B. Use the `gsutil` command in a cron job on a Compute Engine VM to delete old objects daily.

    C. Configure an Object Lifecycle Management policy on the bucket with a `Delete` action after 90 days.

D. Set a retention policy on the bucket for 90 days and enable auto-deletion.

---

### Question 13
*(Section 3 | Medium)*

Your GKE application is experiencing intermittent latency spikes. You want to identify which specific service calls are responsible for the latency without modifying the application source code. Which Google Cloud tool should you use first?

❌ Error    A. Cloud Logging — filter logs for slow request entries

B. Cloud Monitoring — create an alerting policy on request latency metrics

    C. Cloud Trace — view distributed trace waterfall to identify slow spans

D. Cloud Profiler — analyze CPU and memory usage by function

---

### Question 14
*(Section 3 | Medium)*

Your team needs to receive an alert when CPU utilization on any VM in a Managed Instance Group exceeds 80% for more than 5 minutes. What is the correct sequence of steps in Cloud Monitoring?

A. Create a log-based metric on CPU logs, then create an alerting policy on that metric.

B. Create an uptime check for each VM, and set the failure threshold to 5 minutes.

    C. Create an alerting policy using the `compute.googleapis.com/instance/cpu/utilization` metric with a threshold of 0.8 and a 5-minute alignment window.

D. Export Cloud Monitoring metrics to BigQuery and create a scheduled query that sends email alerts.

---

### Question 15
*(Section 3 | Hard)*

A Cloud Run service processes messages from a Pub/Sub push subscription. During a traffic surge, the service is returning HTTP 429 (Too Many Requests) errors, causing Pub/Sub to retry and creating a backlog. You need to resolve the immediate backlog and prevent this from recurring with minimal code changes. What should you do?

    A. Increase the Cloud Run service's maximum concurrency setting and maximum instance count, and configure a Pub/Sub dead-letter topic for messages that exceed the retry limit.

B. Switch from a Pub/Sub push subscription to a pull subscription and implement a separate worker VM to control message throughput.

C. Deploy the Cloud Run service to more regions and configure Pub/Sub message routing by region.

D. Reduce the Pub/Sub acknowledgment deadline to 10 seconds so the backlog clears faster.

---

### Question 16
*(Section 3 | Hard)*

You are managing a Cloud SQL for PostgreSQL instance that serves a production web application. You need to perform a schema migration that requires dropping and recreating a large table. You must be able to roll back within 15 minutes if the migration causes issues. The instance is configured with automated daily backups. What is the best approach?

A. Take an on-demand backup immediately before the migration, run the migration, and restore from the on-demand backup if rollback is needed.

B. Rely on the automated daily backup taken last night for rollback.

C. Create a Cloud SQL read replica before the migration and promote it if rollback is needed.

    D. Enable point-in-time recovery (PITR), run the migration, and restore to a timestamp just before the migration if rollback is needed.

---

### Question 17
*(Section 4 | Easy)*

A Cloud Run service needs to read secrets from Secret Manager at runtime. Following the principle of least privilege, how should you configure access?

A. Assign the `roles/editor` role to the default Compute Engine service account used by Cloud Run.

    B. Create a dedicated service account, grant it the `roles/secretmanager.secretAccessor` role on the specific secrets, and assign it to the Cloud Run service.

C. Embed the secret values as environment variables in the Cloud Run service configuration.

D. Grant the `roles/secretmanager.admin` role to the Cloud Run service's identity to ensure it can always access any secret.

---

### Question 18
*(Section 4 | Easy)*

A data analyst needs to run queries on a BigQuery dataset but must not be able to modify the dataset schema or delete tables. Which predefined IAM role should you assign?

A. `roles/bigquery.dataOwner`

B. `roles/bigquery.dataEditor`

C. `roles/bigquery.dataViewer`

    D. `roles/bigquery.user` combined with `roles/bigquery.dataViewer`

---

### Question 19
*(Section 4 | Medium)*

Your company has a policy that all service account keys must be rotated every 90 days. A security audit reveals several service accounts have keys older than 180 days. You need to enforce automatic key rotation going forward and eliminate the risk of long-lived keys. Which approach best addresses this?

A. Set a calendar reminder to manually rotate all service account keys every 90 days.

    B. Use Organization Policy constraints to disable service account key creation entirely, and migrate workloads running on Google Cloud to use workload identity or attached service accounts instead.

C. Encrypt all service account key files with Cloud KMS and rotate the KMS key every 90 days.

D. Move all service account keys to Secret Manager and set a rotation schedule of 90 days.

---

### Question 20
*(Section 4 | Hard)*

Your GKE cluster runs workloads that access Google Cloud services such as Cloud Storage and Pub/Sub. Currently, all pods use the default node service account, which has broad permissions. You need to implement fine-grained, pod-level IAM permissions without storing service account keys in the cluster. Which approach should you use?

A. Create separate Kubernetes namespaces for each workload and assign different node service accounts per namespace.

B. Mount service account JSON key files as Kubernetes Secrets and reference them in pod specifications.

    C. Configure Workload Identity Federation for GKE: create a Kubernetes service account, bind it to a Google service account with minimum required permissions, and annotate the pod with the Kubernetes service account.

D. Grant all required permissions directly to the GKE node pool's service account and restrict pod access using Kubernetes RBAC.

---

## Answer Key

---

### Question 1
**Correct Answer: B**

**Why B is correct:**
A resource hierarchy with an Organization node at the top, folders representing business units in the middle, and projects inside folders is the recommended Google Cloud best practice. Organization policies applied at the Organization or folder level inherit down to child resources, enforcing company-wide security controls. Folders give each business unit a boundary to manage their own projects while remaining subject to parent-level policies. This is the canonical structure described in the ACE exam guide under Section 1.1.

**Why A is incorrect:**
Using separate Google Cloud accounts (billing accounts or identity accounts) per business unit fragments management, makes it impossible to enforce centralized org-wide policies, and creates significant operational overhead with no centralized visibility.

**Why C is incorrect:**
Creating projects directly under the Organization without folders works for small organizations but does not provide business unit isolation. Labels are metadata only and cannot enforce policy boundaries or administrative delegation.

**Why D is incorrect:**
A single project for the entire organization violates the principle of isolation. Resource quotas, IAM boundaries, billing separation, and blast-radius reduction all require projects to be separated. Namespaces are a Kubernetes concept, not a Google Cloud resource hierarchy concept.

---

### Question 2
**Correct Answer: B**

**Why B is correct:**
Organization Policies are used to enforce constraints across an entire resource hierarchy (organization, folder, or project level), regardless of individual IAM bindings. The `constraints/gcp.restrictCloudDeleteResources` or custom org policy constraints can prevent destructive actions. Critically, Organization Policies operate independently of IAM — even a user with `roles/bigquery.dataOwner` cannot bypass an org policy constraint. This is the correct tool for mandatory, non-overridable governance.

**Why A is incorrect:**
Custom IAM roles prevent a specific action for users who hold that role, but they do not protect against users who might have other roles (e.g., `roles/bigquery.admin` granted elsewhere) or against future role assignments. IAM is additive — a user with any role that includes `bigquery.datasets.delete` could still perform the action.

**Why C is incorrect:**
VPC Service Controls restrict API access based on network perimeter (IP ranges, identity), not on specific API methods like deletion. They are not designed to block a specific DML-type operation within an API.

**Why D is incorrect:**
Revoking and re-granting read-only access would break developers' ability to do their work. It is an overly broad and operationally disruptive approach, and it would need to be re-applied every time a new role is granted.

---

### Question 3
**Correct Answer: C**

**Why C is correct:**
Google Cloud Directory Sync (GCDS) is specifically designed to synchronize user and group accounts from an LDAP-compatible directory (such as Microsoft Active Directory) to Google Cloud Identity. It runs on a scheduled basis and automates the provisioning, updating, and deprovisioning of users, which dramatically reduces administrative effort for large-scale onboarding. This aligns with the exam guide Section 1.1: "Managing users and groups in Cloud Identity (manually and automated)."

**Why A is incorrect:**
Manually creating 500 accounts in the Admin console is extremely labor-intensive and error-prone. It does not scale and provides no ongoing synchronization for future changes to the directory.

**Why B is incorrect:**
Bulk CSV import via the Admin SDK handles a one-time batch creation but does not provide ongoing synchronization. Future changes in Active Directory (password changes, new hires, leavers) would need to be manually re-exported and re-imported.

**Why D is incorrect:**
Workforce Identity Federation allows external identities to authenticate to Google Cloud without creating Cloud Identity accounts. However, this means users would not have Google Workspace/Cloud Identity accounts, which may not meet all organizational requirements (e.g., Google services access). For full Cloud Identity account provisioning, GCDS is the correct tool.

---

### Question 4
**Correct Answer: B**

**Why B is correct:**
Cloud Asset Inventory provides a comprehensive, searchable inventory of all Google Cloud and Anthos assets across projects, folders, and the entire organization. It supports both current state queries and historical queries (asset change history). Exporting to BigQuery allows for complex compliance analysis using SQL. The exam guide explicitly lists "Configuring Cloud Asset Inventory and using Gemini Cloud Assist to analyze resources" under Section 1.1.

**Why A is incorrect:**
Cloud Monitoring tracks metrics (CPU, memory, latency, etc.) for operational performance monitoring, not a complete inventory of cloud resources and their configurations. It does not track resource existence or configuration history.

**Why C is incorrect:**
Cloud Logging captures log entries (admin activity, data access events), not a structured inventory of all resources. Log sinks export logs but do not provide a queryable asset inventory with configuration history.

**Why D is incorrect:**
Security Command Center (SCC) includes asset discovery as part of its security posture management, but its primary purpose is detecting vulnerabilities and threats. Cloud Asset Inventory is the dedicated, purpose-built service for comprehensive asset inventory and history across the resource hierarchy.

---

### Question 5
**Correct Answer: C**

**Why C is correct:**
Cloud Run is a fully managed serverless compute platform that automatically scales containerized applications from zero to many instances based on incoming requests, and back to zero when there is no traffic (scale-to-zero). It requires no infrastructure management. This is the ideal match for a stateless, containerized workload with unpredictable traffic. The exam guide Section 2.1 explicitly lists Cloud Run as a compute choice for workloads.

**Why A is incorrect:**
A Compute Engine Managed Instance Group (MIG) with autoscaling can scale based on load, but it does not scale to zero — a minimum of one VM is always running, incurring cost even during idle periods. It also requires infrastructure management (VM templates, OS patches, etc.).

**Why B is incorrect:**
GKE Autopilot manages nodes automatically, but it does not scale to zero pods by default without additional configuration (e.g., KEDA). It also has more infrastructure surface area than Cloud Run and is more appropriate for complex, multi-service applications.

**Why D is incorrect:**
Cloud Run functions (formerly Cloud Functions) also scales to zero and is serverless, but it is designed for single-purpose event-driven functions, not for deploying full containerized web applications. Cloud Run is the correct choice when the application is packaged as a Docker container with multiple routes.

---

### Question 6
**Correct Answer: C**

**Why C is correct:**
Spot VMs are Compute Engine VMs that use spare Google Cloud capacity at a significantly reduced price (up to 91% off on-demand prices). They can be preempted by Google with a 30-second notice. For batch workloads that are fault-tolerant (can be interrupted and restarted without data loss) and have a long completion window (24 hours), Spot VMs are the optimal cost-minimization choice. The exam guide explicitly lists "Using Spot VM instances" under Section 2.1.

**Why A is incorrect:**
On-demand N2 standard VMs are reliable and appropriate for production workloads, but they carry the full price. They are not cost-optimized for fault-tolerant batch workloads.

**Why B is incorrect:**
Committed-use discounts (CUDs) offer discounts (up to 57% for 3-year commitments) for predictable, steady-state workloads run over 1 or 3 years. They are not appropriate for one-off batch jobs and require a long-term commitment to realize savings.

**Why D is incorrect:**
Sole-tenant nodes provide physical isolation of VM workloads on dedicated hardware for compliance or licensing reasons. They are the most expensive compute option and are not relevant to cost optimization for a batch job.

---

### Question 7
**Correct Answer: C**

**Why C is correct:**
Cloud Spanner is Google Cloud's globally distributed, horizontally scalable, strongly consistent relational database service. It offers 99.999% availability SLA for multi-region configurations, supports multi-region writes with external consistency, and scales horizontally without sharding complexity. It is the only Google Cloud service that meets all three stated requirements simultaneously: relational, horizontal scaling, strong consistency, multi-region writes, and 99.999% SLA.

**Why A is incorrect:**
Cloud SQL for PostgreSQL with read replicas provides high availability within a region and can have cross-region replicas for disaster recovery, but cross-region replicas are read-only. Multi-region writes are not natively supported, and its availability SLA is lower than Spanner's.

**Why B is incorrect:**
Firestore in Native mode is a NoSQL document database, not a relational database. While it supports multi-region configurations and strong consistency, it does not support SQL queries or relational schema, which is implied by the requirement for a "relational database."

**Why D is incorrect:**
AlloyDB is a high-performance, PostgreSQL-compatible relational database, but it is currently a regional service (not multi-region with multi-region writes). It does not offer the global horizontal scalability or the 99.999% multi-region SLA that Spanner provides.

---

### Question 8
**Correct Answer: C**

**Why C is correct:**
A `ClusterIP` service type exposes the service on an internal IP address that is only reachable from within the Kubernetes cluster. This is the default service type and is the correct choice when you want a stable internal endpoint for inter-pod communication without any external exposure. No load balancer or node port is created, keeping the service entirely internal.

**Why A is incorrect:**
A `LoadBalancer` service type provisions an external cloud load balancer (in GKE, a Google Cloud Network Load Balancer) with a public or internal IP. Even with an internal load balancer annotation, it creates a load balancer accessible from the VPC network, which is broader than just the cluster — and by default it creates an external IP, which violates the requirement.

**Why B is incorrect:**
A `NodePort` service type opens a specific port on every node in the cluster and forwards traffic to the service. This makes the service accessible from outside the cluster by connecting to any node's IP and the node port, which violates the "no external traffic" requirement.

**Why D is incorrect:**
An `ExternalName` service type maps a service to a DNS name external to the cluster (e.g., an external database hostname). It is used for referencing external resources, not for internal service-to-service communication within the cluster.

---

### Question 9
**Correct Answer: C**

**Why C is correct:**
A CI/CD pipeline using Cloud Build (or similar) is the recommended approach for automated, auditable infrastructure deployments. Running `terraform plan` on pull requests provides a preview of changes for review. Restricting `terraform apply` to merges on the main branch (post-approval) enforces a governance gate. Using a least-privilege service account for the pipeline ensures the pipeline itself cannot exceed its defined permissions. This implements Infrastructure as Code best practices described in Section 2.4 of the exam guide.

**Why A is incorrect:**
Granting Owner access to project teams for local Terraform runs is not auditable, creates no approval gate, and violates the principle of least privilege. Any developer could apply destructive changes without review.

**Why B is incorrect:**
Terraform Cloud is a valid tool for this workflow but is a third-party SaaS service, not a native Google Cloud solution. The question asks for a best-practice approach, and Cloud Build is the Google-native CI/CD service. Additionally, the question asks about Google Cloud best practices, making the native Cloud Build solution more appropriate.

**Why D is incorrect:**
Storing state in Cloud Storage is a good practice for shared state, but running `terraform apply` manually from developer workstations provides no centralized approval gate, no audit trail of who applied what, and risks inconsistencies from different local Terraform versions.

---

### Question 10
**Correct Answer: A**

**Why A is correct:**
A private GKE cluster ensures nodes have only internal IP addresses (no public IPs). Private Google Access enables VMs without external IPs to reach Google APIs (including Artifact Registry) using internal IP routing through Google's network. Cloud NAT provides source NAT for outbound internet traffic from VMs without external IPs, allowing workloads to reach external APIs. This combination satisfies all three requirements with the correct Google-managed services.

**Why B is incorrect:**
A standard GKE cluster with public nodes gives all nodes external IPs, directly violating requirement (1). Firewall rules can restrict inbound traffic but cannot remove public IPs from nodes.

**Why C is incorrect:**
Using a proxy VM with an external IP is a manual, unmanaged workaround. It introduces a single point of failure, operational overhead, and does not use Google's managed networking services. Cloud NAT is the managed, scalable alternative.

**Why D is incorrect:**
VPC Network Peering connects two VPCs but does not provide internet egress. Traffic routed through a peered "DMZ" VPC still needs Cloud NAT or a proxy in that VPC for internet access, adding unnecessary complexity. Furthermore, transitive routing through VPC peering is not supported by default.

---

### Question 11
**Correct Answer: B**

**Why B is correct:**
The most common reason for SSH access failure on a running VM with a correctly configured public IP and OS Login is a VPC firewall rule blocking TCP port 22. By default, the `default` network has an `allow-ssh` firewall rule, but custom VPCs or modified networks may not. Verifying that a firewall rule exists that allows TCP ingress on port 22 from the engineer's source IP (or `0.0.0.0/0` for all IPs) is the correct first diagnostic step.

**Why A is incorrect:**
While disk space exhaustion can prevent some services from starting, it is an uncommon cause of SSH failure and would typically cause other visible symptoms (e.g., application errors, failed writes). A running VM with a healthy status in the console is unlikely to have a full disk preventing only the SSH daemon.

**Why C is incorrect:**
The scenario states that OS Login is being used. With OS Login, SSH keys are managed through Cloud IAM, not project metadata. If OS Login is enabled, project-level metadata SSH keys are ignored, so checking metadata would not be the correct first step. The question states the SSH key is correctly configured in OS Login.

**Why D is incorrect:**
External IP addresses on Compute Engine VMs are static (if reserved) or ephemeral. Ephemeral IPs change on VM restart, not during a running session. Since the VM is running and the IP is confirmed to be present, a changed IP is not the issue. SSH sessions to the current IP would also be new connection attempts, not affected by a previously established session.

---

### Question 12
**Correct Answer: C**

**Why C is correct:**
Object Lifecycle Management in Cloud Storage allows you to define rules that automatically transition or delete objects based on conditions such as age (in days), storage class, or creation date. Setting a rule with a `Delete` action and an `age: 90` condition will automatically delete objects older than 90 days at no additional cost. This is the native, maintenance-free mechanism described in Section 3.2 of the exam guide.

**Why A is incorrect:**
Writing a Cloud Run function triggered by Cloud Scheduler is a valid programmatic approach but introduces unnecessary complexity and operational overhead (function code, triggers, IAM, error handling) when a native built-in Cloud Storage feature solves the problem directly.

**Why B is incorrect:**
A cron job on a Compute Engine VM requires maintaining a VM (cost), managing cron configuration, handling errors and retries, and ensuring the VM is always running. This is significantly more complex than the built-in lifecycle management feature.

**Why D is incorrect:**
Retention policies in Cloud Storage are designed to prevent deletion of objects before the policy period expires — the opposite of what is needed here. A 90-day retention policy would prevent deletion for 90 days, not trigger deletion after 90 days. There is no "auto-deletion" feature on retention policies.

---

### Question 13
**Correct Answer: C**

**Why C is correct:**
Cloud Trace is a distributed tracing service that collects latency data from applications and displays it as trace waterfalls showing the timing and duration of each service call (span). It is specifically designed to identify where latency is introduced in a request path across multiple services, making it the ideal first tool for diagnosing intermittent latency spikes. Many GKE workloads can be traced without code changes using automatic instrumentation or OpenTelemetry. The exam guide lists Cloud Trace under Section 3.4 as a cloud diagnostic tool.

**Why A is incorrect:**
Cloud Logging shows log entries which may include request/response times if the application logs them, but logs are not structured distributed traces. Filtering logs for "slow request entries" requires the application to log this information and does not show the breakdown of time across multiple service hops.

**Why B is incorrect:**
Creating a Cloud Monitoring alerting policy on request latency would notify you when the threshold is exceeded, but it does not help you identify which specific service call within a request is causing the latency. It is a detection tool, not a diagnostic tool.

**Why D is incorrect:**
Cloud Profiler continuously profiles CPU and memory usage at the function/method level within a single service. It is useful for identifying inefficient code within a service but does not show distributed latency across multiple services or external call latency.

---

### Question 14
**Correct Answer: C**

**Why C is correct:**
Cloud Monitoring's built-in alerting policies can directly use the `compute.googleapis.com/instance/cpu/utilization` metric, which is automatically collected from all Compute Engine instances. Setting a threshold of 0.8 (80%) with a 5-minute alignment window (duration condition) correctly implements the described alerting requirement. This is the native, purpose-built mechanism and requires no additional infrastructure. The exam guide references creating Cloud Monitoring alerts in Section 3.4.

**Why A is incorrect:**
CPU utilization is a metric, not a log entry. Creating a log-based metric for CPU would require the OS or application to log CPU values, which is non-standard. The built-in Compute Engine CPU metric is the correct source — no log-based metric is needed.

**Why B is incorrect:**
Uptime checks verify that a URL or TCP port is reachable (i.e., the VM responds to HTTP/HTTPS/TCP). They test reachability, not CPU utilization. They cannot be configured to alert on resource utilization metrics.

**Why D is incorrect:**
Exporting metrics to BigQuery and running scheduled queries is a valid analytics approach for historical analysis, but it introduces significant latency (BigQuery queries are not real-time), complexity, and cost. It is not an appropriate mechanism for real-time operational alerting.

---

### Question 15
**Correct Answer: A**

**Why A is correct:**
Cloud Run's maximum concurrency setting controls how many concurrent requests a single instance can handle (default is 80). Increasing this allows each instance to process more Pub/Sub messages simultaneously. Increasing the maximum instance count allows Cloud Run to scale out more aggressively during surges. A Pub/Sub dead-letter topic captures messages that fail after the maximum retry count, preventing the backlog from growing indefinitely. Together, these changes address both the immediate backlog and the recurring problem with minimal code changes. This aligns with Section 3.1 (configuring autoscaling for Cloud Run) and Section 3.4 considerations.

**Why B is incorrect:**
Switching from push to pull and managing a worker VM eliminates the Cloud Run managed scaling benefits, introduces infrastructure management, and requires significant code changes to implement pull-based message processing — contradicting the "minimal code changes" requirement.

**Why C is incorrect:**
Deploying Cloud Run to more regions would not help with a single-region Pub/Sub subscription backlog. Pub/Sub message routing by region is not a standard feature to address throughput issues on a single subscription.

**Why D is incorrect:**
Reducing the Pub/Sub acknowledgment deadline to 10 seconds would cause messages to be redelivered even faster (if not acknowledged in 10 seconds), dramatically worsening the backlog and increasing retry pressure on the already-overloaded Cloud Run service.

---

### Question 16
**Correct Answer: D**

**Why D is correct:**
Point-in-time recovery (PITR) for Cloud SQL allows you to restore the database to any specific second within the recovery window (typically 7 days). Taking an on-demand backup before the migration is good hygiene, but restoring from a full backup is slower and restores to a fixed point. PITR allows you to restore to a timestamp of "one second before the migration started," which is the most precise and fastest rollback mechanism for a 15-minute requirement. The exam guide Section 3.2 covers backing up and restoring database instances.

**Why A is incorrect:**
Taking an on-demand backup and restoring from it is a valid approach, but restoring a Cloud SQL instance from a full backup takes time (potentially 30–60+ minutes for large databases), which may exceed the 15-minute rollback window. PITR is faster for recent point-in-time restores.

**Why B is incorrect:**
The automated daily backup taken "last night" would restore the database to yesterday's state, losing all of today's production data up to the migration point. This is not an acceptable rollback strategy for a production system.

**Why C is incorrect:**
Creating a read replica and promoting it does not give you a point-in-time snapshot before the migration — the replica would have replicated the migration changes by the time you need to roll back. This is a disaster recovery strategy for instance failure, not a migration rollback mechanism.

---

### Question 17
**Correct Answer: B**

**Why B is correct:**
The principle of least privilege requires granting only the permissions necessary to perform a specific task. Creating a dedicated service account for the Cloud Run service and granting it `roles/secretmanager.secretAccessor` on only the specific secrets it needs ensures the service has exactly the permissions required — nothing more. Assigning this service account to the Cloud Run service via the service's identity is the correct and recommended Google Cloud pattern described in Section 4.2.

**Why A is incorrect:**
The `roles/editor` role grants broad write access across almost all Google Cloud services in the project, vastly exceeding what is needed to read a single secret. This violates the principle of least privilege and creates significant security risk.

**Why C is incorrect:**
Embedding secret values as environment variables in the Cloud Run service configuration stores them as plaintext in the service definition, which is visible to anyone with access to view the Cloud Run service. This is a security anti-pattern. Secret Manager exists specifically to avoid this.

**Why D is incorrect:**
`roles/secretmanager.admin` grants full administrative control over all secrets in the project, including the ability to create, modify, destroy, and access all secrets. This is far beyond what a Cloud Run service needs (read access to specific secrets) and violates least privilege.

---

### Question 18
**Correct Answer: D**

**Why D is correct:**
`roles/bigquery.dataViewer` grants permission to list and read data in BigQuery tables and datasets (but not to run queries, which requires job creation permissions). `roles/bigquery.user` grants permission to run BigQuery jobs (queries) within the project. Together, these two roles give the analyst the ability to execute queries and read data without any ability to modify schema or delete tables. The `bigquery.user` role does not include data modification permissions. This combination correctly implements query-only access.

**Why A is incorrect:**
`roles/bigquery.dataOwner` grants full control over datasets, including the ability to delete tables, modify schema, and manage dataset-level IAM. This is far too permissive for a read-only analyst requirement.

**Why B is incorrect:**
`roles/bigquery.dataEditor` grants permission to create, update, and delete tables and their data within a dataset. This directly violates the requirement that the analyst must not modify schema or delete tables.

**Why C is incorrect:**
`roles/bigquery.dataViewer` alone grants read access to data but does not grant the `bigquery.jobs.create` permission needed to actually run queries. Without `roles/bigquery.user` (or a job creation permission), the analyst cannot execute queries.

---

### Question 19
**Correct Answer: B**

**Why B is correct:**
The most secure approach to eliminating the risk of long-lived service account keys is to stop creating them entirely. Organization Policy constraints (e.g., `constraints/iam.disableServiceAccountKeyCreation`) can enforce this at the organization level. Workloads running on Google Cloud (Compute Engine, GKE, Cloud Run, etc.) should use attached service accounts or Workload Identity, which provide short-lived, automatically rotated credentials without any key files. This is the Google-recommended best practice described in Section 4.2 of the exam guide.

**Why A is incorrect:**
Manual calendar reminders are an administrative control that is prone to human error and does not technically enforce the policy. It leaves long-lived keys in existence and depends entirely on humans to act.

**Why C is incorrect:**
Encrypting service account key files with Cloud KMS and rotating the KMS key does not rotate or expire the service account key itself. The service account key JSON file still exists and is still long-lived. This approach addresses key file at-rest encryption, not key lifetime.

**Why D is incorrect:**
Storing service account keys in Secret Manager improves access control and provides an audit trail for key retrieval, but the keys themselves are still long-lived. Secret Manager's rotation feature would require a custom rotation function to actually regenerate the service account keys, and the keys would still exist as JSON files.

---

### Question 20
**Correct Answer: C**

**Why C is correct:**
Workload Identity Federation for GKE (also called GKE Workload Identity) is the Google-recommended mechanism for granting GKE pods access to Google Cloud APIs without service account key files. You create a Kubernetes service account (KSA), bind it to a Google service account (GSA) with precisely the required IAM permissions, and annotate the pod's KSA. GKE automatically exchanges the KSA token for short-lived Google credentials. This is the most secure, keyless, pod-level approach. The exam guide explicitly lists "Using a Google Cloud service account with a GKE application" and "Provisioning Workload Identity Federation" under Section 4.2.

**Why A is incorrect:**
Kubernetes namespaces provide logical isolation but do not change which service account the nodes use. Node service accounts are assigned at the node pool level, and all pods on a node share the node's service account unless Workload Identity is configured. Separate namespaces alone do not provide pod-level IAM granularity.

**Why B is incorrect:**
Mounting service account JSON key files as Kubernetes Secrets stores credentials in the cluster's etcd database, which may not be encrypted by default, and distributes key files to pods. These are long-lived credentials that must be manually rotated and represent a significant security risk if the cluster is compromised. This is explicitly the anti-pattern that Workload Identity was designed to replace.

**Why D is incorrect:**
Granting broad permissions to the node pool's service account gives every pod on every node in that pool those permissions, regardless of what the pod actually needs. Kubernetes RBAC controls access to Kubernetes API resources (pods, services, etc.) but does not control access to Google Cloud APIs (Cloud Storage, Pub/Sub, etc.). This combination cannot achieve fine-grained, pod-level Google Cloud IAM permissions.

---

*End of Practice Exam 01*
