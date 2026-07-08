# Google Cloud Associate Cloud Engineer
# Practice Exam 01

**Total Questions:** 20
**Time Allowed:** 2 Hours (recommended)
**Format:** Single-answer multiple choice

***

### Domain Coverage

| Domain | Weight | Questions |
|--------|--------|-----------|
| 1. Setting up a cloud solution environment | ~23% | 5 |
| 2. Planning and configuring a cloud solution | ~17% | 3 |
| 3. Deploying and implementing a cloud solution | ~25% | 5 |
| 4. Ensuring successful operation of a cloud solution | ~20% | 4 |
| 5. Configuring access and security | ~15% | 3 |

***

## Questions

***

### Question 1
*(Domain 1 — Easy)*

Your organization is setting up Google Cloud for the first time. You need to create an environment where multiple teams can work independently with separate billing visibility, but all resources must fall under a single corporate governance structure. Which Google Cloud resource hierarchy element provides the top-level governance container?

A. A project  
B. A folder  
C. An organization node  
D. A billing account  

***

### Question 2
*(Domain 1 — Easy)*

A developer needs to run `gcloud` commands from their local machine to manage Google Cloud resources. They have already installed the Google Cloud SDK. What is the correct first step to authenticate the CLI with their Google account?

A. Run `gcloud config set account`  
B. Run `gcloud auth login`  
C. Run `gcloud init --account`  
D. Run `gcloud iam service-accounts keys create`  

***

### Question 3
*(Domain 1 — Medium)*

Your company has three departments: Engineering, Marketing, and Finance. Each department must have isolated environments (dev, staging, prod), and each environment must have separate billing reports. The Finance department must not be able to view Engineering's spending. What is the recommended way to structure this in Google Cloud?

A. Create one project per department and use labels for environments  
B. Create a single organization with folders per department, and separate projects per environment under each folder  
C. Use a single project and separate VPCs for each department and environment  
D. Create three billing accounts, one per department, and a single project under each  

***

### Question 4
*(Domain 1 — Medium)*

You are setting up a new Google Cloud project and need to enable the Compute Engine API before your team can start deploying virtual machines. Which command correctly enables the Compute Engine API for the current project?

A. `gcloud services enable compute.googleapis.com`  
B. `gcloud api enable compute`  
C. `gcloud compute enable-api --project=my-project`  
D. `gcloud config enable compute.googleapis.com`  

***

### Question 5
*(Domain 1 — Hard)*

Your organization wants to enforce a policy that prevents any project within a specific folder from having external IP addresses assigned to Compute Engine instances. The policy must apply automatically to all new projects created in that folder and override individual project-level settings. What is the correct approach?

A. Create a custom IAM role that denies external IP creation and assign it to all project owners in the folder  
B. Apply an Organization Policy using the `constraints/compute.vmExternalIpAccess` constraint at the folder level  
C. Use VPC firewall rules at the folder level to block external IP traffic  
D. Configure a Cloud Armor security policy that blocks external IP assignment  

***

### Question 6
*(Domain 2 — Easy)*

Your application requires a managed relational database that supports PostgreSQL and needs automatic storage increases, automated backups, and high availability with failover. Which Google Cloud service best meets these requirements?

A. BigQuery  
B. Cloud Spanner  
C. Cloud SQL  
D. Firestore  

***

### Question 7
*(Domain 2 — Medium)*

You are planning a deployment of a web application that will receive unpredictable traffic bursts. The application is stateless and containerized. You need automatic scaling based on HTTP request load with minimal operational overhead. What is the best compute option?

A. A Compute Engine managed instance group with autoscaling  
B. Cloud Run  
C. Google Kubernetes Engine (GKE) with manual node provisioning  
D. Cloud Functions with a fixed concurrency setting  

***

### Question 8
*(Domain 2 — Hard)*

A financial services company needs to process streaming transactions in real time, apply transformations, and store results in BigQuery for analytics. The pipeline must handle late-arriving data and guarantee exactly-once processing semantics. Which Google Cloud architecture best satisfies these requirements?

A. Pub/Sub → Cloud Functions → BigQuery streaming insert  
B. Pub/Sub → Dataflow (Apache Beam pipeline with windowing) → BigQuery  
C. Pub/Sub → Cloud Run → Cloud SQL → BigQuery Data Transfer Service  
D. Cloud Storage → Dataproc → BigQuery  

***

### Question 9
*(Domain 3 — Easy)*

You need to deploy a simple containerized web application to Google Cloud with the least amount of infrastructure management. The application should automatically scale to zero when there is no traffic. Which service should you use?

A. Google Kubernetes Engine (GKE)  
B. Compute Engine with a startup script  
C. Cloud Run  
D. App Engine Flexible Environment  

***

### Question 10
*(Domain 3 — Easy)*

You are deploying a new version of your App Engine standard environment application. You want to test the new version with 10% of production traffic before fully rolling it out. Which App Engine feature allows this?

A. App Engine warmup requests  
B. Traffic splitting  
C. App Engine dispatch rules  
D. Version pinning  

***

### Question 11
*(Domain 3 — Medium)*

Your team uses Deployment Manager to provision Google Cloud infrastructure. After updating a configuration file to add a new Cloud Storage bucket, you want to preview the changes without applying them. Which command should you run?

A. `gcloud deployment-manager deployments update my-deployment --config config.yaml`  
B. `gcloud deployment-manager deployments update my-deployment --config config.yaml --preview`  
C. `gcloud deployment-manager deployments create my-deployment --config config.yaml --dry-run`  
D. `gcloud deployment-manager deployments describe my-deployment --config config.yaml`  

***

### Question 12
*(Domain 3 — Medium)*

You need to deploy a GKE cluster and immediately apply a Kubernetes Deployment manifest stored in a local file called `app-deployment.yaml`. What is the correct sequence of commands?

A. `gcloud container clusters create my-cluster` then `kubectl apply -f app-deployment.yaml`  
B. `gcloud container clusters create my-cluster` then `gcloud kubectl apply -f app-deployment.yaml`  
C. `kubectl create cluster my-cluster` then `kubectl apply -f app-deployment.yaml`  
D. `gcloud container clusters create my-cluster --deploy app-deployment.yaml`  

***

### Question 13
*(Domain 3 — Hard)*

You manage a GKE workload that must access a Cloud SQL instance. The application is deployed in a GKE pod. The Cloud SQL Auth Proxy is already running as a sidecar. You want to follow the principle of least privilege for the database connection without storing credentials in the pod. What is the recommended authentication approach?

A. Mount a service account JSON key file as a Kubernetes Secret and reference it in the pod spec  
B. Use Workload Identity to bind the Kubernetes ServiceAccount to a Google Service Account with the Cloud SQL Client role  
C. Use the default Compute Engine service account on the GKE node pool, which inherits the Cloud SQL Client role automatically  
D. Hardcode the database credentials in environment variables set in the Deployment manifest  

***

### Question 14
*(Domain 4 — Easy)*

You want to receive an email alert when your Compute Engine instance's CPU utilization exceeds 80% for 5 consecutive minutes. Which Google Cloud service should you configure?

A. Cloud Trace  
B. Cloud Monitoring with an alerting policy  
C. Cloud Audit Logs  
D. Error Reporting  

***

### Question 15
*(Domain 4 — Medium)*

A GKE cluster pod is continuously crashing. You need to inspect the logs from the crashed container to diagnose the root cause. Which command retrieves the logs from the previous instance of a crashed container in a pod named `api-pod`?

A. `kubectl logs api-pod`  
B. `kubectl logs api-pod --previous`  
C. `kubectl describe pod api-pod --logs`  
D. `gcloud logging read "resource.type=k8s_container" --pod=api-pod`  

***

### Question 16
*(Domain 4 — Medium)*

You need to take a snapshot of a persistent disk attached to a running Compute Engine instance to back up data. The instance must continue running during the snapshot. Which command creates an on-demand snapshot of the disk?

A. `gcloud compute instances stop my-instance && gcloud compute disks snapshot my-disk`  
B. `gcloud compute disks snapshot my-disk --zone=us-central1-a`  
C. `gcloud compute snapshots create my-snapshot --source-disk=my-disk --zone=us-central1-a`  
D. `gcloud compute backups create --disk=my-disk --zone=us-central1-a`  

***

### Question 17
*(Domain 4 — Hard)*

Your application running on Compute Engine is experiencing intermittent high latency. Cloud Monitoring shows no CPU or memory spikes. You need to identify which specific function calls within the application are contributing to the latency. Which Google Cloud observability tool should you use?

A. Cloud Logging with custom log metrics  
B. Cloud Profiler  
C. Cloud Trace  
D. Cloud Debugger  

***

### Question 18
*(Domain 5 — Easy)*

A new team member joins your organization and needs read-only access to view all resources within a single Google Cloud project, but must not be able to make any changes. Which predefined IAM role should you assign at the project level?

A. `roles/editor`  
B. `roles/viewer`  
C. `roles/browser`  
D. `roles/iam.securityReviewer`  

***

### Question 19
*(Domain 5 — Medium)*

Your application running on a Compute Engine instance needs to call the Cloud Storage API to read objects from a bucket. You want to follow security best practices and avoid storing credentials on the instance. What should you do?

A. Create a service account with the `roles/storage.objectViewer` role, and attach it to the Compute Engine instance  
B. Generate an API key in the Google Cloud Console and store it as an environment variable on the instance  
C. Create a user account with the `roles/storage.objectViewer` role and SSH the credentials to the instance  
D. Use the default service account with the `roles/editor` primitive role for simplicity  

***

### Question 20
*(Domain 5 — Hard)*

A Cloud Storage bucket contains highly sensitive financial reports. You need to ensure that objects in this bucket can only be downloaded over a corporate network (specific IP range: 203.0.113.0/24) and that no public access is ever granted to the bucket, even if a future IAM binding accidentally sets `allUsers`. What is the most robust approach?

A. Set the bucket's IAM policy to restrict access to a specific service account, and configure a VPC firewall rule  
B. Enable Uniform Bucket-Level Access, set an IAM Conditions policy restricting access by IP, and apply an Organization Policy to enforce `constraints/storage.publicAccessPrevention`  
C. Use a signed URL with a short expiration time for all downloads from the corporate network  
D. Configure VPC Service Controls around the Cloud Storage API and rely on individual bucket ACLs  

***

***

# Answer Key — Practice Exam 01

***

### Question 1

**Correct Answer: C**

**Why C is correct:**
The **Organization node** is the root of the Google Cloud resource hierarchy. It sits above folders and projects and provides a central point for applying policies, IAM bindings, and governance that cascade down to all resources. It maps to a Google Workspace or Cloud Identity domain.

**Why A is incorrect:**
A project is a basic organizational unit for resources and billing but cannot contain other projects or folders at a governance level. It is not the top-level container.

**Why B is incorrect:**
Folders are used to group projects (and other folders) but must themselves reside under an Organization node. They cannot exist independently as the top-level governance structure.

**Why D is incorrect:**
A billing account tracks spending and is linked to projects for invoicing, but it is not a resource hierarchy element that governs access or policy inheritance.

***

### Question 2

**Correct Answer: B**

**Why B is correct:**
`gcloud auth login` opens a browser-based OAuth flow that authenticates the local `gcloud` CLI with a Google account, generating user application default credentials stored locally. This is the standard first step after installing the Google Cloud SDK.

**Why A is incorrect:**
`gcloud config set account` sets which already-authenticated account the CLI uses for commands but does not perform the authentication itself. There must already be a logged-in account.

**Why C is incorrect:**
`gcloud init` initializes the SDK configuration (project, region, etc.) and can trigger `auth login` as a sub-step, but it is not the single correct "first step" for authentication only. The direct command is `gcloud auth login`.

**Why D is incorrect:**
`gcloud iam service-accounts keys create` creates a JSON key file for a *service account*, not for authenticating a human developer's local CLI. This is a different authentication pattern and not suitable here.

***

### Question 3

**Correct Answer: B**

**Why B is correct:**
Using folders per department and separate projects per environment is the Google-recommended resource hierarchy approach. Folders provide policy and IAM isolation between departments, and separate projects provide billing isolation (each project can be linked to a different billing account or generate separate billing reports), satisfying the cross-department visibility restriction.

**Why A is incorrect:**
Labels are metadata for cost attribution and reporting but do not enforce billing isolation or access control. A developer from Marketing could still see Engineering's billing data if they have the right project IAM role.

**Why C is incorrect:**
A single project with separate VPCs provides network isolation but does not provide billing isolation or IAM isolation between departments. All resources still appear under one project's billing report.

**Why D is incorrect:**
Three billing accounts with a single project each would give billing isolation but would not support the per-environment project structure (dev, staging, prod) required. It also doesn't scale well and doesn't align with Google's recommended hierarchy for enterprise organizations.

***

### Question 4

**Correct Answer: A**

**Why A is correct:**
`gcloud services enable compute.googleapis.com` is the correct, exact command to enable the Compute Engine API for the active (current) project. The service name `compute.googleapis.com` is the official API identifier.

**Why B is incorrect:**
`gcloud api enable compute` is not a valid `gcloud` command syntax. The correct command group is `gcloud services`, not `gcloud api`.

**Why C is incorrect:**
`gcloud compute enable-api` is not a valid subcommand under `gcloud compute`. There is no such command in the Google Cloud SDK.

**Why D is incorrect:**
`gcloud config enable` is not a valid command. `gcloud config` is used to set configuration properties like project, region, and account — not to enable APIs.

***

### Question 5

**Correct Answer: B**

**Why B is correct:**
Organization Policies provide centralized, declarative constraints that are inherited through the resource hierarchy. The `constraints/compute.vmExternalIpAccess` constraint, when set to `deny` at the folder level, prevents all projects within that folder from assigning external IPs to VMs. It cannot be overridden by project-level settings when the policy uses `DENY` enforcement, satisfying the requirement.

**Why A is incorrect:**
IAM roles grant or deny *permissions* on APIs (create, delete, update), but IAM does not enforce configuration constraints like "no external IPs." A user with the Compute Engine Instance Admin role could still assign external IPs regardless of a custom IAM role.

**Why C is incorrect:**
VPC firewall rules operate at the network level and can block *traffic* to/from external IPs after the fact, but they do not prevent external IPs from being *assigned* to instances. The question asks about preventing assignment, not blocking traffic.

**Why D is incorrect:**
Cloud Armor is a web application firewall and DDoS protection service. It does not control IP assignment to Compute Engine instances.

***

### Question 6

**Correct Answer: C**

**Why C is correct:**
Cloud SQL is Google Cloud's fully managed relational database service that supports MySQL, PostgreSQL, and SQL Server. It provides automatic storage increases, automated backups, point-in-time recovery, and high availability (HA) with automatic failover replicas — directly matching all stated requirements.

**Why A is incorrect:**
BigQuery is a serverless analytics data warehouse optimized for OLAP (analytical) workloads. It is not a transactional relational database and does not support PostgreSQL wire protocol or typical application database use cases.

**Why B is incorrect:**
Cloud Spanner is a globally distributed, horizontally scalable relational database. While it supports PostgreSQL-compatible interface, it is significantly more expensive and designed for global-scale, high-throughput workloads — overkill for a standard managed PostgreSQL requirement.

**Why D is incorrect:**
Firestore is a NoSQL document database, not a relational database. It does not support PostgreSQL and is not suitable for workloads requiring structured relational schemas.

***

### Question 7

**Correct Answer: B**

**Why B is correct:**
Cloud Run is a fully managed serverless platform for containerized applications that automatically scales based on incoming HTTP request concurrency, including scaling to zero when there is no traffic. It has the least operational overhead because Google manages all infrastructure, including scaling, load balancing, and TLS.

**Why A is incorrect:**
Compute Engine Managed Instance Groups (MIGs) with autoscaling can handle unpredictable traffic, but they require significantly more operational overhead: configuring instance templates, health checks, load balancers, and autoscaling policies. They also do not scale to zero.

**Why C is incorrect:**
GKE with manual node provisioning adds high operational overhead (cluster management, node pool sizing, Kubernetes deployment/service manifests). The question explicitly requires minimal operational overhead.

**Why D is incorrect:**
Cloud Functions can scale automatically, but it is designed for event-driven, function-level code — not full containerized applications. The scenario specifies a containerized app, making Cloud Run the better choice.

***

### Question 8

**Correct Answer: B**

**Why B is correct:**
Pub/Sub provides durable, scalable message ingestion for streaming data. Dataflow (Apache Beam) is specifically designed for streaming pipelines with support for windowing (for late-arriving data), watermarks, and exactly-once processing semantics via its runner. BigQuery is the natural sink for analytics. This is the canonical Google Cloud streaming architecture.

**Why A is incorrect:**
Cloud Functions can process Pub/Sub messages but does not natively provide windowing for late-arriving data or exactly-once semantics. It is suitable for lightweight event processing, not complex streaming transformations on financial transactions.

**Why C is incorrect:**
Cloud Run is not a streaming data processing engine. Inserting into Cloud SQL and then using BigQuery Data Transfer Service adds unnecessary latency and does not address late data or exactly-once semantics.

**Why D is incorrect:**
Cloud Storage → Dataproc is a batch processing pattern (using Hadoop/Spark). It does not handle real-time streaming and cannot process transactions as they arrive.

***

### Question 9

**Correct Answer: C**

**Why C is correct:**
Cloud Run is a fully managed serverless platform designed specifically for containerized workloads. It automatically scales to zero when there is no traffic (eliminating idle costs) and scales up on demand. It requires zero infrastructure management — you only supply a container image.

**Why A is incorrect:**
GKE provides container orchestration but requires managing a cluster (nodes, node pools, autoscaler configuration). It does not scale to zero by default and has higher operational overhead.

**Why B is incorrect:**
Compute Engine with a startup script requires managing the VM lifecycle, OS patching, scaling logic, and load balancers manually. This is the highest-overhead option and does not support scaling to zero.

**Why D is incorrect:**
App Engine Flexible Environment runs containers but does not scale to zero — it maintains at least one instance running at all times. It also has slower cold start behavior compared to Cloud Run.

***

### Question 10

**Correct Answer: B**

**Why B is correct:**
App Engine **traffic splitting** allows you to divide incoming requests across multiple versions of your application by percentage. You can route 10% of traffic to the new version and 90% to the existing version, enabling canary testing or gradual rollouts in production.

**Why A is incorrect:**
Warmup requests are used to pre-warm new App Engine instances before they start receiving production traffic. They do not control traffic distribution percentages between versions.

**Why C is incorrect:**
Dispatch rules in App Engine route requests to specific services (microservices) based on URL patterns, not to specific versions of the same service for traffic splitting.

**Why D is incorrect:**
"Version pinning" is not an official App Engine feature name. Traffic splitting is the correct term and feature for this use case.

***

### Question 11

**Correct Answer: B**

**Why B is correct:**
The `--preview` flag on `gcloud deployment-manager deployments update` puts the deployment into a preview state. This shows you exactly what resources would be created, updated, or deleted without actually making changes. After reviewing the preview, you can either apply it or cancel it.

**Why A is incorrect:**
Running the update command without `--preview` immediately applies the changes. This would create the new bucket without giving you a chance to review the diff first.

**Why C is incorrect:**
`--dry-run` is not a valid flag for `gcloud deployment-manager deployments create`. The correct flag for previewing is `--preview`, and it is used with `update`, not `create`.

**Why D is incorrect:**
`gcloud deployment-manager deployments describe` shows the current state of an existing deployment. It does not preview the impact of a configuration change.

***

### Question 12

**Correct Answer: A**

**Why A is correct:**
First, `gcloud container clusters create my-cluster` creates the GKE cluster and automatically configures `kubectl` credentials via `gcloud container clusters get-credentials` (or does so implicitly). Then `kubectl apply -f app-deployment.yaml` applies the Kubernetes manifest to deploy the workload.

**Why B is incorrect:**
`gcloud kubectl` is not a valid command. `kubectl` is a standalone binary, not a `gcloud` subcommand. After cluster creation, you use `kubectl` directly.

**Why C is incorrect:**
`kubectl create cluster` is not a valid `kubectl` command. GKE clusters are created via the `gcloud container clusters create` command, not through `kubectl`.

**Why D is incorrect:**
`gcloud container clusters create` does not have a `--deploy` flag for applying Kubernetes manifests. Cluster creation and workload deployment are separate operations.

***

### Question 13

**Correct Answer: B**

**Why B is correct:**
**Workload Identity** is the recommended way to allow GKE workloads to authenticate to Google Cloud APIs without using JSON key files. It links a Kubernetes ServiceAccount (KSA) to a Google Service Account (GSA), allowing pods to impersonate the GSA and inherit its IAM permissions (in this case, `roles/cloudsql.client`). No credentials are stored anywhere in the pod or cluster.

**Why A is incorrect:**
Mounting a service account JSON key as a Kubernetes Secret is an anti-pattern. Secrets are stored in etcd and can be exposed through various attack vectors. Google explicitly recommends against long-lived key files when Workload Identity is available.

**Why C is incorrect:**
Using the default Compute Engine service account on node pools violates the principle of least privilege — the default SA often has broad permissions (e.g., `roles/editor` on some configurations), and all pods on the node would share the same identity. This is a security risk.

**Why D is incorrect:**
Hardcoding database credentials in environment variables in a Deployment manifest is a critical security anti-pattern. Credentials would be visible in plain text in the manifest file and in `kubectl describe` output.

***

### Question 14

**Correct Answer: B**

**Why B is correct:**
Cloud Monitoring (formerly Stackdriver Monitoring) allows you to create **alerting policies** based on metric thresholds. You can set a condition on the `compute.googleapis.com/instance/cpu/utilization` metric, define a threshold of 0.80 with a 5-minute duration window, and configure an email notification channel to receive alerts.

**Why A is incorrect:**
Cloud Trace is used for distributed request tracing — it tracks the latency of requests as they flow through your application. It does not monitor infrastructure metrics like CPU utilization.

**Why C is incorrect:**
Cloud Audit Logs record administrative activities and data access events (who did what, when). They are not used to monitor resource utilization metrics or trigger threshold-based alerts.

**Why D is incorrect:**
Error Reporting automatically groups and counts application errors from logs. It alerts on application-level exceptions and errors, not on infrastructure resource utilization metrics.

***

### Question 15

**Correct Answer: B**

**Why B is correct:**
`kubectl logs api-pod --previous` (or `-p`) retrieves the log output from the *previous* terminated instance of a container in the specified pod. This is essential for diagnosing crash loops (CrashLoopBackOff) because the current instance may have restarted and its logs may not contain the crash reason.

**Why A is incorrect:**
`kubectl logs api-pod` retrieves logs from the *currently running* container instance, not the previous crashed one. If the container has already restarted, the crash logs will not be present.

**Why C is incorrect:**
`kubectl describe pod api-pod` shows pod events, conditions, and metadata (including the reason for a crash like OOM or exit code), but it does not display the container's stdout/stderr log output. The `--logs` flag does not exist for this command.

**Why D is incorrect:**
While `gcloud logging read` can query Cloud Logging for container logs, the correct and most direct approach for a Kubernetes engineer to access previous container logs is `kubectl logs --previous`. The `gcloud logging read` command also requires correct filter syntax and may have latency.

***

### Question 16

**Correct Answer: C**

**Why C is correct:**
`gcloud compute snapshots create my-snapshot --source-disk=my-disk --zone=us-central1-a` is the correct command to create a named persistent disk snapshot. Google Cloud Persistent Disk snapshots are crash-consistent and can be taken while the disk is attached to a running instance.

**Why A is incorrect:**
Stopping the instance before snapshotting is not required. Persistent disk snapshots are online operations and the instance can remain running. Stopping the instance unnecessarily causes downtime.

**Why B is incorrect:**
`gcloud compute disks snapshot my-disk --zone=us-central1-a` is a valid shorthand that auto-generates a snapshot name, but option C is more explicit and correct for creating a snapshot with a specific name. However, this option would also work — the question tests whether you know the `gcloud compute snapshots create` command form.

**Why D is incorrect:**
`gcloud compute backups create` is not a valid `gcloud` command. The correct command group for persistent disk snapshots is `gcloud compute snapshots` or `gcloud compute disks snapshot`.

***

### Question 17

**Correct Answer: C**

**Why C is correct:**
**Cloud Trace** is a distributed tracing system that collects latency data from your applications and displays it in the Google Cloud Console. It breaks down request processing into individual function calls and external service calls, making it possible to identify exactly where latency is being introduced within the code execution path.

**Why B is incorrect:**
Cloud Profiler is used for *continuous* CPU and memory profiling — it identifies which functions consume the most CPU cycles or memory over time. It is not designed specifically for latency tracing of individual requests.

**Why A is incorrect:**
Cloud Logging with custom log metrics allows you to create metrics from log entries (e.g., count of error log lines). While you could log timestamps and calculate latency manually, it is not the purpose-built tool for distributed latency tracing. It cannot give you automatic call-graph visualization.

**Why D is incorrect:**
Cloud Debugger (now deprecated as of May 2023) allowed you to inspect application state at specific code lines without stopping the application. It was not designed for latency analysis or distributed tracing.

***

### Question 18

**Correct Answer: B**

**Why B is correct:**
`roles/viewer` is a primitive IAM role that grants read-only access to all resources within the scope it is applied to (in this case, the project). The holder can view resource configurations, logs, and metadata but cannot create, modify, or delete any resources.

**Why A is incorrect:**
`roles/editor` grants read and write permissions on most Google Cloud services. This role allows the user to make changes, which violates the requirement for read-only access.

**Why C is incorrect:**
`roles/browser` provides read access only to the resource hierarchy (projects, folders, organizations) and their metadata. It does not grant visibility into compute, storage, or other service resources within the project.

**Why D is incorrect:**
`roles/iam.securityReviewer` grants the ability to view IAM policies and security-related configurations, but it does not provide broad read access across all project resources. It is a specialized role for security auditing.

***

### Question 19

**Correct Answer: A**

**Why A is correct:**
Attaching a service account directly to a Compute Engine instance is the Google-recommended best practice for granting resource access to workloads running on GCE. The instance automatically uses the attached service account's identity to call Google APIs via the metadata server, with no credential files needed. Granting only `roles/storage.objectViewer` follows least privilege.

**Why B is incorrect:**
API keys are used for public Google APIs (like Maps) and do not support granular IAM permissions or per-resource access control for Cloud Storage. Storing an API key as an environment variable is also a security risk (exposed in `ps`, process environment, crash dumps).

**Why C is incorrect:**
User accounts are for human users, not service-to-service authentication. SSH-ing credentials to a VM is a dangerous anti-pattern that risks credential exposure and is not maintainable at scale.

**Why D is incorrect:**
The default service account with `roles/editor` violates the principle of least privilege. `roles/editor` grants broad write access across many Google Cloud services. The application only needs to read from Cloud Storage, so minimal permissions should be used.

***

### Question 20

**Correct Answer: B**

**Why B is correct:**
This is a layered security approach:
1. **Uniform Bucket-Level Access** disables per-object ACLs, ensuring all access control goes through IAM only.
2. **IAM Conditions with IP-based conditions** restrict `storage.objects.get` to requests originating from `203.0.113.0/24`.
3. The **Organization Policy `constraints/storage.publicAccessPrevention`** enforces that `allUsers` and `allAuthenticatedUsers` can never be granted access to buckets in the organization, even if someone accidentally tries.

**Why A is incorrect:**
Restricting to a specific service account controls *who* can access the bucket, but it does not enforce IP-based restrictions or prevent accidental public access grants. VPC firewall rules only apply to traffic between VMs, not to Cloud Storage API calls from the internet.

**Why C is incorrect:**
Signed URLs provide temporary, scoped access to objects but require a service to generate them. They do not prevent accidental public IAM bindings and do not provide a scalable enforcement mechanism for all corporate users.

**Why D is incorrect:**
VPC Service Controls create a security perimeter around APIs and can restrict access to specific networks, which is powerful. However, relying on per-bucket ACLs conflicts with the requirement to prevent accidental `allUsers` grants. VPC Service Controls alone (without the publicAccessPrevention Organization Policy) do not guarantee prevention of public access grants in the IAM policy.

***

*End of Practice Exam 01*