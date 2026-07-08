# Google Cloud Associate Cloud Engineer
# Practice Exam 02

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

Your organization has multiple teams each with their own Google Cloud projects. The finance team is concerned about unexpected costs. You need to set up automated notifications so that the finance team receives an email alert when their project's spending reaches 50%, 90%, and 100% of their monthly budget. What should you configure?

A. Create a Cloud Monitoring alerting policy based on the `billing/monthly_cost` metric and add an email notification channel.

B. In the Billing section of the console, create a Budget for the finance project, set the budget amount, and configure alert threshold rules at 50%, 90%, and 100% with email notification channels.

C. Use Cloud Scheduler to trigger a Cloud Run function daily that queries the billing export in BigQuery and sends an email if spending exceeds the thresholds.

D. Enable billing export to Cloud Storage and write a Cloud Function triggered by object creation that parses the export and sends alerts.

---

### Question 2
*(Difficulty: Medium | Domain 1 – Setting up a cloud solution environment)*

You are setting up a new Google Cloud organization. Your security team requires that all audit logs from all projects be exported and retained in a centralized location for 7 years for compliance purposes. What is the most efficient way to achieve this with minimal ongoing maintenance?

A. In each project, manually create a log sink to export logs to a Cloud Storage bucket with a 7-year retention policy.

B. Create an aggregated log sink at the Organization level that routes all log entries from all projects (current and future) to a designated Cloud Storage bucket with a 7-year retention lock.

C. Install the Ops Agent on all Compute Engine VMs and configure it to ship logs to an on-premises SIEM system for 7-year retention.

D. Enable BigQuery Data Transfer Service to pull audit logs from each project daily and store them in a centralized dataset.

---

### Question 3
*(Difficulty: Easy | Domain 1 – Setting up a cloud solution environment)*

A team member is trying to deploy a Cloud Run service using the `gcloud run deploy` command from their laptop but receives an authentication error. They have a valid Google account with the necessary IAM roles. What is most likely the cause, and what is the correct fix?

A. The user's IAM role has not propagated yet. Wait 10 minutes and try again.

B. The user needs to run `gcloud auth login` to authenticate the gcloud CLI with their Google account credentials.

C. The user must create a service account and download a JSON key file to use with the gcloud CLI.

D. The `gcloud` CLI must be run from a Compute Engine VM to have valid credentials — it cannot be used from a local machine.

---

### Question 4
*(Difficulty: Hard | Domain 1 – Setting up a cloud solution environment)*

Your company is expanding from a single Google Cloud project to a multi-project, multi-team environment. Several teams share common networking infrastructure (VPC, subnets). You need a model where networking is centrally managed by a network admin team, but application teams can deploy VMs and services into shared subnets in their own host project. Which networking model supports this?

A. VPC Network Peering — peer each team's project VPC with a central network project VPC.

B. Shared VPC — designate a host project for the VPC, attach service projects for each application team, and grant teams `roles/compute.networkUser` on the shared subnets.

C. Cloud VPN — connect each team's project to the central network project using VPN tunnels.

D. Private Service Connect — use service attachments to allow each team to access shared services privately.

---

### Question 5
*(Difficulty: Easy | Domain 2 – Planning and implementing a cloud solution)*

You need to run a containerized web application that requires persistent storage for a database, must maintain consistent network identity (hostname) for each Pod, and needs Pods to start and stop in a defined order. Which Kubernetes resource type is most appropriate for the database component?

A. Deployment with a Persistent Volume Claim (PVC) mounted to each replica.

B. DaemonSet with node-local storage.

C. StatefulSet with a volumeClaimTemplate to provide each Pod with a stable, unique Persistent Volume.

D. ReplicaSet with a single shared Persistent Volume mounted to all replicas simultaneously.

---

### Question 6
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

An e-commerce company needs to choose a load balancer for their web application. Requirements include: global distribution of traffic to backends in multiple regions, SSL termination at the load balancer, support for HTTP/2, and the ability to route traffic based on URL path (e.g., `/api/*` routes to one backend, `/static/*` routes to another). Which load balancer type should you choose?

A. TCP Proxy Load Balancer (Global)

B. Network Load Balancer (Regional, external)

C. Application Load Balancer (Global external) — formerly Global HTTP(S) Load Balancer

D. Internal Application Load Balancer (Regional)

---

### Question 7
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

You are designing a data pipeline. An IoT platform sends millions of sensor readings per second. These readings must be ingested in real time, processed with a stream processing framework, and results written to BigQuery for analysis. Which combination of Google Cloud services best supports this architecture?

A. Cloud Storage → Dataproc (batch) → BigQuery

B. Pub/Sub → Dataflow (streaming) → BigQuery

C. Bigtable → Dataflow (batch) → BigQuery

D. Cloud SQL → BigQuery Data Transfer Service → BigQuery

---

### Question 8
*(Difficulty: Hard | Domain 2 – Planning and implementing a cloud solution)*

Your application runs on a Managed Instance Group (MIG) and handles unpredictable traffic spikes. You need the MIG to scale out quickly when load increases but scale in slowly to avoid terminating instances while requests are still being processed. You also want to make sure instances are only terminated after all in-flight requests complete. Which configuration achieves this?

A. Configure autoscaling with a cooldown period of 60 seconds for both scale-out and scale-in, and set the maximum number of instances to 20.

B. Configure the MIG autoscaler with a short scale-out period and a longer scale-in stabilization window (e.g., 10 minutes). Enable connection draining on the backend service with an appropriate draining timeout.

C. Use a cron job to manually scale the MIG in and out based on time-of-day traffic patterns.

D. Set the autoscaler minimum and maximum to the same value to prevent scaling and ensure stable instance count.

---

### Question 9
*(Difficulty: Medium | Domain 2 – Planning and implementing a cloud solution)*

Your organization wants to use Infrastructure as Code to manage Google Cloud resources. You need a tool that uses a declarative, provider-based approach, maintains a state file to track real infrastructure, and is cloud-agnostic. Which tool should you use?

A. gcloud CLI scripted in a Bash file.

B. Deployment Manager (Google Cloud native IaC).

C. Terraform by HashiCorp.

D. Helm (Kubernetes package manager).

---

### Question 10
*(Difficulty: Hard | Domain 2 – Planning and implementing a cloud solution)*

You are designing a GKE cluster for a production workload. The security team requires that the Kubernetes API server and node communication must not be accessible from the public internet, and worker nodes must not have external IP addresses. Developers need to access the cluster from on-premises via Cloud Interconnect. Which cluster configuration should you deploy?

A. A public GKE cluster with a firewall rule blocking external access to port 443.

B. A private GKE cluster with private nodes, a private endpoint for the control plane, and authorized networks configured to allow access via the Cloud Interconnect-connected on-premises IP range.

C. A GKE Autopilot cluster in a public configuration with Workload Identity enabled.

D. A regional GKE cluster with the API server accessible publicly but protected by a username and password.

---

### Question 11
*(Difficulty: Easy | Domain 3 – Ensuring the successful operation of a cloud solution)*

You need to connect to a Compute Engine Linux VM to troubleshoot an issue. The VM does not have a public external IP address and is located in a private subnet. SSH keys are not pre-configured. What is the simplest way to establish a secure connection?

A. Assign a temporary external IP address to the VM, connect via SSH, then remove the external IP.

B. Use the Cloud Shell's SSH command with the internal IP address.

C. Use Identity-Aware Proxy (IAP) TCP tunneling via the `gcloud compute ssh` command with the `--tunnel-through-iap` flag, which does not require an external IP address.

D. Deploy a bastion host with an external IP in the same VPC and SSH from there.

---

### Question 12
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

A Cloud Storage bucket contains millions of objects. Objects older than 365 days should be permanently deleted to comply with data retention policies and reduce storage costs. The deletion must happen automatically without manual intervention. What is the correct approach?

A. Write a Python script using the Cloud Storage client library that lists all objects, checks their creation date, and deletes old ones. Schedule the script with Cloud Scheduler to run daily.

B. Enable Object Versioning on the bucket and set a Retention Policy of 365 days.

C. Configure an Object Lifecycle Management rule on the bucket with the action `Delete` and the condition `age: 365`.

D. Use a BigQuery scheduled query to identify and delete objects older than 365 days from the bucket.

---

### Question 13
*(Difficulty: Hard | Domain 3 – Ensuring the successful operation of a cloud solution)*

You manage a production GKE cluster running critical workloads. Your team needs to upgrade the cluster's Kubernetes version with zero downtime to running applications. What is the recommended approach?

A. Delete the cluster and create a new one with the target Kubernetes version, then redeploy all workloads.

B. Use the GKE rolling upgrade feature: upgrade the control plane first, then upgrade node pools one node at a time using surge upgrades (configure `maxSurge` and `maxUnavailable`), allowing Pods to be rescheduled gracefully.

C. Change the Kubernetes version in the node pool configuration, which immediately restarts all nodes simultaneously with the new version.

D. Drain all nodes manually, upgrade the control plane, then uncordon all nodes at once.

---

### Question 14
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

Your team wants to receive an alert in a Slack channel whenever a Compute Engine VM in your project restarts unexpectedly. What is the correct configuration using Google Cloud native tools?

A. Enable VPC Flow Logs and create a log-based metric on restart events, then configure a Slack webhook via a Cloud Monitoring notification channel.

B. Create a Cloud Monitoring alerting policy based on the `compute.googleapis.com/instance/uptime` metric, with a notification channel configured as a Webhook pointing to a Slack webhook URL (or use a Pub/Sub notification channel with a Cloud Run function to post to Slack).

C. Write a Cloud Function that polls the Compute Engine API every minute for instance status and sends a Slack message if an instance is not RUNNING.

D. Enable Cloud Audit Logs for Compute Engine and configure an email alert when an instance stop event is logged.

---

### Question 15
*(Difficulty: Medium | Domain 3 – Ensuring the successful operation of a cloud solution)*

You are reviewing the billing for your Google Cloud project and notice that Cloud Storage costs are higher than expected. You want to identify which specific buckets and storage classes are consuming the most storage and egress. What is the most effective way to get this breakdown?

A. Go to the Cloud Storage console, click on each bucket manually, and sum up the storage usage across all buckets.

B. Enable billing export to BigQuery and query the billing data to group costs by service, SKU, and resource label; also use Cloud Storage metrics in Cloud Monitoring to see bucket-level usage.

C. Use Cloud Trace to identify which application components are generating the most Cloud Storage API calls.

D. Submit a billing inquiry to Google Cloud Support to request a cost breakdown report.

---

### Question 16
*(Difficulty: Hard | Domain 3 – Ensuring the successful operation of a cloud solution)*

You receive an alert that a Cloud Run service is returning HTTP 500 errors to users. You need to quickly identify the root cause. Which sequence of actions provides the fastest path to diagnosis?

A. Redeploy the previous revision of the Cloud Run service immediately, then investigate the issue in a staging environment later.

B. In the Google Cloud console, navigate to the Cloud Run service, view the **Logs** tab filtered by severity `ERROR`, examine the stack traces in the log entries, then use Cloud Trace to correlate the failing requests with their end-to-end trace.

C. Increase the Cloud Run service's memory and CPU limits, then redeploy to see if the errors stop.

D. Enable VPC Flow Logs on the VPC the Cloud Run service is connected to and look for dropped connections.

---

### Question 17
*(Difficulty: Medium | Domain 4 – Configuring access and security)*

A developer needs to allow a colleague temporary access to update a specific BigQuery dataset for a one-time data migration task. The migration will take one day. What is the most appropriate way to grant this access following security best practices?

A. Grant the colleague `roles/bigquery.dataEditor` on the specific BigQuery dataset, and after the migration is confirmed complete, remove the role binding.

B. Share the project owner's credentials temporarily with the colleague so they can perform the migration.

C. Grant the colleague `roles/editor` at the project level to ensure they have all necessary permissions without any access issues.

D. Add the colleague as a project owner for the duration of the migration.

---

### Question 18
*(Difficulty: Easy | Domain 4 – Configuring access and security)*

You need to create a custom IAM role that allows users to list and get Compute Engine instances but not start, stop, or modify them. Which approach correctly creates this role with least privilege?

A. Clone the `roles/compute.viewer` predefined role and remove all unnecessary permissions, leaving only `compute.instances.list` and `compute.instances.get`.

B. Grant the user `roles/compute.admin` and rely on organizational policy to prevent modifications.

C. Create a custom role with the permissions `compute.instances.list` and `compute.instances.get` using the IAM console or `gcloud iam roles create`.

D. Assign `roles/viewer` to the user, which implicitly restricts all write operations.

---

### Question 19
*(Difficulty: Hard | Domain 4 – Configuring access and security)*

A Cloud SQL database stores sensitive customer PII (Personally Identifiable Information). Your compliance team requires that the encryption keys used to encrypt this data be managed and rotated by your organization, not by Google. Data must remain inaccessible to Google employees even if they have access to the underlying infrastructure. What feature should you configure?

A. Enable SSL/TLS connections to the Cloud SQL instance to encrypt data in transit.

B. Configure Customer-Managed Encryption Keys (CMEK) for the Cloud SQL instance using Cloud Key Management Service (Cloud KMS), specifying your own encryption key that you control and rotate.

C. Enable Private IP for the Cloud SQL instance to prevent any external access.

D. Use Transparent Data Encryption (TDE) by installing a custom encryption plugin on the Cloud SQL managed database engine.

---

### Question 20
*(Difficulty: Medium | Domain 4 – Configuring access and security)*

A new Cloud Run service needs to call the Cloud Translation API. You want to grant only the minimum necessary permissions and avoid using key files. What is the correct approach?

A. Give the Cloud Run service the default Compute Engine service account which has broad project-level access.

B. Create a dedicated Google service account, grant it the `roles/cloudtranslate.user` role, and configure the Cloud Run service to run as this service account.

C. Call the Cloud Translation API using an API key embedded in the Cloud Run service's environment variables.

D. Grant all authenticated users the `roles/cloudtranslate.user` role at the project level so any service can call the Translation API.

---

## Answer Key

---

### Question 1
**Correct Answer: B**

**Why B is correct:**
Google Cloud Billing Budgets are the purpose-built tool for tracking spending and sending automated alerts. You can set a budget amount for a specific project (or billing account) and configure alert thresholds at multiple percentages (e.g., 50%, 90%, 100%). When a threshold is crossed, Cloud Billing automatically sends email notifications to configured recipients (billing account administrators and/or custom email addresses). This requires no custom code or infrastructure.

**Why A is incorrect:**
Cloud Monitoring does not have a native `billing/monthly_cost` metric that you can alert on directly via an alerting policy. While billing data can be exported to BigQuery and used with Cloud Monitoring via custom metrics, this is not the straightforward approach. The correct tool for budget alerts is the Budgets feature within the Billing console.

**Why C is incorrect:**
Using Cloud Scheduler and Cloud Run to query BigQuery billing exports is a valid engineering approach but is significantly more complex to build and maintain than the built-in Budget alert feature. It also introduces a delay (daily execution) compared to the near-real-time alerts from the Budget feature.

**Why D is incorrect:**
While billing exports to Cloud Storage are useful for analysis, this approach requires building and maintaining a custom pipeline (Cloud Function + event trigger + parsing logic + email integration). This is unnecessary when Budget alerts handle the requirement natively.

---

### Question 2
**Correct Answer: B**

**Why B is correct:**
An aggregated log sink at the Organization level automatically captures log entries from all projects within the organization — including projects created in the future — and routes them to a destination (Cloud Storage, BigQuery, Pub/Sub, or a Log Bucket). Creating this sink once at the Organization level eliminates the need to configure individual project sinks as new projects are added. A Cloud Storage bucket with a bucket lock policy or retention policy enforces the 7-year retention requirement. This is the most efficient, scalable, and maintenance-free solution.

**Why A is incorrect:**
Creating a log sink in each individual project is operationally burdensome and does not scale. Every new project would require a manually created sink, and any project without a sink would have a gap in the audit log archive. This approach does not meet the "minimal ongoing maintenance" requirement.

**Why C is incorrect:**
The Ops Agent ships VM-level system and application logs, not Google Cloud service audit logs (Admin Activity, Data Access events). Sending logs to an on-premises SIEM requires configuring and maintaining a pipeline and does not leverage the native Cloud Logging aggregated sink capability. This is the most complex option.

**Why D is incorrect:**
The BigQuery Data Transfer Service is designed to import external data (SaaS data, Google Ads data, YouTube reports) into BigQuery — it is not a mechanism for pulling Cloud Logging audit logs from projects. Log sinks (routed to BigQuery or Cloud Storage) are the correct tool for this purpose.

---

### Question 3
**Correct Answer: B**

**Why B is correct:**
The `gcloud` CLI uses the credentials of the authenticated Google account to make API calls. If no credentials are configured, or if existing credentials have expired, `gcloud` commands will fail with authentication errors. Running `gcloud auth login` opens a browser-based OAuth2 flow that authenticates the user's Google account and stores the credentials locally. After authentication, `gcloud` commands will use these credentials, provided the account has the necessary IAM permissions.

**Why A is incorrect:**
IAM role propagation is typically near-instant (seconds to a minute or two) and would not cause an ongoing authentication error. An IAM propagation delay results in a `403 Permission Denied` with a specific IAM error message, not a generic authentication failure. The question describes an authentication error, pointing to missing CLI credentials.

**Why C is incorrect:**
While service account key files can be used with `gcloud` (via `gcloud auth activate-service-account`), this is not the standard or recommended way for a human user to authenticate. The recommended approach for human users is `gcloud auth login`, which uses their personal Google account via OAuth2 — no key file is needed.

**Why D is incorrect:**
The `gcloud` CLI is designed to be run from any machine — local laptops, CI/CD systems, Cloud Shell, Compute Engine VMs, etc. There is no requirement to run it from a Compute Engine VM. Cloud Shell provides a pre-authenticated environment, but it is not the only option.

---

### Question 4
**Correct Answer: B**

**Why B is correct:**
Shared VPC is the Google Cloud feature designed exactly for this use case. A host project owns the VPC, subnets, and network resources and is managed by the central network team. Service projects are attached to the host project, and teams in those projects can deploy VMs and services into the shared subnets. The `roles/compute.networkUser` role on specific subnets allows team members to use those subnets without granting them full network admin capabilities. The network team retains control over subnet configuration and firewall rules.

**Why A is incorrect:**
VPC Network Peering connects two separate VPCs so that VMs in each can communicate using internal IP addresses. However, with peering, each project still manages its own VPC and subnets separately. Peering does not allow VMs in a service project to deploy into another project's subnets — they can only communicate with VMs across the peering link. It does not provide centralized subnet management.

**Why C is incorrect:**
Cloud VPN creates encrypted tunnels between VPCs (or between a VPC and an on-premises network). It is a connectivity solution for geographically or organizationally separate networks, not a model for shared subnet management within a single organization. VPN adds latency and bandwidth costs compared to Shared VPC.

**Why D is incorrect:**
Private Service Connect allows consumers to access Google-managed or producer-managed services through a private endpoint in their VPC. It is used for service-level connectivity (e.g., accessing Cloud SQL privately), not for sharing subnets across projects for VM deployments.

---

### Question 5
**Correct Answer: C**

**Why C is correct:**
A `StatefulSet` is the Kubernetes resource type designed specifically for stateful applications like databases. It provides: (1) stable, persistent network identities (Pod names like `db-0`, `db-1`, `db-2` that persist across restarts), (2) stable persistent storage via `volumeClaimTemplates` that provision a unique Persistent Volume Claim for each Pod replica, and (3) ordered, graceful deployment and scaling (Pods start and stop in a defined sequence). These properties are essential for database workloads.

**Why A is incorrect:**
A `Deployment` provides rolling updates and replicas but gives each Pod a random name that changes on restart (unstable identity). More critically, if you mount a single PVC to multiple Deployment replicas, all Pods share the same storage — this is unsuitable for a database that needs independent, isolated storage per replica. For a database, you need unique PVCs per Pod, which a Deployment does not natively provide via a template.

**Why B is incorrect:**
A `DaemonSet` runs exactly one Pod per node in the cluster. It is designed for node-level infrastructure services (log collectors, monitoring agents, storage daemons) — not for database replicas that need to be independently addressable and have their own persistent storage.

**Why D is incorrect:**
Mounting a single shared Persistent Volume to multiple ReplicaSet Pods is architecturally problematic for most databases, which require exclusive access to their storage files. Additionally, a ReplicaSet does not provide stable Pod names or ordered lifecycle management, making it unsuitable for databases.

---

### Question 6
**Correct Answer: C**

**Why C is correct:**
The Application Load Balancer (Global external) — formerly known as the Global HTTP(S) Load Balancer — meets all stated requirements. It operates at Layer 7 (HTTP/HTTPS), supports global Anycast distribution to backends in multiple regions, terminates SSL/TLS at the load balancer, natively supports HTTP/2, and provides URL map-based routing rules that allow path-based routing (e.g., `/api/*` to one backend service, `/static/*` to another). It is the standard choice for globally distributed web applications requiring advanced HTTP routing.

**Why A is incorrect:**
The TCP Proxy Load Balancer operates at Layer 4 (TCP). While it can handle SSL termination (via SSL proxy) and has global reach, it does not support Layer 7 features like URL path-based routing or HTTP/2 request inspection. It treats traffic as raw TCP streams, not HTTP messages.

**Why B is incorrect:**
A Network Load Balancer (external, regional) operates at Layer 4 (TCP/UDP) and is regional, not global. It does not support SSL termination, HTTP/2, or URL-based routing. It is designed for high-performance, low-latency TCP/UDP traffic within a single region.

**Why D is incorrect:**
An Internal Application Load Balancer is regional and only accessible from within a VPC (internal traffic). Since this is a public web application that needs to serve external internet traffic globally, an internal load balancer is the wrong choice.

---

### Question 7
**Correct Answer: B**

**Why B is correct:**
This is a classic real-time streaming data pipeline on Google Cloud. Pub/Sub acts as a scalable, durable message queue that can ingest millions of messages per second from IoT devices. Dataflow (Apache Beam) provides a fully managed streaming processing engine that reads from Pub/Sub, applies transformations (windowing, aggregation, enrichment), and writes results to BigQuery. BigQuery serves as the analytical data warehouse for downstream analysis. This three-service pattern is the canonical Google Cloud streaming architecture.

**Why A is incorrect:**
Cloud Storage → Dataproc (batch) describes a batch processing architecture, not a real-time streaming pipeline. Writing IoT sensor data to Cloud Storage first introduces significant latency (minutes to hours) before processing. The requirement explicitly states "ingested in real time."

**Why C is incorrect:**
Bigtable is a NoSQL wide-column database designed for low-latency read/write operations. While Bigtable could store IoT data, using it as the starting point of this pipeline with a Dataflow batch job does not represent real-time stream ingestion. Pub/Sub is the designed ingestion point for real-time streaming data from external producers.

**Why D is incorrect:**
Cloud SQL is a relational database (MySQL/PostgreSQL/SQL Server) designed for transactional workloads. It is not designed to ingest millions of messages per second from IoT devices. BigQuery Data Transfer Service moves data from supported sources (SaaS connectors) on a scheduled batch basis — it is not a real-time streaming mechanism.

---

### Question 8
**Correct Answer: B**

**Why B is correct:**
GKE and Compute Engine autoscalers support configuring separate behaviors for scale-out and scale-in. A short scale-out stabilization window allows the autoscaler to add instances quickly in response to traffic spikes. A long scale-in stabilization window (e.g., 10 minutes) prevents premature scale-in — the autoscaler waits to confirm that reduced load is sustained before removing instances. Connection draining on the backend service allows the load balancer to stop sending new requests to a VM being removed from the group while allowing in-flight requests to complete (within the draining timeout window). Together, these provide the desired fast scale-out and safe scale-in behavior.

**Why A is incorrect:**
Setting the same cooldown period for both scale-out and scale-in means the autoscaler waits the same amount of time before scaling in either direction. Using only 60 seconds for scale-in may not be sufficient for long-running requests to complete before instances are terminated. Setting a long cooldown for both directions also slows down scale-out, which is undesirable for handling traffic spikes.

**Why C is incorrect:**
A time-based cron scaling approach cannot handle unpredictable traffic spikes effectively. It can be used as a supplementary mechanism, but it does not react to actual load in real time. The question specifies "unpredictable traffic spikes," which require metric-based autoscaling.

**Why D is incorrect:**
Setting the autoscaler minimum and maximum to the same value disables autoscaling entirely, resulting in a fixed-size instance group. This provides no elasticity and would result in over-provisioning (wasteful during low traffic) or under-provisioning (service degradation during traffic spikes).

---

### Question 9
**Correct Answer: C**

**Why C is correct:**
Terraform by HashiCorp is a declarative, cloud-agnostic IaC tool that uses provider plugins to manage resources across multiple cloud providers (Google Cloud, AWS, Azure, and many others). Terraform maintains a state file that tracks the current state of deployed infrastructure, enabling it to calculate diffs (plans) and apply only the necessary changes. It uses HCL (HashiCorp Configuration Language) for configuration. The question's requirements — declarative, provider-based, state file, cloud-agnostic — are the defining characteristics of Terraform.

**Why A is incorrect:**
Bash scripts using the `gcloud` CLI are imperative (procedural), not declarative. They do not maintain a state file, so re-running a script can create duplicate resources. They are also Google Cloud-specific and require manual idempotency handling.

**Why B is incorrect:**
Deployment Manager is Google Cloud's native IaC tool and is declarative with YAML/Jinja2 templates. However, it is Google Cloud-specific (not cloud-agnostic) and is in maintenance mode — Google recommends Terraform or Config Connector for new deployments. The "cloud-agnostic" requirement in the question rules out Deployment Manager.

**Why D is incorrect:**
Helm is a package manager for Kubernetes that uses "charts" (templated Kubernetes YAML manifests) to deploy and manage Kubernetes applications. While it is declarative and maintains a release history, it is specifically for Kubernetes resources and cannot manage Google Cloud infrastructure resources like VPCs, VMs, or Cloud SQL instances.

---

### Question 10
**Correct Answer: B**

**Why B is correct:**
A private GKE cluster with private nodes removes external IP addresses from all worker nodes. Configuring a private endpoint for the control plane (API server) makes the Kubernetes API server accessible only via an internal IP address within the VPC, not from the public internet. By setting authorized networks to the on-premises IP ranges (reachable via Cloud Interconnect), only those specific IP ranges can reach the private API endpoint. This fully satisfies all security requirements: no public API server, no public node IPs, and developer access via Interconnect.

**Why A is incorrect:**
A firewall rule blocking port 443 on a public cluster still leaves the Kubernetes API server publicly exposed and discoverable. Firewalls can be misconfigured or bypassed. The security team's requirement is that the API server "must not be accessible from the public internet" — a private cluster with no public endpoint is the correct enforcement mechanism.

**Why C is incorrect:**
GKE Autopilot in a public configuration still exposes the control plane to the public internet, violating the security requirement. While Autopilot is excellent for reducing operational overhead, the public/private configuration is a separate choice from the cluster mode (Standard vs. Autopilot).

**Why D is incorrect:**
Username/password authentication for the Kubernetes API server is deprecated in GKE and should not be used. Having the API server publicly accessible, even with authentication, exposes it to credential brute force attacks, vulnerability exploitation, and other internet-based threats. This does not meet the "not accessible from the public internet" requirement.

---

### Question 11
**Correct Answer: C**

**Why C is correct:**
Identity-Aware Proxy (IAP) TCP tunneling allows you to create an encrypted tunnel to a Compute Engine VM's SSH port (22) through Google's IAP infrastructure, without the VM requiring an external IP address or a VPN. The `gcloud compute ssh INSTANCE_NAME --tunnel-through-iap` command handles the tunneling automatically. Access is controlled by IAP-level IAM policies (`roles/iap.tunnelResourceAccessor`), providing strong authentication without network exposure.

**Why A is incorrect:**
Assigning and then removing a temporary external IP address is operationally risky (you might forget to remove it), requires firewall rule changes, and briefly exposes the VM to the internet. It is not a best-practice approach and adds unnecessary steps compared to IAP tunneling.

**Why B is incorrect:**
Cloud Shell has internet access and can reach VMs using their public IPs, but it cannot directly SSH to VMs using internal-only IP addresses unless it is connected to the same VPC (Cloud Shell uses its own VM in a separate Google-managed project). Cloud Shell does not have native connectivity to private VMs on private subnets without IAP or VPN.

**Why D is incorrect:**
Deploying a bastion host is a valid approach but requires deploying and maintaining an additional VM, configuring security for the bastion itself, managing SSH keys on the bastion, and incurring additional compute costs. IAP TCP tunneling is simpler, more secure, and requires no additional infrastructure.

---

### Question 12
**Correct Answer: C**

**Why C is correct:**
Cloud Storage Object Lifecycle Management rules are a native, fully managed feature that automatically deletes (or transitions) objects based on configurable conditions without any custom code or scheduled jobs. Setting `action: Delete` with `condition: age: 365` causes Cloud Storage to automatically delete any object that is 365 days old or older. Google evaluates lifecycle rules daily, and the feature scales to any number of objects with no operational overhead.

**Why A is incorrect:**
Writing a Python script and scheduling it with Cloud Scheduler is a valid engineering approach, but it is significantly more complex than using native lifecycle rules. The script must handle pagination for millions of objects, manage errors and retries, and be maintained over time. Lifecycle Management handles all of this automatically and is the purpose-built solution.

**Why B is incorrect:**
Object Versioning keeps multiple versions of an object when it is overwritten or deleted, which is a data protection feature — the opposite of deletion. A Retention Policy prevents objects from being deleted before the retention period expires. These features work against the goal of deleting objects after 365 days, not in support of it.

**Why D is incorrect:**
BigQuery cannot directly delete objects in Cloud Storage. BigQuery can query Cloud Storage data via external tables, but object management operations (delete, move, etc.) must be performed through the Cloud Storage API or its native management features like lifecycle rules.

---

### Question 13
**Correct Answer: B**

**Why B is correct:**
GKE's rolling node upgrade process first upgrades the control plane (which does not impact running workloads — the control plane and data plane are decoupled), then performs a surge upgrade on node pools. With surge upgrades, you configure `maxSurge` (number of additional nodes to create during upgrade) and `maxUnavailable` (number of nodes that can be unavailable at once). Setting `maxSurge=1` and `maxUnavailable=0` means GKE creates a new upgraded node, drains Pods from an old node (allowing them to reschedule on the new node), then deletes the old node — all without reducing capacity or causing downtime to Pods.

**Why A is incorrect:**
Deleting and recreating the cluster causes complete downtime for all workloads. All Pods, Services, ConfigMaps, Secrets, and PersistentVolumes (except those backed by external storage) would be lost. This is a destructive, high-risk approach that violates the zero-downtime requirement.

**Why C is incorrect:**
Changing the Kubernetes version in the node pool configuration does trigger an upgrade, but the description of "immediately restarts all nodes simultaneously" is incorrect and describes what happens when `maxSurge=0` and `maxUnavailable` equals all nodes — which would cause complete downtime. The correct behavior with proper surge upgrade settings is a rolling replacement, which is option B.

**Why D is incorrect:**
Manually draining all nodes at once removes all Pods from all nodes simultaneously. Unless there are enough spare nodes to reschedule all Pods, this causes complete workload downtime. GKE's surge upgrade mechanism manages this process automatically and safely.

---

### Question 14
**Correct Answer: B**

**Why B is correct:**
A Compute Engine VM restart generates an `uptime` metric drop (the instance uptime resets to 0). A Cloud Monitoring alerting policy on the `compute.googleapis.com/instance/uptime` metric can detect this. For the Slack notification, you can configure a Webhook notification channel in Cloud Monitoring pointing directly to a Slack incoming webhook URL (this is supported natively), or use a Pub/Sub notification channel that triggers a Cloud Run function to format and post the message to Slack for richer formatting.

**Why A is incorrect:**
VPC Flow Logs capture IP traffic flowing in and out of VM network interfaces. A VM restart does not generate distinctive flow log data that reliably identifies a restart event. Admin Activity audit logs (via Cloud Logging log-based metrics) are a better source for restart events, but the question asks about Cloud Monitoring alerting, not log-based alerts exclusively.

**Why C is incorrect:**
Polling the Compute Engine API every minute with a Cloud Function introduces up to one minute of delay in detecting a restart. It is also more expensive (Cloud Function invocations), complex to implement, and less efficient than Cloud Monitoring's native metric-based alerting, which evaluates data every minute automatically.

**Why D is incorrect:**
Cloud Audit Logs do capture instance stop events as Admin Activity logs. However, configuring email alerts from Cloud Audit Logs requires creating a log-based metric and then a Cloud Monitoring alert on that metric — email only (not Slack). The question asks specifically for a Slack channel notification, which requires a Webhook or Pub/Sub → Cloud Function → Slack approach as described in option B.

---

### Question 15
**Correct Answer: B**

**Why B is correct:**
Billing export to BigQuery provides granular, line-item cost data including service, SKU (which identifies storage class and operation type for Cloud Storage), resource labels, and usage amounts. By querying this data with SQL, you can group costs by bucket (using resource labels or resource names), storage class, and region to identify the highest-cost buckets precisely. Cloud Monitoring provides bucket-level storage metrics (e.g., `storage.googleapis.com/storage/total_bytes` broken down by storage class) to see usage without cost data. Together, these two tools provide a complete picture.

**Why A is incorrect:**
Manually clicking through the Cloud Storage console to view each bucket's storage usage and summing the values is operationally impractical for large environments with many buckets. It also does not show egress costs or a breakdown by storage class across all buckets simultaneously.

**Why C is incorrect:**
Cloud Trace captures request latency data for distributed applications. It is a performance debugging tool, not a cost analysis tool. It shows how many API calls are made and how long they take, not how much storage is consumed or what the associated costs are.

**Why D is incorrect:**
While Google Cloud Support can assist with complex billing inquiries, submitting a support ticket to get a cost breakdown is slow, creates dependency on Google's support SLAs, and is unnecessary when self-service tools (BigQuery billing export, Cloud Monitoring metrics) provide exactly this information on-demand.

---

### Question 16
**Correct Answer: B**

**Why B is correct:**
When a Cloud Run service returns HTTP 500 errors, the application code or its dependencies are generating unhandled exceptions. Cloud Run automatically captures application stdout/stderr as structured log entries in Cloud Logging. Filtering logs by severity `ERROR` in the **Logs** tab of the Cloud Run service console immediately surfaces the relevant error messages and stack traces, which typically reveal the exact cause (missing environment variable, dependency failure, out-of-memory error, downstream service unavailable, etc.). Cloud Trace correlates the HTTP 500 responses with their distributed traces to confirm which code path is failing and show upstream/downstream context.

**Why A is incorrect:**
Rolling back to the previous revision is a valid *mitigation* to restore service to users, but it does not diagnose the root cause. If you roll back immediately without investigating, the same bug may reappear in the next deployment. For the "fastest path to diagnosis," you should investigate concurrently with (or before) a rollback decision.

**Why C is incorrect:**
Increasing CPU and memory limits and redeploying is a guess-based approach. If the 500 errors are caused by a code bug, database connection failure, or misconfigured environment variable — which are the most common causes — more resources will not fix anything. This approach wastes time without providing diagnostic information.

**Why D is incorrect:**
VPC Flow Logs capture network-level TCP/IP traffic metadata (source IP, destination IP, ports, bytes transferred). They do not capture application-layer HTTP status codes, application error messages, or stack traces. HTTP 500 errors are application-level errors, not network-level dropped connections. VPC Flow Logs would not reveal the cause of a 500 error.

---

### Question 17
**Correct Answer: A**

**Why A is correct:**
Granting `roles/bigquery.dataEditor` on the *specific BigQuery dataset* (not the project) follows the principle of least privilege: the colleague gains exactly what they need (read/write access to that dataset) and nothing more. The time-limited nature of the access is enforced operationally by revoking the role after the task is complete. Using a dataset-level IAM binding rather than a project-level binding minimizes the scope of access.

**Why B is incorrect:**
Sharing credentials is a fundamental security violation. It circumvents audit logging (all actions appear as the credential owner, not the colleague), makes it impossible to revoke access without changing the owner's password, and violates Google's Terms of Service regarding credential sharing.

**Why C is incorrect:**
`roles/editor` is a basic project-level role that grants read and write access to almost all resources in the project. This is far broader than what is needed for a one-time BigQuery migration. The colleague would have the ability to modify or delete VMs, Cloud Storage buckets, databases, and other sensitive resources — a clear violation of least privilege.

**Why D is incorrect:**
`roles/owner` grants full control over the project, including the ability to modify IAM policies, access billing, and delete the project itself. This is the most permissive role and should never be granted for a temporary, scoped task like a data migration into a single dataset.

---

### Question 18
**Correct Answer: C**

**Why C is correct:**
Creating a custom IAM role with exactly the required permissions (`compute.instances.list` and `compute.instances.get`) is the most precise application of the principle of least privilege. The `gcloud iam roles create` command or the IAM console allows you to specify exactly which permissions to include. This ensures users get only what they need and nothing more.

**Why A is incorrect:**
Cloning `roles/compute.viewer` and removing permissions is technically valid but is a more complex process. The `compute.viewer` predefined role contains many additional permissions beyond just `list` and `get` for instances (it includes permissions for networks, disks, images, firewall rules, etc.). Removing them all is error-prone. Creating a role from scratch with only the needed permissions (option C) is cleaner and more precise.

**Why B is incorrect:**
`roles/compute.admin` grants full administrative control over all Compute Engine resources, including the ability to create, delete, start, stop, and modify instances. Granting admin and relying on Organization Policy to block modifications is not how IAM works — Organization Policies do not restrict IAM role capabilities in this way. This violates least privilege.

**Why D is incorrect:**
`roles/viewer` is a basic project-level role that grants read access to all resources across the entire project, not just Compute Engine instances. While it does restrict write operations, it grants far broader read access than needed (Cloud Storage, BigQuery, Cloud SQL, etc.). It also grants viewer access to billing and project metadata, which may not be appropriate.

---

### Question 19
**Correct Answer: B**

**Why B is correct:**
Customer-Managed Encryption Keys (CMEK) allow you to use encryption keys that you create and manage in Cloud Key Management Service (Cloud KMS) to encrypt data at rest in Cloud SQL (and other supported services). With CMEK, Google uses your key to encrypt the data — but only when your key is available. If you revoke or destroy the key, Google cannot decrypt the data. You control the key rotation schedule. This directly addresses the compliance requirement that encryption keys be controlled by your organization, not Google, and that data remain inaccessible even to Google employees.

**Why A is incorrect:**
SSL/TLS encryption protects data *in transit* (between the client and the Cloud SQL instance over the network). It does not affect how data is encrypted *at rest* on the underlying storage. The compliance requirement is about encryption key management for data at rest.

**Why C is incorrect:**
Private IP for Cloud SQL restricts *network access* to the instance — it ensures only resources within the VPC can connect to the database. It has no effect on how the data is encrypted at rest or who controls the encryption keys. A Google employee with storage-level access could still read the encrypted data using Google's default encryption keys.

**Why D is incorrect:**
Transparent Data Encryption (TDE) is a concept from SQL Server and Oracle. Cloud SQL is a fully managed service — you do not have access to the underlying OS or database engine to install plugins. Cloud SQL provides its own encryption mechanisms, and CMEK is the supported method for customer-controlled encryption keys in Cloud SQL.

---

### Question 20
**Correct Answer: B**

**Why B is correct:**
Creating a dedicated Google service account and assigning it only the `roles/cloudtranslate.user` role follows the principle of least privilege. Configuring Cloud Run to run as this specific service account (via the "Service account" field in Cloud Run deployment settings) means the Cloud Run service automatically authenticates as this service account using Application Default Credentials (ADC) — no key files are created or stored. This is the recommended, secure pattern for granting Cloud Run services access to Google Cloud APIs.

**Why A is incorrect:**
The default Compute Engine service account is a broadly permissioned account used by Compute Engine VMs and (by default) GKE nodes. Assigning it to a Cloud Run service unnecessarily broadens the service's access to all the permissions that account holds (which may include access to Cloud Storage, Pub/Sub, and other services). This violates least privilege.

**Why C is incorrect:**
API keys can be used with some Google Cloud APIs (including Cloud Translation), but they are a less secure authentication method. API keys embedded in environment variables can be easily exfiltrated if the container is compromised. API keys also do not have the same fine-grained IAM integration as service accounts and cannot be scoped to specific resources or conditions. The recommended pattern is service account authentication, not API keys.

**Why D is incorrect:**
Granting `roles/cloudtranslate.user` to "all authenticated users" at the project level makes the Cloud Translation API accessible to any authenticated identity in or outside the project (depending on the "allAuthenticatedUsers" binding scope). This is a serious over-permission that could allow unauthorized services or external users to consume your Translation API quota and incur costs.

---

*End of Practice Exam 02*

---

**Score Guide:**
- 18–20 correct: Exam Ready
- 15–17 correct: Nearly Ready — review missed domains
- 12–14 correct: Needs More Study — focus on weak domains
- Below 12: Significant Review Required

---

## Quick Reference: ACE Exam Domains

| Domain | Key Topics |
|--------|-----------|
| 1 – Setting up a cloud solution environment (~20%) | Resource hierarchy, Org Policies, IAM setup, Cloud Identity, billing, APIs, networking setup, quotas |
| 2 – Planning and implementing a cloud solution (~30%) | Compute (GCE, GKE, Cloud Run, functions), storage/databases, networking, IaC (Terraform), load balancers |
| 3 – Ensuring successful operation (~30%) | Managing VMs, GKE resources, Cloud Run, storage/data, networking ops, monitoring, logging, troubleshooting |
| 4 – Configuring access and security (~20%) | IAM roles and policies, service accounts, Workload Identity, CMEK, audit logs, least privilege |
