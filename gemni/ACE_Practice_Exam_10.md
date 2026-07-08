# Google Cloud Associate Cloud Engineer (ACE) Practice Exam 01

## Practice Exam Set 01
**Duration:** 2 Hours  
**Number of Questions:** 20 Multiple-Choice Questions  
**Primary Source:** Google Cloud ACE Official Exam Guide (2026 Version)

---

### Question 1
Your organization has multiple Google Cloud projects, and your finance team needs an automated way to track and analyze cloud resource configurations, metadata, and changes over time across all projects. They want to use AI-assisted natural language queries to discover assets. Which combination of services should you use?
A. Cloud Logging and BigQuery
B. Cloud Asset Inventory and Gemini Cloud Assist
C. Deployment Manager and Cloud Billing API
D. Compute Engine VM Manager and Security Command Center

### Question 2
A development team wants to deploy a public-facing application, but they are blocked because a newly applied policy at the folder level prevents public IP allocation on Compute Engine instances. You need to ensure that this project can provision external IPs while maintaining the restriction for all other projects in the folder. What should you do?
A. Delete the organizational policy at the folder level and recreate it at the project level for every other project.
B. Modify the project's IAM policy to grant the Compute Instance Admin role to the developers.
C. Create a project-level organizational policy exception by overriding the inheritance of that specific constraint in the project's settings.
D. Use Gemini Cloud Assist to delete the constraint via the Google Cloud Console.

### Question 3
Your enterprise is migrating to Google Cloud and has an existing external identity provider (IdP) supporting SAML 2.0 / OIDC. You need to allow external engineers to access specific Google Cloud resources without manually creating or syncing duplicate user identities into Cloud Identity. Which feature should you configure?
A. Google Cloud Directory Sync (GCDS)
B. Workforce Identity Federation
C. Single Sign-On (SSO) with Cloud Identity Premium
D. Service Account Impersonation

### Question 4
Your company is planning a massive data processing campaign that requires a sudden 5x increase in regional Compute Engine vCPU availability in `us-central1`. The current project quotas are insufficient, and the product needs to be launched in 48 hours. What is the most efficient and standard operational procedure to resolve this?
A. Deploy the workload across 5 different standalone projects and combine the results.
B. Create an automated script that calls the Compute Engine API repeatedly until the quota increases.
C. Navigate to the Quotas & System Limits page in the Cloud Console, select the specific vCPU metric for `us-central1`, click "Edit Quotas", and submit a request with a business justification.
D. Open a high-severity support ticket via the Google Cloud Support Portal asking them to disable quotas for your billing account.

### Question 5
You are planning the storage configuration for a critical stateful database application running on a Compute Engine instance. The database requires extremely low sub-millisecond latency and high throughput, with the ability to dynamically scale performance independent of storage capacity. Which storage option should you choose?
A. Zonal Persistent Disk (Standard)
B. Regional Persistent Disk (SSD)
C. Google Cloud Hyperdisk
D. Cloud Storage bucket mounted via Cloud Storage FUSE

### Question 6
Your team wants to deploy a microservices application to a Google Kubernetes Engine (GKE) cluster. You want to minimize operational overhead, including node management, provisioning, and automatic scaling of the underlying infrastructure, while ensuring that pods only have private IP addresses. Which configuration should you use?
A. GKE Standard cluster with manual node pool provisioning and public endpoints.
B. GKE Autopilot cluster configured as a private cluster.
C. A regional Compute Engine Managed Instance Group running container-optimized OS.
D. GKE Autopilot cluster with public node tracking enabled.

### Question 7
You are designing an asynchronous, event-driven architecture where an upload to a Cloud Storage bucket must immediately trigger a lightweight, short-running Python script to process the uploaded image. The architecture must scale to zero when there are no uploads. Which compute option should you select?
A. Compute Engine instance with an autoscale policy based on CPU utilization.
B. GKE Autopilot cluster running a continuous deployment pipeline.
C. Cloud Run functions triggered via an Eventarc routing rule for Cloud Storage events.
D. Agent Runtime on Gemini Enterprise Agent Platform.

### Question 8
A retail company requires a fully managed relational database solution for an enterprise global e-commerce application. The database requires seamless horizontal scaling for both reads and writes, global multi-region consistency, and 99.999% availability. Which database service should you deploy?
A. Cloud SQL for PostgreSQL
B. AlloyDB for PostgreSQL
C. Cloud Spanner
D. Cloud Bigtable

### Question 9
You are managing infrastructure as code (IaC) for a large enterprise landing zone. You want to manage Google Cloud resources directly from within a Kubernetes cluster using native Kubernetes Custom Resource Definitions (CRDs) instead of maintaining external state files. Which tooling should you implement?
A. Terraform Open Source with local state storage
B. Fabric FAST framework using gcloud shell scripts
C. Config Connector
D. Helm charts deploying to Compute Engine VMs

### Question 10
Your data science team has built a specialized conversational AI assistant. They want to deploy this agent into production using a managed runtime platform designed specifically for conversational agents, integrating built-in generative AI guardrails and tools. Which compute choice is appropriate according to the newest Google Cloud guidelines?
A. Compute Engine instance with an attached NVIDIA H100 GPU
B. Agent Runtime on Gemini Enterprise Agent Platform
C. GKE Standard with a Knative serving framework
D. Cloud Run functions using Python 3.11

### Question 11
An engineer recently left your company. You must immediately revoke their SSH access to over 200 Compute Engine instances across multiple projects. Traditional SSH keys were managed manually. What is the Google Cloud best practice to ensure access is centrally managed and automatically revoked when an IAM identity is disabled?
A. Write a script to connect to all 200 VMs and delete the engineer's username from the `/etc/passwd` file.
B. Enable OS Login at the project or folder level using an organizational policy or metadata flag.
C. Delete the project and restore it from a backup.
D. Change the external IP addresses of all 200 Compute Engine instances.

### Question 12
You are operating a GKE Autopilot cluster. An application pod is repeatedly crashing due to an Out-Of-Memory (OOM) error. You need to adjust the resource allocations for this deployment. What is the correct way to handle this in GKE Autopilot?
A. Edit the GKE cluster definition to add larger Compute Engine machine types to the node pool.
B. Modify the deployment's Kubernetes manifest to increase the `resources.requests.memory` field for the container.
C. Run `gcloud compute instances set-machine-type` on the underlying Autopilot nodes.
D. Configure a Vertical Pod Autoscaler (VPA) to override Autopilot limits by running a custom bash script inside the pod.

### Question 13
You have an application running on Cloud Run. You want to deploy a new version (`v2`) but minimize risk by routing only 10% of production traffic to it initially, leaving 90% on the stable version (`v1`). How should you achieve this?
A. Deploy `v2` as a completely new Cloud Run service and use Cloud DNS to split traffic at the DNS level.
B. Deploy `v2` as a new revision without routing traffic, then adjust the service's traffic splitting parameters to send 10% to `v2` and 90% to `v1`.
C. Configure an external HTTP(S) Load Balancer with two backend buckets pointing to each version.
D. Deploy `v2` over `v1` and set the auto-scaling minimum instances to 1 for `v2`.

### Question 14
Your company must store regulatory data in a Cloud Storage bucket for 7 years. To minimize costs, any data older than 30 days should automatically transition to Archive storage. Additionally, objects must be encrypted using keys managed by your security team. Which configuration fulfills these requirements?
A. Use a gcloud script running daily on a cron job to change object storage classes; use Google-managed encryption keys.
B. Configure a Cloud Storage Object Lifecycle Management policy with an action to transition objects to `ARCHIVE` when their age is greater than 30 days, and configure the bucket to use Customer-Managed Encryption Keys (CMEK) via Cloud KMS.
C. Create a Dataflow pipeline that reads objects, transforms them to Archive class, and rewrites them; use a third-party encryption tool before upload.
D. Set the bucket's default storage class to Archive and use basic IAM permissions to prevent data access.

### Question 15
A critical database fleet consisting of multiple Cloud SQL and AlloyDB instances is showing performance degradation. Users complain about slow queries. You need a centralized dashboard to analyze the performance of the database fleet, identify slow-running queries, and get AI-powered index recommendations. Which tools should you use?
A. Cloud Logging and the standard Compute Engine dashboard
B. Database Center, Query Insights, and Index Advisor
C. Cloud Trace and Cloud Profiler
D. Personalized Service Health dashboard and Cloud NAT logs

### Question 16
You need to implement an enterprise-wide logging strategy. Security compliance dictates that all firewall logs and VPC Flow Logs must be retained for 365 days in a queryable format within Google Cloud, while operational logs should only be kept for 30 days. You want to minimize costs and administrative overhead. How should you design this?
A. Export all logs to an on-premises syslog server using an open-source logging agent.
B. Configure a Log Router with a sink to send firewall and VPC Flow Logs to a dedicated Log Bucket with a 365-day retention period, and send operational logs to a default Log Bucket with a 30-day retention period. Enable Log Analytics on the security log bucket.
C. Create a cron job on a Compute Engine instance that copies logs from Cloud Logging to a Cloud Storage bucket every night.
D. Use the Ops Agent on every VM to filter out security logs before they reach Cloud Logging.

### Question 17
A junior administrator needs to view IAM policies across projects but should not be allowed to modify them or view any underlying application data. Which IAM role type and specific role should you grant following the principle of least privilege?
A. Basic Role: Viewer (`roles/viewer`)
B. Custom Role: `roles/iam.policyModifier`
C. Predefined Role: Security Reviewer (`roles/iam.securityReviewer`)
D. Predefined Role: Project IAM Admin (`roles/resourcemanager.projectIamAdmin`)

### Question 18
Your CI/CD pipeline running on an on-premises Jenkins server needs to deploy applications to Cloud Run. To maximize security, you want to avoid downloading long-lived JSON service account keys onto the on-premises hardware. What is the recommended strategy?
A. Hardcode your personal user credentials into the Jenkins pipeline configuration.
B. Set up Workload Identity Federation to allow the on-premises Jenkins server to exchange its credentials for short-lived, auto-expiring Google Cloud service account tokens.
C. Create a service account, generate a JSON key file, encrypt it, and store it in a public Cloud Storage bucket.
D. Open firewall port 22 on all target resources to allow direct Jenkins SSH connections.

### Question 19
You are configuring network security for a multi-tier application. Frontend VMs should be able to communicate with Backend VMs, but Database VMs should only accept traffic from Backend VMs. Instead of managing IP address blocks inside your firewall rules, you want a secure, dynamic, metadata-driven solution that works across VPC networks. What should you use?
A. Traditional VPC firewall rules based on source and destination IP CIDR blocks.
B. Cloud Next Generation Firewall (Cloud NGFW) policies using secure Tags assigned to the respective VM instances.
C. Network Service Tiers set to Standard Tier for all instances.
D. Cloud NAT configured to mask the IP addresses of the Database VMs.

### Question 20
You are deploying a containerized microservice to a GKE cluster that needs to read files from a specific Cloud Storage bucket. How should you configure access following security best practices?
A. Grant the GKE cluster's default Compute Engine service account full Editor permissions at the project level.
B. Embed a service account JSON key file directly inside the container image's Dockerfile.
C. Configure Workload Identity (GKE Workload Identity Federation) to bind a Kubernetes Service Account used by the Pod to a dedicated Google Cloud Service Account that has the Storage Object Viewer role on that specific bucket.
D. Use an environment variable inside the Pod spec to store your personal user password.

---

## Answer Key and Explanations

### Question 1
**Correct Answer:** B  
**Why B is correct:** Cloud Asset Inventory provides a centralized inventory of all Google Cloud resources, metadata, and historical records across projects, folders, and organizations. Gemini Cloud Assist integrates directly with Cloud Asset Inventory, enabling cloud administrators and finance teams to analyze resource configurations and cost patterns using intuitive natural-language queries.  
**Why A is incorrect:** Cloud Logging captures real-time log events, and while logs can be exported to BigQuery for analysis, it does not maintain a structural, stateful asset metadata inventory or offer AI-driven natural language exploration out of the box.  
**Why C is incorrect:** Deployment Manager is a legacy Infrastructure-as-Code service used to provision resources, not an inventory tracking or analysis tool. The Cloud Billing API is for programmatically managing billing accounts, not for deep structural asset discovery.  
**Why D is incorrect:** VM Manager automates OS patch management and inventory for Compute Engine virtual machines specifically, rather than all resource types across projects. Security Command Center is tailored for vulnerability scanning and risk detection, not general asset tracking or financial resource exploration.

### Question 2
**Correct Answer:** C  
**Why C is correct:** In Google Cloud's resource hierarchy, organization policies are inherited from higher levels (Organization -> Folders -> Projects). However, an administrator can set a project-level organizational policy that overrides the inherited constraint for that specific project, allowing tailored exceptions while keeping the rule active for the rest of the folder.  
**Why A is incorrect:** Deleting the folder-level policy and manually recreating it across dozens or hundreds of projects creates severe administrative overhead, scales poorly, and introduces security gaps if a project is missed.  
**Why B is incorrect:** IAM roles control identity permissions, but they cannot bypass or override an Organization Policy constraint. Even an administrator with full Compute Instance Admin access will be blocked from provisioning public IPs if the organizational constraint is active.  
**Why D is incorrect:** Gemini Cloud Assist provides operational guidance and suggestions but does not possess authorization to bypass hierarchy controls or delete constraints without proper structural modifications via the resource settings.

### Question 3
**Correct Answer:** B  
**Why B is correct:** Workforce Identity Federation is designed explicitly to allow external identity providers (like Okta, Azure AD, or Ping Identity) to authenticate users directly against Google Cloud via SAML 2.0 or OIDC. This eliminates the need to manually provision or synchronize user identities into Cloud Identity directories, streamlining governance.  
**Why A is incorrect:** Google Cloud Directory Sync (GCDS) requires active synchronization and provisions actual duplicate user accounts within Cloud Identity, which violates the requirement to avoid manual creation or syncing.  
**Why C is incorrect:** Single Sign-On (SSO) with Cloud Identity Premium allows users to log in using external credentials, but it still requires user objects to exist and be synchronized inside the Cloud Identity directory.  
**Why D is incorrect:** Service Account Impersonation allows an existing identity to take on the permissions of a service account. It does not solve the initial problem of federating external human identities without accounts.

### Question 4
**Correct Answer:** C  
**Why C is correct:** Google Cloud enforces quotas to protect users from unexpected billing spikes and prevent resource exhaustion. The standard, recommended operational method to increase quotas is navigating to the "Quotas & System Limits" section of the console, selecting the specific metric and region, and submitting a modification request with a professional business justification. This request is often reviewed and fulfilled automatically or rapidly by automated tooling or support engineers.  
**Why A is incorrect:** Deploying across multiple standalone projects duplicates administrative overhead, spreads the architecture needlessly, and doesn't guarantee resource availability since quotas apply per project individually.  
**Why B is incorrect:** Repeatedly calling the API will not modify your hard project limits; it will simply result in API rate-limiting errors (`429 Too Many Requests`).  
**Why D is incorrect:** Google Cloud support cannot completely "disable" quotas for an account, as quotas are structural safeguards. Quotas must be managed and increased through the designated interface rather than broad support tickets.

### Question 5
**Correct Answer:** C  
**Why C is correct:** Google Cloud Hyperdisk is the modern, next-generation block storage service that completely decouples storage capacity from performance metrics. For a critical database needing sub-millisecond latencies, Hyperdisk allows independent scaling of IOPS and Throughput, ensuring optimal tuning without forcing the purchase of unnecessary disk space.  
**Why A is incorrect:** Zonal Persistent Disk (Standard) is backed by traditional spinning HDDs, which cannot deliver sub-millisecond latencies or high IOPS required by critical stateful databases.  
**Why B is incorrect:** Regional Persistent Disk (SSD) provides synchronous data replication across two zones within a region for high availability, but performance is tied directly to disk size and it does not allow performance scaling independent of capacity like Hyperdisk.  
**Why D is incorrect:** Cloud Storage FUSE allows mounting a bucket as a file system, but it relies on object storage, which introduces high latency and is completely unsuitable for transactional, low-latency block-storage databases.

### Question 6
**Correct Answer:** B  
**Why B is correct:** GKE Autopilot is the hands-off operational mode for Kubernetes where Google manages the underlying nodes, provisioning, security patching, and scaling. Configuring the Autopilot cluster as a private cluster ensures that the nodes and pods are assigned internal private IP addresses only, securing them from direct public internet routing.  
**Why A is incorrect:** GKE Standard requires the cloud engineer to manage, configure, and maintain individual node pools, scaling parameters, and OS updates, which increases operational overhead. Public endpoints violate the requirement for private IP addresses.  
**Why C is incorrect:** Managed Instance Groups (MIGs) can run containers via Container-Optimized OS, but this represents self-managed infrastructure without native Kubernetes orchestration, scaling, and advanced container services.  
**Why D is incorrect:** Public node tracking or public cluster configurations allocate external IP addresses, failing the requirement to maintain strict private IP addresses for pods.

### Question 7
**Correct Answer:** C  
**Why C is correct:** Cloud Run functions (formerly Cloud Functions) represent the primary event-driven serverless runtime on Google Cloud. It scales automatically to zero when there is no load, avoiding ongoing compute costs. Eventarc is the modern standard event routing fabric that natively intercepts object change notifications from Cloud Storage and delivers them directly to Cloud Run functions.  
**Why A is incorrect:** A Compute Engine instance incurs continuous baseline costs even when scaling down, and cannot reliably scale down to absolute zero instances instantly. It also requires custom scripting to poll or listen for storage bucket changes.  
**Why B is incorrect:** Using a full GKE Autopilot cluster for a single lightweight event-driven script introduces unnecessary structural complexity, and Kubernetes pods do not naturally scale to zero based on storage events without complex KEDA setups.  
**Why D is incorrect:** Agent Runtime on Gemini Enterprise Agent Platform is optimized for executing conversational AI models and agents, not for serving generic, event-driven image processing scripts.

### Question 8
**Correct Answer:** C  
**Why C is correct:** Cloud Spanner is Google's enterprise-grade, globally distributed relational database. It combines relational semantics (SQL, ACID transactions) with horizontal scaling for both reads and writes across multiple regions, backed by a 99.999% availability SLA with strong consistency.  
**Why A is incorrect:** Cloud SQL is a managed relational database but does not scale horizontally for *writes* globally, and does not provide 99.999% multi-region availability with strong horizontal scale.  
**Why B is incorrect:** AlloyDB for PostgreSQL is an elite, high-performance relational database optimized for analytics and enterprise workloads, but its write architecture is inherently regional and does not support global horizontal write scaling like Spanner.  
**Why D is incorrect:** Cloud Bigtable is a NoSQL wide-column database. While it scales horizontally and offers high performance, it does not support relational schemas, complex SQL queries, or multi-region synchronous ACID transactions.

### Question 9
**Correct Answer:** C  
**Why C is correct:** Config Connector is a Kubernetes add-on that allows engineers to manage Google Cloud resources directly through Kubernetes manifests and Custom Resource Definitions (CRDs). Since Kubernetes acts as the single source of truth and enforces continuous reconciliation, external state files (like those used in traditional Terraform) are not required.  
**Why A is incorrect:** Terraform Open Source relies heavily on external state files (either local or stored in a Cloud Storage bucket) to track resource state, which explicitly violates the user's requirement.  
**Why B is incorrect:** Fabric FAST is an enterprise blueprint framework, but it relies on Terraform and standard deployment structures rather than treating a Kubernetes cluster as a native infrastructure orchestrator without state files.  
**Why D is incorrect:** Helm charts are packagers for Kubernetes applications, not a native mechanism to manage underlying cloud infrastructure resources like databases or VPCs unless paired with a tool like Config Connector.

### Question 10
**Correct Answer:** B  
**Why B is correct:** Agent Runtime on Gemini Enterprise Agent Platform (formerly known as Vertex AI Agent Engine) is Google Cloud's dedicated serverless runtime platform built specifically for hosting, scaling, and managing generative AI agents and workflows with built-in ecosystem integrations.  
**Why A is incorrect:** Deploying a raw Compute Engine instance requires manually managing the OS, NVIDIA driver installations, microservice scaffolding, and auto-scaling, which introduces significant operational overhead compared to a managed runtime platform.  
**Why C is incorrect:** GKE Standard with Knative serving provides a serverless framework for general containerized apps, but it lacks built-in generative AI agent tools, prompt-tracking configurations, and out-of-the-box Gemini governance features.  
**Why D is incorrect:** Cloud Run functions can execute Python scripts, but they are bounded by execution time limits and lack the specific managed framework designed for hosting conversational agent engines.

### Question 11
**Correct Answer:** B  
**Why B is correct:** OS Login is the Google Cloud best practice for managing Linux access to Compute Engine instances. By enabling OS Login, VM access is tied directly to the user's IAM identity. When the employee leaves and their IAM account is disabled or deleted, their ability to log in to all 200 virtual machines is instantly and automatically revoked across the enterprise.  
**Why A is incorrect:** Manually running scripts to log into 200 individual instances to modify local configuration files is slow, error-prone, leaves security vulnerabilities if a machine is offline, and scales terribly.  
**Why C is incorrect:** Deleting and restoring an entire project is a destructive, high-downtime operation that is completely unnecessary for managing user credentials.  
**Why D is incorrect:** Changing external IP addresses breaks application connectivity and networking configurations, and does not stop an authorized user from connecting via internal routes or bastion hosts.

### Question 12
**Correct Answer:** B  
**Why B is correct:** In GKE Autopilot, Google manages the underlying nodes completely. You do not manage machine types or node pools directly. To alter resource provisioning for a container, you must edit the pod's manifest (`Deployment`, `Pod`, etc.) and increase the memory allotment in the `resources.requests.memory` block. GKE Autopilot detects this requirement and automatically assigns the workload to a node with sufficient capacity.  
**Why A is incorrect:** In GKE Autopilot, node pool administration is hidden and managed by Google; cloud engineers are restricted from manually adding or altering node machine types.  
**Why C is incorrect:** Running `gcloud compute instances set-machine-type` on individual Autopilot nodes will fail because those compute resources are managed and locked down by the GKE service engine.  
**Why D is incorrect:** Using a custom bash script inside the pod cannot override Kubernetes limits or circumvent an OOM crash caused by underlying container constraints.

### Question 13
**Correct Answer:** B  
**Why B is correct:** Cloud Run natively features revision management and built-in traffic splitting. When you deploy a new version (`v2`), you can deploy it without routing any traffic to it initially. Then, you can modify the service's traffic configuration to split traffic explicitly, assigning 10% to `v2` and 90% to `v1` for safe canary testing.  
**Why A is incorrect:** Deploying `v2` as a separate service creates a completely separate URL, and splitting traffic via Cloud DNS does not guarantee exact, predictable percentage distributions or session handle safety.  
**Why C is incorrect:** Cloud Run services already have a built-in ingress system and do not require backend buckets (which are for static websites) to handle API/application traffic splits.  
**Why D is incorrect:** Overwriting `v1` completely routes 100% of traffic to `v2` immediately, and minimum instance counts control cold-start warm-ups, not traffic allocation percentages.

### Question 14
**Correct Answer:** B  
**Why B is correct:** Cloud Storage Object Lifecycle Management allows you to define rule-based actions, such as transitioning objects to `ARCHIVE` storage classes exactly when their age passes 30 days, optimizing costs automatically. Customer-Managed Encryption Keys (CMEK) via Cloud KMS give security teams full ownership and control over key rotation and access policies.  
**Why A is incorrect:** A daily gcloud cron script adds unnecessary administrative complexity, introduces a single point of failure if the script host fails, and Google-managed keys do not allow the company's security team to manage the keys.  
**Why C is incorrect:** Running a continuous Dataflow pipeline to change storage classes introduces unnecessary data processing costs and overhead for a capability natively supported by Cloud Storage.  
**Why D is incorrect:** Setting the default class to Archive forces all new objects to be Archive immediately, failing the requirement to keep them in standard or higher-performance tiers for the first 30 days.

### Question 15
**Correct Answer:** B  
**Why B is correct:** Database Center provides a unified fleet management dashboard for all databases across Google Cloud. Query Insights is a native tool built into Google Cloud's database engines that tracks slow-running queries and visualizes query performance, while Index Advisor uses automated analysis to recommend optimal database indexes to speed up execution.  
**Why A is incorrect:** Cloud Logging captures text/structured logs, and Compute Engine dashboards show generic infrastructure metrics (CPU, Memory, Disk I/O) but cannot provide query-level internal analysis or database index recommendations.  
**Why C is incorrect:** Cloud Trace and Cloud Profiler are application performance management (APM) tools focused on application source code latency and call graphs, not automated internal indexing or centralized database fleet governance.  
**Why D is incorrect:** The Personalized Service Health dashboard displays global Google Cloud infrastructure outages and service degradations, and Cloud NAT logs track outward network translation, neither of which analyze database queries.

### Question 16
**Correct Answer:** B  
**Why B is correct:** The Log Router intercepts all logs generated in Google Cloud. By creating dedicated sinks with specific filters, you can route firewall and VPC Flow Logs into a custom Log Bucket with its retention set to 365 days. Operational logs can remain in the default bucket with a 30-day retention period. Enabling Log Analytics on the long-term bucket allows efficient SQL analysis, keeping operations fully native, automated, and cost-effective.  
**Why A is incorrect:** Exporting logs to an on-premises syslog server requires maintaining physical infrastructure, network bandwidth, and goes against the goal of keeping logs in a queryable format "within Google Cloud."  
**Why C is incorrect:** A custom cron job script running on a VM introduces maintenance overhead, risks missing logs, and is an outdated method given Google Cloud's native, high-throughput serverless Log Router sinks.  
**Why D is incorrect:** Filtering out security logs at the VM level using the Ops Agent would prevent them from being stored at all, directly violating compliance mandates to retain them for 365 days.

### Question 17
**Correct Answer:** C  
**Why C is correct:** The predefined role Security Reviewer (`roles/iam.securityReviewer`) grants the precise permissions needed to view IAM policies, roles, and structural access control across Google Cloud resources without granting read access to the actual data inside databases, buckets, or VMs.  
**Why A is incorrect:** The basic `roles/viewer` role is overly broad. It allows the user to see configuration details of all resources in the project and can expose sensitive application setups or certain metadata, violating the principle of least privilege.  
**Why B is incorrect:** There is no standard predefined role called `roles/iam.policyModifier`, and a custom role should only be created if no predefined role fits. Furthermore, a modifier role implies write access, which violates the requirement to only view policies.  
**Why D is incorrect:** The Project IAM Admin role (`roles/resourcemanager.projectIamAdmin`) provides full administrative read and write privileges over IAM configurations, allowing the user to change permissions, which is strictly prohibited by the scenario.

### Question 18
**Correct Answer:** B  
**Why B is correct:** Workload Identity Federation allows you to configure a trust relationship between Google Cloud and an external system (like an on-premises Jenkins server, GitHub Actions, or AWS). The external workload authenticates against its native identity provider, and Google Cloud exchanges that credential for short-lived, auto-expiring OAuth 2.0 access tokens, entirely eliminating the risk of long-lived JSON key leaks.  
**Why A is incorrect:** Hardcoding human user credentials into a pipeline configuration exposes administrative accounts to leakage, violates basic corporate security frameworks, and breaks if the user updates their password.  
**Why C is incorrect:** Storing a service account JSON key file in a public bucket—even if encrypted—is an incredibly dangerous anti-pattern that exposes critical components to unauthorized external retrieval.  
**Why D is incorrect:** Opening SSH firewall ports to allow external access introduces massive network vulnerabilities and does not solve the fundamental programmatic identity problem of deploying to Cloud Run.

### Question 19
**Correct Answer:** B  
**Why B is correct:** Cloud Next Generation Firewall (Cloud NGFW) policies combined with secure Tags provide a dynamic, metadata-driven firewall solution. Secure Tags are governed securely by IAM permissions and can be referenced across peered networks and Shared VPCs, allowing infrastructure to dynamically adapt as VMs scale, without hardcoding volatile IP address blocks.  
**Why A is incorrect:** Managing raw IP CIDR blocks inside traditional firewall rules is labor-intensive, error-prone, scales poorly in dynamic environments, and requires constant updating whenever VMs are replaced or rescheduled.  
**Why C is incorrect:** Network Service Tiers (Premium vs Standard) control the routing path of internet traffic over Google's global network versus public transit; they have no effect on internal firewall rules or multi-tier access segmentation.  
**Why D is incorrect:** Cloud NAT enables instances without external IPs to access the internet safely. It does not provide firewall isolation, ingress routing rules, or security segmentation between internal database and backend tiers.

### Question 20
**Correct Answer:** C  
**Why C is correct:** GKE Workload Identity Federation is the absolute gold standard for securing containerized applications on GKE. It binds a native Kubernetes Service Account assigned to a Pod directly to a Google Cloud Service Account. The application pod automatically obtains short-lived Google Cloud credentials without needing local JSON files, adhering to the principle of least privilege.  
**Why A is incorrect:** The default Compute Engine service account has the broad Editor role by default, which violates least privilege. If any container on the cluster is compromised, the attacker would gain complete control over the entire cloud project.  
**Why B is incorrect:** Baking a static service account JSON key file into a Docker image exposes the secret to anyone with read access to the container registry, creating a severe and permanent security risk.  
**Why D is incorrect:** Storing personal user passwords in an unencrypted environment variable inside a manifest exposes administrative credentials and violates basic secrets management best practices.