# Google Cloud Associate Cloud Engineer (ACE) - Practice Exam 1

## Questions

### Question 1
You are setting up a new Google Cloud environment and want to analyze your future cloud costs using standard SQL queries. You need to ensure that detailed billing data is automatically exported for analysis. What is the most efficient way to achieve this?

A. Use the Cloud Billing console to export monthly reports as CSV files and import them into Cloud SQL.
B. Enable Cloud Billing data export to BigQuery.
C. Write a Cloud Function that triggers daily to fetch the Billing API and store the results in Cloud Storage.
D. Use Cloud Logging to route billing logs to a BigQuery dataset.

### Question 2
You are using the Google Cloud CLI (`gcloud`) and want to ensure that all future Compute Engine instances you create are automatically deployed to the `us-central1-a` zone unless specified otherwise. What command should you run?

A. `gcloud config set compute/zone us-central1-a`
B. `gcloud init --zone us-central1-a`
C. `gcloud compute zones set us-central1-a`
D. `gcloud set default-zone us-central1-a`

### Question 3
Your company needs to store regulatory compliance documents for 7 years. These documents will be accessed no more than once a year, but when requested, they must be accessible within milliseconds. Which Cloud Storage storage class is the most cost-effective for this requirement?

A. Standard Storage
B. Nearline Storage
C. Coldline Storage
D. Archive Storage

### Question 4
You have a batch processing workload that runs for approximately 2 hours. The workload is fault-tolerant, and if an instance is terminated, the job can simply restart from the beginning without issues. You want to minimize compute costs. Which Compute Engine instance option should you choose?

A. E2 micro instances
B. Standard instances with sustained use discounts
C. Spot VMs (Preemptible instances)
D. Committed use contracts for standard instances

### Question 5
You have two separate Google Cloud projects: Project A and Project B. Each project has its own Virtual Private Cloud (VPC). You need instances in Project A to communicate with instances in Project B using internal IP addresses. The VPC in Project A has a subnet of `10.1.0.0/16`, and the VPC in Project B has a subnet of `10.1.0.0/16`. You set up VPC Network Peering between the two VPCs, but the instances cannot communicate. What is the most likely reason?

A. VPC Peering does not support cross-project communication. You must use Shared VPC.
B. The subnets have overlapping IP ranges, which is not supported in VPC Peering.
C. You need to configure Cloud NAT to translate the internal IP addresses.
D. You have not configured a Cloud VPN gateway to encrypt the peering traffic.

### Question 6
You want to deploy a stateless, containerized web application that responds to HTTP requests. You expect highly variable traffic, including periods of zero traffic where you want to scale down to zero instances to save costs. Which compute service is best suited for this?

A. Google Kubernetes Engine (GKE)
B. Compute Engine Managed Instance Groups (MIGs)
C. App Engine Flexible Environment
D. Cloud Run

### Question 7
Your application uses a Cloud SQL for MySQL database. Users are reporting that read-heavy operations, such as generating reports, are slowing down the performance of standard transactional inserts and updates. What is the best way to resolve this without changing the application logic heavily?

A. Enable High Availability (HA) on the Cloud SQL instance to distribute the read load.
B. Create a read replica of the Cloud SQL instance and point the reporting application to the replica.
C. Migrate the database to Cloud Spanner for infinite scaling.
D. Upgrade the Cloud SQL instance to a larger machine type with more vCPUs.

### Question 8
You have deployed a new microservice to a Google Kubernetes Engine (GKE) cluster. You want to expose this microservice to external users over the internet using an external IP address. Which Kubernetes resource type should you create?

A. ClusterIP Service
B. NodePort Service
C. LoadBalancer Service
D. Ingress with a private backend

### Question 9
A user in your organization is assigned the `roles/viewer` role at the Organization node. However, a folder administrator assigns the same user the `roles/editor` role at a specific Folder level. When the user attempts to modify a project within that Folder, what happens?

A. The user is denied access because the Organization-level policy (Viewer) overrides the Folder-level policy.
B. The user is denied access because IAM policies can only be applied at the project level.
C. The user successfully modifies the project because IAM policies are a union of roles granted at different levels, and the wider permission (Editor) applies.
D. The user is prompted to request temporary elevation of privileges.

### Question 10
You want to be notified by email if your monthly Google Cloud spending exceeds $500. What should you do?

A. Create a log-based metric for billing logs and set up an alert policy in Cloud Monitoring.
B. Go to the Billing console, create a budget, and configure an alert threshold at $500.
C. Export billing data to BigQuery and write a scheduled query that sends an email via Cloud Functions.
D. Set a quota limit on your project to stop resources when costs hit $500.

### Question 11
You have a Cloud Storage bucket containing user-uploaded images. To manage costs, you want to automatically transition images older than 30 days to Nearline Storage, and delete images older than 365 days. What should you configure?

A. Object Lifecycle Management rules on the bucket.
B. A Cloud Function triggered by Cloud Scheduler to run a `gcloud storage` script.
C. Retention policies with Object Versioning enabled.
D. Cloud Storage Transfer Service to move the data on a schedule.

### Question 12
You are deploying an application on a Compute Engine virtual machine. The application needs to securely read files from a specific Cloud Storage bucket. Following the principle of least privilege, how should you grant the necessary permissions?

A. Generate a service account JSON key, copy it to the VM, and configure the application to use it via an environment variable.
B. Grant the default Compute Engine service account the `roles/storage.objectViewer` role on the project.
C. Create a custom service account, grant it `roles/storage.objectViewer` on the specific bucket, and assign this service account to the VM instance.
D. Make the Cloud Storage bucket publicly readable and configure the application to access it via HTTP URLs.

### Question 13
Your application is hosted on multiple managed instance groups (MIGs) across three different Google Cloud regions (`us-central1`, `europe-west1`, and `asia-northeast1`). You need a single global Anycast IP address to route HTTP/HTTPS traffic to the region closest to the user. Which load balancer should you use?

A. Internal TCP/UDP Load Balancer
B. External HTTP(S) Load Balancer (Global)
C. External TCP/UDP Network Load Balancer
D. Internal HTTP(S) Load Balancer

### Question 14
You need to create Google Cloud user accounts for 50 new employees. Your company does not currently use Google Workspace. Which service provides a central directory to manage user accounts, groups, and passwords for Google Cloud access?

A. Identity-Aware Proxy (IAP)
B. Cloud Identity
C. IAM Service Accounts
D. Google Cloud Directory Sync

### Question 15
You are reviewing a colleague's infrastructure as code implementation. They have written a configuration file defining a VPC network, subnet, and firewall rules, and they are deploying it using a command like `gcloud deployment-manager deployments create`. Which Google Cloud tool are they using?

A. Terraform
B. Google Cloud Deployment Manager
C. Cloud Build
D. Cloud Run

### Question 16
Your system relies on an asynchronous messaging pattern where a publisher application sends thousands of messages per second to a message broker, and multiple subscriber applications process those messages independently at their own pace. Which Google Cloud service natively supports this pattern?

A. Cloud SQL
B. Cloud Data Fusion
C. Cloud Pub/Sub
D. Cloud Dataproc

### Question 17
You have a private GKE cluster where the nodes only have internal IP addresses. The pods running on these nodes need to download software updates from external public internet repositories securely. What is the recommended way to enable this outbound internet access?

A. Assign ephemeral external IP addresses to all GKE nodes.
B. Set up a proxy server on a Compute Engine instance with an external IP address.
C. Configure Cloud NAT for the subnet used by the GKE cluster.
D. Create a VPC Peering connection to the default VPC network.

### Question 18
You suspect that an application running on Compute Engine is generating error logs. Where in the Google Cloud Console should you go to query and view these application logs?

A. Security Command Center
B. Logs Explorer (Cloud Logging)
C. Metrics Explorer (Cloud Monitoring)
D. Error Reporting

### Question 19
Your organization requires a specific set of permissions for a support team: they must be able to view Compute Engine instances, restart them, but strictly cannot create new instances or delete existing ones. None of the predefined IAM roles perfectly match this requirement. What should you do?

A. Assign them `roles/compute.instanceAdmin.v1` and apply a deny policy for creation and deletion.
B. Create a Custom IAM Role containing only the exact permissions needed (e.g., `compute.instances.get`, `compute.instances.start`, `compute.instances.stop`).
C. Assign them `roles/viewer` and verbally ask them not to create or delete instances.
D. Create a specific Service Account for each support member and manage permissions via the OS level.

### Question 20
You have a Compute Engine instance running in a private subnet without an external IP address. You need to SSH into this instance from your local machine over the internet for troubleshooting. You want to achieve this securely without deploying a bastion host. What feature should you use?

A. Identity-Aware Proxy (IAP) for TCP forwarding
B. VPC Network Peering
C. Cloud VPN
D. Port forwarding via an external Load Balancer

---

## Answer Key and Explanations

### Question 1
Correct Answer: B
Why B is correct:
Enabling Cloud Billing data export to BigQuery is the standard, best-practice method for analyzing detailed billing and cost data in Google Cloud using SQL. It automatically synchronizes daily billing data into a BigQuery dataset.
Why A is incorrect:
While you can export CSVs from the console, importing them manually into Cloud SQL is inefficient, tedious, and not an automated best practice.
Why C is incorrect:
Writing a custom Cloud Function to poll the Billing API requires unnecessary operational overhead and coding, reinventing what the native BigQuery export already does seamlessly.
Why D is incorrect:
Cloud Logging is designed for application and infrastructure logs, not for robust, historical financial data querying like BigQuery export provides.

### Question 2
Correct Answer: A
Why A is correct:
`gcloud config set compute/zone us-central1-a` updates the local configuration properties of the `gcloud` CLI so that `us-central1-a` is used as the default zone for future commands unless overridden by a flag.
Why B is incorrect:
While `gcloud init` can help you set up configurations, it is an interactive initialization process and not a direct, single command just to set the default zone.
Why C is incorrect:
The command `gcloud compute zones set` does not exist.
Why D is incorrect:
The command `gcloud set default-zone` does not exist.

### Question 3
Correct Answer: D
Why D is correct:
Archive Storage is the most cost-effective storage class for data that is accessed less than once a year and has no minimum latency requirements. It still offers millisecond access times (unlike archival services from some other providers).
Why A is incorrect:
Standard Storage is the most expensive class and is meant for frequently accessed "hot" data.
Why B is incorrect:
Nearline Storage is for data accessed around once a month. It is more expensive than Archive.
Why C is incorrect:
Coldline Storage is for data accessed roughly once a quarter. It is more expensive than Archive.

### Question 4
Correct Answer: C
Why C is correct:
Spot VMs (formerly Preemptible instances) are highly discounted Compute Engine instances that can be terminated by Google Cloud at any time. Since the batch job is fault-tolerant and can restart cleanly, this is the perfect use case to minimize costs.
Why A is incorrect:
E2 micro instances are cheap but might not provide enough compute power for a batch job, and standard VMs at full price are more expensive than Spot VMs.
Why B is incorrect:
Sustained use discounts apply automatically, but standard VMs are still significantly more expensive than Spot VMs.
Why D is incorrect:
Committed use contracts lock you into 1 or 3-year terms. While cheaper than on-demand, Spot VMs offer much steeper discounts (up to 91%) for temporary, fault-tolerant workloads.

### Question 5
Correct Answer: B
Why B is correct:
VPC Network Peering explicitly prohibits peering between networks that have overlapping IP CIDR ranges. Because both VPCs are using `10.1.0.0/16`, the routing table cannot determine where to send the traffic.
Why A is incorrect:
VPC Peering definitely supports cross-project communication. Shared VPC is another architecture, but peering also works across projects as long as IP ranges do not overlap.
Why C is incorrect:
Cloud NAT is used to allow private instances outbound access to the public internet, not for internal peering address translation.
Why D is incorrect:
VPC Peering traffic stays entirely within Google's internal network and is automatically encrypted; a Cloud VPN gateway is not required for peering.

### Question 6
Correct Answer: D
Why D is correct:
Cloud Run is a fully managed serverless platform for containerized applications. It automatically scales up based on incoming HTTP requests and scales down to zero when there is no traffic, perfectly matching the requirement.
Why A is incorrect:
GKE requires you to manage the underlying cluster infrastructure (or use Autopilot), but standard GKE nodes do not scale to zero to completely eliminate compute costs during idle periods.
Why B is incorrect:
MIGs run on Compute Engine VMs. Even at minimum scaling, they generally do not scale to zero easily without custom scripting, and they aren't considered serverless containers.
Why C is incorrect:
App Engine Flexible runs on Compute Engine VMs and requires at least one instance running at all times; it cannot scale to zero.

### Question 7
Correct Answer: B
Why B is correct:
A read replica asynchronously replicates data from the primary instance. Pointing read-heavy operations (like reporting) to the read replica offloads that traffic from the primary instance, improving transactional performance.
Why A is incorrect:
Cloud SQL HA (High Availability) provides a standby instance for failover purposes in case of an outage. You cannot actively send read queries to the HA standby instance.
Why C is incorrect:
Migrating to Cloud Spanner requires a massive change to the application logic and architecture, violating the requirement to resolve the issue without changing application logic heavily.
Why D is incorrect:
Scaling up the machine type might temporarily mask the issue, but segregating read and write traffic is the architectural best practice for this problem.

### Question 8
Correct Answer: C
Why C is correct:
A LoadBalancer Service type automatically provisions an external Google Cloud Network Load Balancer that exposes the Service to the internet with an external IP address.
Why A is incorrect:
ClusterIP exposes the service on an internal IP within the cluster only. It is not reachable from the external internet.
Why B is incorrect:
NodePort exposes the service on each Node's IP at a static port. While externally reachable if nodes have public IPs, it is not the recommended way to expose production services to external users (LoadBalancer or Ingress is better).
Why D is incorrect:
An Ingress with a private backend does not provide external internet access.

### Question 9
Correct Answer: C
Why C is correct:
IAM policies in Google Cloud are a union of the permissions granted at the resource level and all its parent levels in the resource hierarchy. If an Organization grants Viewer and a Folder grants Editor, the user effectively has Editor rights on the project because restrictive policies do not override permissive ones (unless explicit Deny policies are used, which isn't stated here).
Why A is incorrect:
Parent policies cannot restrict permissions granted at a lower level (again, ignoring the separate Deny policies feature). The union of permissions applies.
Why B is incorrect:
IAM policies can be applied at the Organization, Folder, Project, and Resource levels.
Why D is incorrect:
Google Cloud IAM does not have a native "request temporary elevation" prompt triggered by this scenario.

### Question 10
Correct Answer: B
Why B is correct:
The native and recommended way to get spending alerts is to create a Budget in the Cloud Billing console and set alert threshold rules (e.g., at 100% of the $500 budget).
Why A is incorrect:
While you can route billing data, creating a log-based metric for raw billing costs is highly complex and not the standard way to track spending alerts.
Why C is incorrect:
Building a custom Cloud Function schedule is reinventing the wheel. The Billing Budget feature handles this out-of-the-box.
Why D is incorrect:
Quotas are used to limit API requests and resource counts (e.g., max 10 VMs), not to set hard financial limits that stop resources automatically (though API limits can indirectly cap spending).

### Question 11
Correct Answer: A
Why A is correct:
Object Lifecycle Management in Cloud Storage allows you to define rules that automatically transition objects to cooler storage classes (like Nearline) based on age, and delete them when they reach a certain age.
Why B is incorrect:
Writing a custom script and running it via Cloud Scheduler introduces unnecessary operational burden when a native, fully managed feature exists.
Why C is incorrect:
Retention policies prevent data from being deleted or modified for a certain period; they do not transition storage classes.
Why D is incorrect:
Storage Transfer Service is primarily for moving data between buckets, from other clouds, or on-premises, not for managing lifecycle within a single bucket.

### Question 12
Correct Answer: C
Why C is correct:
Following the principle of least privilege, you should create a dedicated service account, grant it exactly the required permission (`roles/storage.objectViewer`) on the specific bucket needed, and attach it to the VM.
Why A is incorrect:
Generating and managing JSON keys manually is a security risk. If attached to a Compute Engine VM, the VM should use its attached service account to retrieve short-lived credentials automatically via the metadata server.
Why B is incorrect:
Using the default compute service account and granting it project-wide permissions violates the principle of least privilege.
Why D is incorrect:
Making the bucket publicly readable exposes the data to the entire internet, which is highly insecure.

### Question 13
Correct Answer: B
Why B is correct:
The External HTTP(S) Load Balancer operates at Layer 7 and is a global load balancer. It uses a single global Anycast IP address to route user traffic to the backend region closest to them.
Why A is incorrect:
The Internal TCP/UDP Load Balancer is regional and used for internal traffic within a VPC.
Why C is incorrect:
The External TCP/UDP Network Load Balancer is regional. It cannot route traffic globally across multiple regions using a single IP.
Why D is incorrect:
The Internal HTTP(S) Load Balancer is also regional and internal.

### Question 14
Correct Answer: B
Why B is correct:
Cloud Identity provides an Identity as a Service (IDaaS) solution to manage users and groups. It functions like Google Workspace but without the paid applications (Gmail, Drive), making it perfect for managing standalone Google Cloud access.
Why A is incorrect:
Identity-Aware Proxy (IAP) controls access to applications, it does not manage user identities or directories.
Why C is incorrect:
Service Accounts are meant for machine-to-machine authentication, not for human users.
Why D is incorrect:
Google Cloud Directory Sync synchronizes an existing Active Directory to Google Cloud, but you still need Cloud Identity or Google Workspace as the destination directory.

### Question 15
Correct Answer: B
Why B is correct:
The `gcloud deployment-manager` CLI command explicitly indicates the use of Google Cloud Deployment Manager, Google's native infrastructure-as-code service using YAML or Python/Jinja2 templates.
Why A is incorrect:
Terraform is invoked using the `terraform` CLI command (e.g., `terraform apply`), not `gcloud deployment-manager`.
Why C is incorrect:
Cloud Build is a CI/CD pipeline service.
Why D is incorrect:
Cloud Run is a serverless execution environment.

### Question 16
Correct Answer: C
Why C is correct:
Cloud Pub/Sub is a fully managed, scalable messaging service that natively supports the publisher-subscriber pattern for asynchronous decoupling of microservices.
Why A is incorrect:
Cloud SQL is a relational database.
Why B is incorrect:
Cloud Data Fusion is a managed data integration service for building ETL pipelines.
Why D is incorrect:
Cloud Dataproc is a managed Hadoop/Spark service for big data processing.

### Question 17
Correct Answer: C
Why C is correct:
Cloud NAT (Network Address Translation) allows VM instances (and GKE nodes) without external IP addresses to access the internet securely. It translates their internal IPs to a public IP for outbound requests, blocking unsolicited inbound traffic.
Why A is incorrect:
Assigning external IP addresses defeats the purpose of having a private, secure cluster.
Why B is incorrect:
Setting up a proxy on a Compute Engine instance creates a single point of failure and operational overhead compared to using the fully managed Cloud NAT.
Why D is incorrect:
VPC Peering connects internal networks; it does not inherently provide public internet access.

### Question 18
Correct Answer: B
Why B is correct:
Logs Explorer (part of Cloud Logging) is the central interface for querying, viewing, and analyzing application, system, and audit logs across Google Cloud.
Why A is incorrect:
Security Command Center is used for threat detection, compliance monitoring, and vulnerability scanning.
Why C is incorrect:
Metrics Explorer is used to visualize time-series metrics (e.g., CPU utilization), not text-based application error logs.
Why D is incorrect:
While Error Reporting aggregates and displays crashes, Logs Explorer is the primary place to actively *query and view* all raw application logs.

### Question 19
Correct Answer: B
Why B is correct:
When predefined IAM roles do not meet the exact principles of least privilege required by an organization, you should create a Custom IAM Role and explicitly attach only the precise permissions required.
Why A is incorrect:
While Deny policies exist, creating a Custom Role is the standard, cleaner, and most direct best practice for assembling a specific set of operational permissions.
Why C is incorrect:
Relying on "verbal requests" is not a valid security control.
Why D is incorrect:
IAM controls cloud API access (who can stop/start instances). OS-level permissions control what someone can do *inside* the Linux/Windows OS, which does not govern stopping/starting the instance via Google Cloud.

### Question 20
Correct Answer: A
Why A is correct:
Identity-Aware Proxy (IAP) TCP forwarding allows you to establish an encrypted SSH or RDP tunnel to a VM instance without needing a public IP address, a bastion host, or an open firewall port to the internet.
Why B is incorrect:
VPC Peering connects internal Google Cloud networks; it doesn't give you access from your local machine over the internet.
Why C is incorrect:
Cloud VPN would connect a remote corporate network to the VPC. While it works, it is heavy and complex just to SSH for troubleshooting; IAP is the lightweight, zero-trust recommended solution.
Why D is incorrect:
You cannot set up port forwarding via a load balancer directly to SSH into a private VM without exposing it to the broader internet.
