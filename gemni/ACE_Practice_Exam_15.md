 
Question 1
Your manager is concerned about unexpected Google Cloud costs and wants to ensure that the project's spending absolutely never exceeds $1,000 per month. They ask you to set up a billing budget of $1,000 and configure it to automatically stop all running resources when the budget is reached. What is the most accurate way to address this request?
A. Create a budget for $1,000 and check the "Cap billing" option in the Google Cloud Console.
    B. Explain that budgets only send alerts and do not automatically stop resources by default. You must configure a Pub/Sub trigger and a Cloud Run function to programmatically disable billing or stop resources.
C. Assign a hard quota limit of $1,000 on the project via the IAM & Admin Quotas page.
D. Set the billing account to "Prepaid" mode and deposit exactly $1,000.

Question 2
You have three Google Cloud projects organized under a folder named "Production", which is under the main Organization node. A user needs to view metadata for all Compute Engine instances across all three projects, but should not be able to modify them or view instances in any other folder. What is the most efficient way to grant this access?
A. Grant the user the roles/compute.viewer role on the main Organization node.
B. Grant the user the roles/compute.viewer role on each of the three individual projects.
    . Grant the user the roles/compute.viewer role on the "Production" folder.
D. Create a custom role with compute.instances.list and attach it to the billing account.

Question 3
Your on-premises application needs to upload files to a Google Cloud Storage bucket. Security policies dictate that you cannot generate, download, or store any long-lived service account keys on the on-premises servers. How should you authenticate the on-premises application?
 ❌ Error    A. Configure Identity-Aware Proxy (IAP) for the Cloud Storage bucket.
B. Establish a Cloud VPN tunnel and use private Google access.
    C. Configure Workload Identity Federation to exchange your on-premises identity provider credentials for short-lived Google Cloud access tokens.
D. Create a short-lived service account key using the gcloud CLI and script a daily rotation.

Question 4
You need to store financial backup files that must be kept for 3 years for regulatory compliance. These files will be accessed exactly once a month to run a batch auditing script. To minimize storage and retrieval costs, which Cloud Storage class should you select?
A. Standard
    B. Nearline
C. Coldline
D. Archive

Question 5
You manage a Managed Instance Group (MIG) that runs a web application. You notice that occasionally, the application crashes and the web server returns HTTP 502 errors, but the VM instance itself remains running. The MIG does not automatically recreate these failing instances. How should you fix this?
    A. Create an application-based autohealing health check that verifies the HTTP endpoint and attach it to the MIG.
B. Change the autoscaling policy from CPU utilization to HTTP load balancing utilization.
 ❌ Error    C. Configure a Cloud Monitoring alert policy to restart the VM via a webhook when HTTP 502 errors spike.
D. Enable the instance template's preemption setting so the VMs are automatically rotated.

Question 6
Your security team requires that a new Google Kubernetes Engine (GKE) cluster be completely isolated from the public internet. The nodes must only have internal IP addresses, and the Kubernetes control plane must not be accessible from the public internet. Which configuration should you choose?
A. Create a GKE Standard cluster and disable the "Enable HTTP Load Balancing" add-on.
    B. Create a private GKE cluster with public endpoint access disabled and define authorized networks for the master endpoint.
C. Create a private GKE cluster with public endpoint access enabled, but restrict access using VPC firewall rules.
D. Deploy a GKE Autopilot cluster and use Network Policies to block external ingress traffic.

Question 7
You are building an IoT application that ingests thousands of temperature readings per second from sensors globally. You need a database that can handle massive, high-throughput writes at low latency and supports querying time-series data. Which database service is best suited for this workload?
A. Cloud SQL for MySQL
B. Cloud Spanner
    C. Cloud Bigtable
D. Firestore

Question 8
You have three VPC networks: VPC-A, VPC-B, and VPC-C. You configure VPC Network Peering between VPC-A and VPC-B. You also configure VPC Network Peering between VPC-B and VPC-C. A VM in VPC-A needs to communicate with a VM in VPC-C using internal IP addresses. What will happen?
A. The communication will succeed because VPC Peering routes are transitive by default.
    B. The communication will fail because VPC Network Peering is non-transitive. VPC-A cannot reach VPC-C through VPC-B.
C. The communication will succeed only if you enable custom route export and import on all peering connections.
D. The communication will fail unless you configure a Cloud NAT gateway in VPC-B.

Question 9
You have multiple Compute Engine instances, Cloud SQL databases, and Cloud Run services running in a project. You want to view the logs generated specifically by the Cloud SQL instances in the last hour. What is the fastest way to do this in the Google Cloud Console?
A. Go to the Cloud SQL dashboard, select a database, and click "Export Logs to CSV".
    B. Go to the Logs Explorer and use the Query builder to filter by resource.type="cloudsql_database".
C. Go to Cloud Monitoring and create a new dashboard to visualize Cloud SQL error rates.
D. SSH into the Cloud SQL instance and read the logs from the /var/log/ directory.

Question 10
You are creating a custom IAM role to allow a third-party vendor to manage specific resources in your project. When trying to add certain permissions to the custom role, you receive an error stating that the permission is "not supported in custom roles." What is the most likely reason for this?
    A. The permission belongs to an alpha or beta feature and has not yet been enabled for custom roles by Google.
B. You do not have the Organization Administrator role, which is required to use all permissions in custom roles.
 ❌ Error    C. The permission is a primitive role permission (like owner) which cannot be added to custom roles.
D. You have exceeded the quota for the maximum number of custom roles allowed in the project.

Question 11
You are designing the schema for a new Cloud Spanner database that will store user telemetry data. You decide to use a monotonically increasing integer (like an auto-incrementing ID or a timestamp) as the primary key. What is the major performance risk of this design?
A. Spanner cannot store integer primary keys efficiently; strings are required.
    B. It will create a hotspot. Because Spanner sorts data by the primary key, all new inserts will be routed to a single node, limiting write throughput.
C. It will cause excessive locking during read operations, slowing down analytical queries.
D. It prevents Spanner from replicating the data across multiple regions for disaster recovery.

Question 12
You need to render a large batch of 3D video frames. The rendering job distributes discrete tasks to a fleet of Compute Engine instances. If an instance is terminated unexpectedly, the task is simply placed back in the queue and picked up by another instance. Which Compute Engine pricing model should you choose to minimize costs?
A. Sustained use discounts
B. Committed use discounts
    C. Spot VMs (formerly Preemptible VMs)
D. On-demand VMs

Question 13
You deployed a new revision of a Cloud Run service an hour ago. Users are now reporting critical errors, and you need to immediately revert to the previous functioning version of the code. How can you accomplish this with the least amount of downtime?
A. Rebuild the previous Docker container image in Cloud Build and deploy it as a new Cloud Run service.
    B. Go to the Cloud Run service, click "Manage Traffic", and route 100% of the traffic back to the previous revision.
C. Delete the current Cloud Run service and recreate it using the old deployment YAML file.
D. SSH into the Cloud Run container instance and manually pull the old code from your Git repository.

Question 14
Your enterprise requires a highly available (99.99% SLA) encrypted connection between your on-premises data center and Google Cloud. The on-premises routers support Border Gateway Protocol (BGP). Which networking service should you configure?
A. Dedicated Interconnect
B. Classic VPN with static routing
    C. HA VPN
D. Cloud Router with VPC Peering

Question 15
You have deployed an internal administrative web application on Compute Engine. You want to restrict access so that only employees authenticated with their Google Workspace credentials can access the application over the internet, without requiring them to connect to a corporate VPN first. Which service should you use?
A. Cloud Armor
    B. Identity-Aware Proxy (IAP)
C. Cloud NAT
D. VPC Service Controls

Question 16
You want to automatically trigger a lightweight, serverless script to resize images immediately after they are uploaded to a specific Cloud Storage bucket. Which compute service is best suited for this event-driven task?
A. App Engine Standard
B. Compute Engine
    C. Cloud Run functions
D. Google Kubernetes Engine

Question 17
Your organization has strict compliance requirements mandating that all audit logs (Admin Activity and Data Access) must be retained and queryable for 5 years. Cloud Logging's default retention is not sufficient. What should you do?
    A. Create a log sink in Cloud Logging that exports all audit logs to a BigQuery dataset configured with a 5-year partition expiration.
B. Export the logs to a Cloud Storage Standard bucket and use Cloud Data Fusion to query them.
C. Upgrade your Google Cloud support package to Premium, which automatically extends log retention to 5 years.
D. Use Cloud Scheduler to run a daily script that downloads logs to your on-premises servers.

Question 18
You are working on your local machine and need to switch your Google Cloud CLI environment from a "development" project and user account to a "production" project and different user account. You want to be able to easily switch back and forth in the future. What should you do?
A. Run gcloud init every time you want to switch projects.
    B. Use gcloud config configurations create to create separate configuration profiles, and use gcloud config configurations activate to switch between them.
C. Delete your local ~/.config/gcloud directory and re-authenticate.
D. Set the GOOGLE_APPLICATION_CREDENTIALS environment variable to point to the desired project's service account key.

Question 19
You are migrating a standard, non-containerized LAMP stack (Linux, Apache, MySQL, PHP) running on a single on-premises VMware virtual machine to Google Cloud. You want a fast, lift-and-shift migration with minimal refactoring. Which Google Cloud service should you use?
A. Migrate to Containers (m2c)
    B. Migrate for Compute Engine
C. Cloud Build
D. Database Migration Service

Question 20
Your application running in a GKE cluster needs to access an external API that requires a sensitive API key. What is the most secure and Kubernetes-native way to store and inject this API key into your Pods?
A. Hardcode the API key in the Dockerfile as an environment variable before building the image.
    B. Store the API key in a Kubernetes Secret object and mount it into the Pod as an environment variable or volume.
C. Store the API key in a Cloud Storage bucket and grant the Pod's service account access to download it.
D. Add the API key directly to the Pod specification YAML file.

Question 21
You are assigning IAM roles to a new team member. You notice there are roles like roles/viewer and roles/editor, as well as roles like roles/compute.viewer. Why is it generally recommended by Google Cloud to use predefined roles (like roles/compute.viewer) instead of primitive roles (like roles/viewer)?
A. Primitive roles cost more money to attach to users.
    B. Predefined roles adhere better to the principle of least privilege, providing granular access to specific services rather than broad access across the entire project.
C. Primitive roles can only be granted at the Organization level, not the Project level.
D. Predefined roles are automatically updated to include new permissions, whereas primitive roles never change.

Question 22
You are designing a web service that will experience unpredictable, massive spikes in traffic, followed by long periods of zero traffic. You want to pay absolutely nothing when the service is idle. The application is packaged in a stateless Docker container. Which service is the best fit?
A. Compute Engine with an Autoscaler
B. GKE Standard
    C. Cloud Run
D. App Engine Flexible

Question 23
You are trying to connect to a Linux Compute Engine instance using the "SSH-in-browser" button in the Google Cloud Console. The instance has no external IP address, and the connection keeps timing out. You have verified that Identity-Aware Proxy (IAP) TCP forwarding is enabled and configured correctly. What is the most likely cause of the issue?
 ❌ Error    A. The instance's service account does not have the roles/compute.osAdminLogin role.
    B. There is no VPC firewall rule allowing ingress traffic on TCP port 22 from the IAP IP range 35.235.240.0/20.
C. You have not generated a local SSH key pair on your workstation.
D. The Compute Engine API is disabled in the project.

Question 24
Your organization has an internal application running on Compute Engine. You want the application to be accessible to other VMs within your VPC network via the domain name internal-app.mycompany.local. You do not want this domain to be resolvable from the public internet. What should you configure?
A. A Cloud DNS public zone
    B. A Cloud DNS private zone
C. A static route in the VPC network
D. A Cloud NAT gateway

Question 25
You have configured an external Application Load Balancer to route traffic to a Managed Instance Group of web servers. You want to route all requests with the path /video/* to a different backend bucket in Cloud Storage. Where do you configure this routing rule?
A. In the Frontend configuration of the load balancer.
    B. In the URL Map of the load balancer.
C. In the Backend Service configuration.
D. In the VPC Firewall rules.

Question 26
A developer accidentally deleted a critical row in a Cloud SQL for MySQL database 30 minutes ago. You need to restore the database using Point-in-Time Recovery (PITR) to a state immediately before the deletion. What prerequisite must have been enabled on the database prior to the deletion for PITR to work?
A. High Availability (HA) must be enabled.
    B. Automated backups and binary logging must be enabled.
C. The database must be configured with a read replica.
D. Query Insights must be enabled.

Question 27
You are deploying a web application to App Engine. Your application requires a custom Linux operating system package to be installed, and you need the application to write temporary files to a persistent local disk. Which App Engine environment should you choose?
A. App Engine Standard
    B. App Engine Flexible
C. App Engine Classic
❌ Error    D. Neither; App Engine does not support these requirements. Cloud Run must be used.

Question 28
You have set a billing budget of $500 for a project. The budget is configured to trigger an email alert at 50%, 90%, and 100% of the budget amount. Due to a misconfigured autoscaler, your compute costs spike rapidly overnight. What happens when the cost reaches $501?
A. Google Cloud automatically suspends the billing account to prevent further charges.
    B. The project's resources continue to run and incur charges, but an alert email is sent to the billing administrators.
 ❌ Error    C. All Compute Engine instances are automatically shut down, but storage data is retained.
D. You are charged exactly $500, and the remaining $1 is forgiven by Google Cloud.

Question 29
Your security team is auditing a project and needs to see a log of every time an administrator modifies an IAM policy or changes a firewall rule. Which Cloud Audit Logs stream contains this specific information?
A. Data Access audit logs
    B. Admin Activity audit logs
C. System Event audit logs
D. Policy Denied audit logs

Question 30
You have a 500 GB zonal persistent disk attached to a Linux Compute Engine instance. The disk is 95% full. You need to increase the disk size to 1 TB to accommodate new data without taking the VM offline. What are the correct steps?
A. You cannot resize a disk while the VM is running. You must stop the VM, edit the disk size, and restart.
B. Snapshot the disk, create a new 1 TB disk from the snapshot, detach the old disk, and attach the new one.
C. Go to the Disks page, edit the disk, and change the size to 1 TB. The Linux OS will automatically detect and format the new space immediately.
    D. Go to the Disks page, edit the disk, and change the size to 1 TB. Then, SSH into the instance and run file system commands (like resize2fs or xfs_growfs) to expand the file system into the newly provisioned space.

Answer Key and Explanations
Question 1

Correct Answer: B

Why B is correct: A crucial concept in Google Cloud is that Billing Budgets do not automatically stop resources or cap spending by default. They are strictly informational and trigger alerts (emails). To stop resources, you must proactively configure a budget to send a Pub/Sub message, which triggers a script (like a Cloud Run function) to disable billing or shut down VMs.

Why A is incorrect: There is no magic "Cap billing" checkbox in the native Budget configuration UI that natively stops services without custom automation.

Why C is incorrect: Quotas limit resource consumption (e.g., maximum number of CPUs), not financial spending in dollars.

Why D is incorrect: Google Cloud invoicing and credit card billing does not support a native "Prepaid" mode that hard-stops on an exact dollar amount without automated intervention.

Question 2

Correct Answer: C

Why C is correct: IAM permissions are inherited downwards in the resource hierarchy. By applying the roles/compute.viewer role at the Folder level ("Production"), the user inherits that role on all three projects inside the folder, satisfying the requirement cleanly with a single IAM binding.

Why A is incorrect: Granting access at the Organization node violates the principle of least privilege, as it would give the user view access to every single project in the company, not just the three production ones.

Why B is incorrect: While granting the role on each individual project works technically, it is inefficient and creates administrative overhead compared to folder-level inheritance.

Why D is incorrect: IAM roles are not assigned at the Billing Account level to control access to project resources (like Compute Engine).

Question 3

Correct Answer: C

Why C is correct: Workload Identity Federation is the standard, secure way to allow on-premises or other cloud workloads (AWS, Azure) to access Google Cloud APIs. It exchanges external identities (like Active Directory/OIDC tokens) for short-lived Google Cloud service account tokens, eliminating the need to download or store vulnerable service account keys.

Why A is incorrect: IAP is used for human users accessing web applications or SSH/RDP, not for machine-to-machine API authentication.

Why B is incorrect: A VPN provides network connectivity (routing), but it does not provide IAM authentication. The on-premises app still needs credentials to call the Cloud Storage API.

Why D is incorrect: The scenario explicitly states that security policies prohibit generating or downloading long-lived service account keys, regardless of how frequently you rotate them.

Question 4

Correct Answer: B

Why B is correct: Nearline storage is optimized for data accessed less than once a month (e.g., exactly once a month). It offers a balance of low storage costs and moderate retrieval costs, making it the most cost-effective tier for monthly batch processing.

Why A is incorrect: Standard is for frequently accessed data ("hot" data) and has higher storage costs, making it too expensive for monthly access.

Why C is incorrect: Coldline is for data accessed less than once a quarter. If you access it monthly, the retrieval fees will negate the storage savings.

Why D is incorrect: Archive is for data accessed less than once a year. Monthly retrieval fees on Archive storage would be massive.

Question 5

Correct Answer: A

Why A is correct: An autohealing health check monitors the application-level health (e.g., checking if the HTTP /healthz endpoint returns an HTTP 200). If the application crashes (HTTP 502), the health check fails, and the MIG will automatically recreate the VM instance to restore service.

Why B is incorrect: Autoscaling policies determine how many instances are running based on load, not whether broken instances are repaired.

Why C is incorrect: Building custom monitoring alerts and webhooks to restart VMs is reinventing the wheel. MIG autohealing handles this natively.

Why D is incorrect: Preemptible VMs are terminated by Google Cloud for capacity reasons, not based on your application's health.

Question 6

Correct Answer: B

Why B is correct: To completely isolate a GKE cluster from the public internet, you must create a Private Cluster. Disabling public endpoint access ensures the control plane is only reachable internally. Defining authorized networks allows your specific internal IPs to communicate with the master.

Why A is incorrect: Disabling the HTTP Load Balancing add-on prevents Ingress creation, but the GKE nodes and control plane still have public IP routing in a Standard public cluster.

Why C is incorrect: If the public endpoint is enabled, the control plane is still technically exposed to the internet (even if firewall rules restrict it). The prompt required it to be completely isolated.

Why D is incorrect: Network Policies control traffic between pods inside the cluster, they do not manage the public/private IP architecture of the cluster nodes or control plane.

Question 7

Correct Answer: C

Why C is correct: Cloud Bigtable is a NoSQL wide-column database optimized for incredibly high read and write throughput at sub-millisecond latency. It is the ideal database for time-series data, IoT sensor data, and high-volume analytics.

Why A is incorrect: Cloud SQL (relational) cannot scale horizontally to handle massive, thousands-of-writes-per-second IoT workloads effectively.

Why B is incorrect: Cloud Spanner is highly scalable but is a relational database optimized for global strong consistency and transactional workloads (like banking), not high-throughput time-series IoT ingestion.

Why D is incorrect: Firestore is a NoSQL document database optimized for mobile and web apps, not massive time-series IoT workloads.

Question 8

Correct Answer: B

Why B is correct: VPC Network Peering in Google Cloud is strictly non-transitive. If A peers with B, and B peers with C, A cannot communicate with C. To allow A to talk to C, you must explicitly create a direct peering connection between A and C.

Why A is incorrect: VPC Peering is non-transitive.

Why C is incorrect: Custom route import/export manages how custom static/dynamic routes are shared across a peering connection, but it does not overcome the fundamental non-transitive nature of peering.

Why D is incorrect: Cloud NAT provides outbound internet access; it has nothing to do with internal VPC-to-VPC routing.

Question 9

Correct Answer: B

Why B is correct: The Logs Explorer in Cloud Logging is the centralized place to view all logs. Using the query builder to filter by resource type (resource.type="cloudsql_database") instantly brings up the logs generated by all Cloud SQL instances in that project.

Why A is incorrect: While you can export data, there is no one-click "Export Logs to CSV" button on the Cloud SQL dashboard that serves as a fast way to view recent logs.

Why C is incorrect: Cloud Monitoring is for metrics (CPU, RAM, error rate counts), not for reading the actual text-based log payloads.

Why D is incorrect: Cloud SQL is a fully managed service; you do not have SSH access to the underlying virtual machine.

Question 10

Correct Answer: A

Why A is correct: Google Cloud maintains a specific list of permissions that are supported in custom roles. Permissions for features in Alpha or Beta, or very complex permissions, are often explicitly marked as "not supported in custom roles" until they reach General Availability (GA) or are fully tested.

Why B is incorrect: The Organization Administrator role is not a prerequisite for adding permissions to custom roles (you just need roles/iam.roleAdmin).

Why C is incorrect: Primitive role permissions (like compute.instances.create) are actually comprised of hundreds of standard permissions, which absolutely can be added to custom roles.

Why D is incorrect: Exceeding the custom role quota prevents you from creating a new role entirely, it does not throw an error about a specific permission being unsupported.

Question 11

Correct Answer: B

Why B is correct: Cloud Spanner physically distributes data across nodes based on the primary key. If you use a monotonically increasing integer (like a timestamp or auto-incrementing ID), all new writes will have consecutive keys. This forces all new writes to go to a single node (a "hotspot"), destroying the horizontal write scalability of Spanner.

Why A is incorrect: Spanner supports INT64 (integers) perfectly fine as primary keys; the issue is how the data is distributed, not the data type itself.

Why C is incorrect: Locking is handled efficiently by Spanner; hotspots affect write throughput, not primarily read locking.

Why D is incorrect: Primary key design does not prevent Spanner from performing its underlying storage replication.

Question 12

Correct Answer: C

Why C is correct: Spot VMs (formerly Preemptible VMs) offer massive discounts (up to 91%) compared to standard VMs. They are ideal for fault-tolerant, batch processing workloads (like rendering) because if Google terminates the VM, your application simply requeues the task without data loss.

Why A is incorrect: Sustained use discounts happen automatically the longer a VM runs in a month, but they offer far less savings than Spot VMs and are better for stable, non-interruptible workloads.

Why B is incorrect: Committed use discounts require a 1 or 3-year contract, which is inflexible for dynamic batch rendering queues, and still more expensive than Spot VMs.

Why D is incorrect: On-demand VMs are standard price and unnecessary for fault-tolerant batch workloads.

Question 13

Correct Answer: B

Why B is correct: Cloud Run retains previous revisions of your service natively. The fastest and safest way to roll back is to use the Cloud Console or CLI to adjust the traffic split, sending 100% of traffic back to the previous known-good revision. This takes seconds and requires no rebuilding.

Why A is incorrect: Rebuilding and redeploying takes minutes, delaying the rollback and extending downtime.

Why C is incorrect: Deleting and recreating the service causes outright downtime and breaks the service URL.

Why D is incorrect: Cloud Run is serverless; you cannot SSH into the underlying instances to pull code manually.

Question 14

Correct Answer: C

Why C is correct: HA VPN (High Availability VPN) is a highly available, encrypted IPsec VPN solution that guarantees a 99.99% SLA. It natively uses Cloud Router and BGP to dynamically route traffic between your on-premises network and Google Cloud.

Why A is incorrect: Dedicated Interconnect provides a highly available, dedicated physical connection, but it is not encrypted by default. If encryption is required, you must run HA VPN over the Interconnect.

Why B is incorrect: Classic VPN only provides a 99.9% SLA and static routing is not ideal when BGP is available. Classic VPN is largely deprecated in favor of HA VPN.

Why D is incorrect: Cloud Router is a component used with HA VPN or Interconnect to facilitate BGP, but VPC Peering is for connecting Google Cloud VPCs together, not for connecting on-premises environments.

Question 15

Correct Answer: B

Why B is correct: Identity-Aware Proxy (IAP) lets you establish a central authorization layer for applications accessed by HTTPS, allowing you to use Google identities and IAM to authenticate users without requiring a corporate VPN.

Why A is incorrect: Cloud Armor is a Web Application Firewall (WAF) used to defend against DDoS attacks and block traffic based on IP/Geo, but it does not authenticate users.

Why C is incorrect: Cloud NAT provides outbound internet access for internal VMs, it does not secure inbound application access.

Why D is incorrect: VPC Service Controls mitigate data exfiltration risks by defining perimeters around Google Cloud APIs, not for authenticating users to a web application.

Question 16

Correct Answer: C

Why C is correct: Cloud Run functions (formerly Cloud Functions) are designed exactly for lightweight, event-driven, serverless tasks. You can natively trigger a function directly from a Cloud Storage bucket event (e.g., google.storage.object.finalize) when a new image is uploaded.

Why A is incorrect: App Engine is for running full web applications, not single-purpose, event-driven background scripts triggered by storage events.

Why B is incorrect: Compute Engine requires provisioning and managing a full VM, which is overkill for a lightweight, serverless task.

Why D is incorrect: GKE is a container orchestration platform, which is far too complex and heavy for a simple event-driven image resizer.

Question 17

Correct Answer: A

Why A is correct: To retain logs beyond Cloud Logging's default retention period (and for long-term SQL querying), the best practice is to create a Log Router Sink to export the logs to BigQuery. BigQuery allows you to set custom partition expiration (e.g., 5 years) and run complex analytical queries.

Why B is incorrect: Cloud Data Fusion is an ETL data integration tool, not a querying engine. While exporting to GCS is valid for cheap storage, BigQuery is the native tool for long-term querying.

Why C is incorrect: Premium support does not alter or extend the technical retention limits of Cloud Logging.

Why D is incorrect: Running a custom cron job to download logs is unreliable, prone to failure, and creates an on-premises storage burden when native cloud sinks exist.

Question 18

Correct Answer: B

Why B is correct: The gcloud config configurations feature allows you to create multiple named profiles (e.g., one for "dev" and one for "prod"). Each profile stores its own project ID, compute zone, and authenticated user account. You can instantly switch contexts by activating the desired configuration.

Why A is incorrect: Running gcloud init every time is tedious and requires you to walk through the interactive setup wizard each time you switch.

Why C is incorrect: Deleting the configuration directory forces you to completely re-authenticate and lose all settings, which is highly inefficient.

Why D is incorrect: While GOOGLE_APPLICATION_CREDENTIALS authenticates your application code (Service Accounts), it does not change the active user or project context for your interactive gcloud CLI commands.

Question 19

Correct Answer: B

Why B is correct: Migrate for Compute Engine is specifically designed for fast, lift-and-shift block-level migrations of entire VMs (OS, apps, data) from on-premises (VMware, Hyper-V) directly to Compute Engine VMs with minimal refactoring.

Why A is incorrect: Migrate to Containers (m2c) is used when you want to modernize and convert the VM into a Docker container to run on GKE or Cloud Run. The prompt specifies a "lift-and-shift" with "minimal refactoring".

Why C is incorrect: Cloud Build is a CI/CD platform used to build software and container images, not a VM migration tool.

Why D is incorrect: Database Migration Service only migrates the MySQL database portion, not the Linux OS or the Apache/PHP application files.

Question 20

Correct Answer: B

Why B is correct: Kubernetes Secrets let you store and manage sensitive information, such as passwords, OAuth tokens, and ssh keys. The most native and secure way to inject these into a Pod is by mounting the Secret as a volume or exposing it as an environment variable in the Pod spec.

Why A is incorrect: Hardcoding API keys in a Dockerfile or source code is a major security violation, as anyone with access to the image repository can extract the key.

Why C is incorrect: While technically possible, building custom logic in your application to authenticate to Cloud Storage and download an API key at startup is unnecessary overhead compared to native Kubernetes Secrets.

Why D is incorrect: Storing the key directly in plain text in the Pod YAML file (e.g., in a ConfigMap or plain env var) exposes it to anyone who can view the cluster configuration.

Question 21

Correct Answer: B

Why B is correct: Primitive roles (viewer, editor, owner) apply broadly to almost all resources in a project, violating the principle of least privilege. Predefined roles (like compute.viewer) provide granular permissions scoped only to specific services, ensuring users only have access to what they need.

Why A is incorrect: IAM roles do not have a cost associated with them.

Why C is incorrect: Primitive roles can be granted at the Organization, Folder, or Project level.

Why D is incorrect: Both predefined and primitive roles are managed and updated by Google Cloud as new features are released.

Question 22

Correct Answer: C

Why C is correct: Cloud Run is a fully managed serverless platform for stateless containers. It automatically scales up to handle massive traffic spikes and, crucially, scales to zero when there is no traffic, meaning you pay exactly zero dollars when idle.

Why A is incorrect: Compute Engine with an Autoscaler requires a minimum of one VM to always be running, meaning you are paying even when traffic is zero.

Why B is incorrect: GKE Standard requires underlying control plane and node infrastructure to be running at all times, incurring constant costs.

Why D is incorrect: App Engine Flexible requires at least one underlying Compute Engine instance to be running at all times to serve traffic; it cannot scale to zero. (Only App Engine Standard scales to zero).

Question 23

Correct Answer: B

Why B is correct: The SSH-in-browser tool relies on IAP TCP forwarding to tunnel SSH traffic to VMs without external IPs. For this to work, a VPC firewall rule must be configured to allow ingress traffic on TCP port 22 explicitly from the Google IAP IP range (35.235.240.0/20).

Why A is incorrect: While OS Login roles are used for SSH key management, a timeout implies a network-level blockage (firewall), not an authentication denial.

Why C is incorrect: The SSH-in-browser tool automatically generates ephemeral SSH keys and transfers them to the VM for you; you do not need local keys.

Why D is incorrect: If the Compute Engine API were disabled, you would not be able to see the VM or the SSH button in the console at all.

Question 24

Correct Answer: B

Why B is correct: A Cloud DNS Private Zone manages DNS records for internal, private domains (.local, .internal). These records are only resolvable by resources within authorized VPC networks, ensuring they are invisible to the public internet.

Why A is incorrect: A Public Zone creates DNS records that are resolvable by anyone on the internet, which violates the security requirement.

Why C is incorrect: Static routes manage IP traffic routing (Layer 3), not DNS name resolution.

Why D is incorrect: Cloud NAT provides outbound internet connectivity for private instances; it does not provide DNS resolution services.

Question 25

Correct Answer: B

Why B is correct: The URL Map (also known as routing rules) is the component of an HTTP(S) load balancer that inspects the incoming request URL and path (e.g., /video/*) and routes the traffic to the appropriate backend service or backend bucket.

Why A is incorrect: The Frontend configuration handles the incoming IP address, port, and SSL certificates, not HTTP path routing.

Why C is incorrect: The Backend Service manages health checks and capacity for a specific group of instances, but it does not evaluate the request URL path.

Why D is incorrect: Firewall rules operate at Layer 3/4 (IPs and Ports) and cannot inspect Layer 7 HTTP URL paths like /video/*.

Question 26

Correct Answer: B

Why B is correct: For Point-in-Time Recovery (PITR) to function in Cloud SQL, two features must be enabled beforehand: Automated Backups (to provide a baseline) and Binary Logging (which records every transaction sequentially so they can be replayed to the exact specified timestamp).

Why A is incorrect: High Availability (HA) ensures failover if the primary instance crashes; it is not required for PITR.

Why C is incorrect: Read replicas are for scaling read workloads, not for enabling backup and recovery features.

Why D is incorrect: Query Insights is a performance monitoring tool for diagnosing slow queries, entirely unrelated to database backups.

Question 27

Correct Answer: B

Why B is correct: App Engine Flexible runs your application inside a Docker container on Compute Engine VMs. Because it is VM-based, it allows you to install custom OS packages (via Dockerfile) and write to a persistent local disk.

Why A is incorrect: App Engine Standard runs in a highly restricted sandbox environment. It does not allow custom OS packages and does not have a persistent local disk (only an ephemeral, memory-backed /tmp space).

Why C is incorrect: "App Engine Classic" is not a current Google Cloud product name.

Why D is incorrect: App Engine Flexible perfectly supports these requirements.

Question 28

Correct Answer: B

Why B is correct: Cloud Billing budgets strictly monitor costs and send alert notifications (emails or Pub/Sub messages). Reaching 100% of a budget does not automatically stop resources or suspend billing accounts. You will continue to incur charges for running services until you manually or programmatically shut them down.

Why A is incorrect: Google Cloud will not suspend your account solely based on a budget threshold being crossed.

Why C is incorrect: Resources are not automatically shut down without custom automation logic (like a Cloud Run function listening to a Pub/Sub budget topic).

Why D is incorrect: You are responsible for all charges incurred by your resources, regardless of the budget amount you set. Google Cloud does not forgive charges just because a budget was passed.

Question 29

Correct Answer: B

Why B is correct: Admin Activity audit logs record operations that modify the configuration or metadata of a resource. Changing an IAM policy or modifying a firewall rule are configuration changes, therefore they are recorded here. These logs are always enabled and cannot be disabled.

Why A is incorrect: Data Access audit logs record operations that read metadata or read/write user-provided data (e.g., reading a file from Cloud Storage or running a BigQuery query). They do not track configuration changes.

Why C is incorrect: System Event audit logs record administrative actions taken by Google systems on your behalf, not actions taken by your human administrators.

Why D is incorrect: Policy Denied audit logs record security violations when a user is denied access by VPC Service Controls, not successful configuration changes.

Question 30

Correct Answer: D

Why D is correct: You can increase the size of a zonal persistent disk on-the-fly without stopping the VM. However, simply resizing the disk in the Google Cloud console only provisions the raw block storage. You must then log into the guest OS and use file system commands (like resize2fs for ext4) to expand the file system to recognize the new space.

Why A is incorrect: You do not need to stop the VM to expand a persistent disk. (You would only need to stop it if you wanted to shrink it, which isn't natively supported anyway).

Why B is incorrect: While snapshotting works as a backup, creating a new disk and swapping it is unnecessary downtime when online resizing is fully supported.

Why C is incorrect: The Linux OS will see the larger block device, but it will not automatically resize the file system format to utilize the space. Manual OS-level intervention is required.