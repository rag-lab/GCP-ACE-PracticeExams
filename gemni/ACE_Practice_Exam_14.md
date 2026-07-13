❌ Error

Google Cloud Associate Cloud Engineer - Practice Exam 14
Question 1
Your company wants to ensure that no developer can create external IP addresses for Compute Engine instances in their specific development project. Which Google Cloud feature should you use to enforce this restriction across the entire project?
❌ Error    A. IAM roles
B. VPC Firewall rules
    C. Organization Policies
D. Resource Quotas

Question 2
Your organization is migrating to Google Cloud and wants to centrally manage user authentication and group memberships. You already use an on-premises Active Directory (AD). What is the recommended approach to sync your AD users and groups to Google Cloud Identity?
A. Export users from AD to a CSV file and import them into Cloud Identity manually every week.
    B. Use Google Cloud Directory Sync (GCDS) to synchronize AD with Cloud Identity.
C. Create a script using the Admin SDK API to replicate users to IAM directly.
❌ Error    D. Set up Identity-Aware Proxy (IAP) to directly authenticate users against the on-premises AD.

Question 3
You have configured a billing budget in Google Cloud to monitor costs for a specific project. You want to receive a notification in a Slack channel whenever the cost exceeds 90% of the budget. What should you configure?
A. A Cloud Monitoring alert policy on the billing export dataset in BigQuery.
    B. A budget alert connected to a Pub/Sub topic, and a Cloud Run function to forward the message to Slack.
C. A budget alert that directly sends an email to the Slack channel's generic email address.
D. A custom log-based metric in Cloud Logging to trigger a notification when billing logs indicate the budget is exceeded.

Question 4
You are trying to deploy a new Compute Engine virtual machine with a specific GPU type in the us-central1-a zone, but the deployment fails with a QUOTA_EXCEEDED error. What is the first step you should take to resolve this?
A. Upgrade your billing account to a premium support plan.
B. Change the machine type of the VM to a smaller shape.
    C. Go to the Quotas page in the Google Cloud console and request a limit increase for the specific GPU quota in that region.
D. Delete other unused resources in the project to free up GPU capacity.

Question 5
As a cloud administrator, you need to find all Cloud Storage buckets across your entire Google Cloud organization that have public read access enabled. The organization contains hundreds of projects. What is the most efficient way to gather this information?
A. Write a shell script to loop through every project and execute gcloud storage ls --list-acl on each bucket.
    B. Use Cloud Asset Inventory to search for IAM policies containing the allUsers or allAuthenticatedUsers members with the roles/storage.objectViewer role.
C. Query the Cloud Logging sinks in each project for storage access logs, filtering by unauthenticated users.
D. Configure Security Command Center's Event Threat Detection to block public access automatically across all buckets.

Question 6
The finance team wants to build custom dashboards using Looker to analyze Google Cloud spending down to the specific resource level on a daily basis. How should you provide them with this data?
A. Grant the finance team the Billing Account Viewer role so they can view the Billing Reports in the console.
B. Export billing data to a Cloud Storage bucket as a CSV file and schedule a daily import to Looker.
    C. Configure a Cloud Billing export to a BigQuery dataset and connect Looker to BigQuery.
D. Create a custom dashboard in Cloud Monitoring and share it with the finance team.

Question 7
You are migrating a monolithic, stateful legacy application to Google Cloud. The application requires direct access to a block storage device and runs a custom Linux kernel module. Which compute option is the most appropriate for this workload?
A. Google Kubernetes Engine (GKE)
B. Cloud Run
    C. Compute Engine
D. Cloud Run functions

Question 8
You manage an autoscaled Managed Instance Group (MIG) behind an external Application Load Balancer. During traffic spikes, the MIG successfully scales up, but the new instances take 5 to 7 minutes to start serving traffic because they must download large configuration files and install software on boot. How can you most effectively reduce the time it takes for new instances to become ready?
A. Increase the maximum number of instances in the autoscaling policy.
    B. Create a custom machine image that already includes the required configuration files and software, and update the instance template to use this image.
C. Use a persistent disk snapshot to restore the configuration files on boot during the startup script execution.
D. Change the autoscaling metric from CPU utilization to HTTP load balancing capacity to trigger scaling earlier.

Question 9
Your development team wants to deploy a containerized application to Google Kubernetes Engine (GKE). They do not want to manage underlying compute nodes, OS upgrades, or cluster capacity planning. They only want to pay for the CPU and memory requested by their Pods. Which GKE deployment mode should they choose?
A. GKE Standard cluster with Node Auto-Provisioning enabled.
    B. GKE Autopilot.
C. Cloud Run.
D. GKE Standard regional cluster.

Question 10
You need to store millions of archived compliance documents. These documents are rarely accessed (expected to be accessed less than once a year). However, when they are requested during an audit, the files must be retrieved instantly without any delayed recovery time. Which storage solution should you choose to minimize costs?
    A. Cloud Storage Archive storage class
B. Cloud Storage Coldline storage class
C. Cloud Storage Standard storage class
D. Cloud Storage Dual-region bucket with Autoclass enabled

Question 11
You are building a globally distributed gaming leaderboard application. You need a fully managed relational database that provides strong consistency across multiple regions and can scale to handle massive transaction volumes seamlessly. Which database service should you choose?
A. Cloud SQL for PostgreSQL
    B. Cloud Spanner
C. Firestore
D. Cloud Bigtable

Question 12
You have 50 TB of analytical data stored in an on-premises Hadoop cluster. You need to migrate this data to a Google Cloud Storage bucket over your dedicated 10 Gbps Cloud Interconnect connection. What is the most reliable and efficient way to perform this migration?
A. Use the gcloud storage cp command in a bash script running in a loop.
    B. Use Storage Transfer Service for on-premises data.
C. Use BigQuery Data Transfer Service.
D. Compress the data into a single ZIP file and upload it via the Google Cloud Console.

Question 13
You are creating a custom mode Virtual Private Cloud (VPC) network. You have created a subnet in the us-west1 region and another subnet in the europe-west1 region. Can resources in these two subnets communicate with each other using internal IP addresses?
A. No, subnets in different regions cannot communicate internally.
B. Yes, but you must set up VPC Network Peering between the two regions.
    C. Yes, global routing allows resources in the same VPC to communicate across regions internally by default.
D. Yes, but you must first configure a Cloud VPN tunnel between the regions.

Question 14
You have an application running on Compute Engine instances with the network tag web-server. You want to allow incoming HTTP traffic (port 80) only to these instances from the public internet. Using Cloud Next Generation Firewall (Cloud NGFW) policies or VPC firewall rules, how should you configure this?
    A. Ingress rule, source IP ranges 0.0.0.0/0, target tags web-server, allow tcp:80.
B. Egress rule, destination IP ranges 0.0.0.0/0, target tags web-server, allow tcp:80.
C. Ingress rule, source IP ranges 0.0.0.0/0, target service account assigned to the VMs, allow udp:80.
D. Ingress rule, source tags web-server, destination IP ranges 0.0.0.0/0, allow tcp:80.

Question 15
Your team uses Terraform to deploy Google Cloud infrastructure. Multiple engineers work on the same Terraform configuration. To prevent conflicts and state corruption when multiple engineers attempt to run terraform apply simultaneously, what is the best practice?
❌ Error    A. Store the terraform.tfstate file in a Git repository and rely on Git merge conflict resolution.
B. Use a local state file and have engineers communicate on Slack before applying changes.
    C. Configure a Cloud Storage bucket as the remote backend for Terraform to enable state locking.
D. Run Terraform apply operations sequentially using a Cloud Run function triggered by Pub/Sub.

Question 16
You need to create a point-in-time backup of an attached zonal Persistent Disk used by a Compute Engine instance. The disk contains critical database files. What should you do?
A. Create a custom machine image of the instance.
    B. Create a snapshot of the Persistent Disk.
C. Export the disk directly to Cloud Storage.
D. Create a local SSD and copy the files over.

Question 17
You have a GKE Standard cluster. One of your Deployments requires specific hardware (GPUs) to process workloads. You have created a dedicated node pool with GPUs attached. How can you ensure that only the Pods from this specific Deployment are scheduled onto the GPU node pool, and other regular Pods are kept away from it?
A. Use a DaemonSet for the GPU pods and a standard Deployment for the rest.
    B. Apply taints to the GPU node pool and add corresponding tolerations to the GPU Pods' spec.
C. Use Horizontal Pod Autoscaling to scale the GPU nodes based on metric utilization.
D. Configure Node Auto-provisioning to automatically attach GPUs when requested.

Question 18
You have deployed a new revision of a Cloud Run service that contains a major update. Before routing all user traffic to this new revision, you want to send exactly 10% of the traffic to the new revision and keep 90% on the old revision to monitor for errors. What should you do?
A. Create a new Cloud Run service for the new version and use an external Application Load Balancer to split traffic.
    B. Use the Google Cloud console or gcloud to update the traffic splitting configuration of the service to 90% for the old revision and 10% for the new revision.
C. Configure a blue/green deployment pipeline using Cloud Build to automatically split the traffic based on user cookies.
D. Deploy an API Gateway in front of Cloud Run and configure quota limits.

Question 19
You store daily log files in a Cloud Storage Standard bucket. These logs are frequently accessed for the first 30 days. After 30 days, they are rarely accessed but must be kept for exactly 365 days for compliance, after which they should be permanently deleted. What is the most cost-effective way to automate this?
A. Write a Cloud Run function triggered by Eventarc to move files older than 30 days to Coldline, and delete files older than 365 days.
B. Create a Cloud Storage lifecycle rule to transition objects to Nearline storage after 30 days, and another rule to delete objects after 365 days.
C. Set up a daily cron job on a Compute Engine instance to use gcloud storage to manage the file movements and deletions.
    D. Create a Cloud Storage lifecycle rule to transition objects to Archive storage after 30 days, and another rule to delete objects after 365 days.

Question 20
You are managing a critical Cloud Spanner database. A developer accidentally dropped a crucial table, and you need to restore the database to its exact state from 4 hours ago. What is the best way to accomplish this?
    A. Use Spanner's Point-in-Time Recovery (PITR) feature to query or restore the database to the specific timestamp.
B. Restore from the most recent daily on-demand backup.
C. Contact Google Cloud Support to recover the dropped table from the backend storage.
D. Re-import the data from a Cloud Storage export created last week and manually apply transaction logs.

Question 21
You have a Compute Engine instance acting as a bastion host. It currently has an ephemeral external IP address. You need to ensure the external IP address does not change if the instance is restarted. What should you do?
    A. Promote the ephemeral external IP address to a static external IP address.
B. Create a NAT gateway to assign a static internal IP to the instance.
C. Change the subnet's IP range to a static CIDR block.
D. Configure a static route in the VPC network pointing to the instance.

Question 22
You need to monitor the memory utilization of your Compute Engine virtual machines. You notice that CPU utilization is available in Cloud Monitoring by default, but memory utilization is missing. How do you resolve this?
A. Enable the Cloud Monitoring API in the project settings.
    B. Install and configure the Ops Agent on the virtual machines.
C. Create a custom log-based metric for memory utilization.
D. Update the instances' service account to include the Monitoring Metric Writer role.

Question 23
Your security team requires that all VPC Flow Logs and Firewall Rule Logging data be retained for 3 years. Furthermore, the team needs to perform complex, interactive analytical queries on this data using standard SQL syntax. How should you configure Cloud Logging to meet these requirements in the most cost-effective and performant way?
A. Create a log sink at the organization level with a destination of a Cloud Storage Archive bucket.
    B. Create a log sink at the project level with a destination of a BigQuery dataset configured with a 3-year partition expiration.
C. Enable Log Analytics on the default _Default log bucket and extend the retention period to 3 years.
D. Export the logs to a Pub/Sub topic and use a Dataflow pipeline to stream them into a Cloud SQL database.

Question 24
An application running on a Compute Engine instance writes custom application logs to a local text file at /var/log/myapp.log. You need these logs to appear in Cloud Logging so you can create log-based metrics and alert on specific errors. What should you do?
A. Write a cron job script to continuously upload the log file to Cloud Storage, and use Cloud Run functions to parse it into Cloud Logging.
    B. Install the Ops Agent on the VM and configure it with a custom file receiver for /var/log/myapp.log.
C. Mount a Filestore volume to the /var/log directory and configure Cloud Logging to read directly from Filestore.
D. Modify the application code to print logs directly to standard output (stdout) and standard error (stderr) so they are automatically captured without an agent.

Question 25
A new team member needs the ability to list Compute Engine instances and read their configurations across all projects within a specific folder named "Development". What is the best way to grant this access while adhering to the principle of least privilege?
A. Grant the user the Compute Viewer role at the Organization level.
    B. Grant the user the Compute Viewer role at the Folder level for the "Development" folder.
C. Grant the user the Project Viewer role on each project individually.
D. Create a custom role with compute.instances.list and grant it at the billing account level.

Question 26
You created a custom IAM role to allow developers to perform a specific set of actions on Cloud Storage buckets. Several months later, Google Cloud introduces new features for Cloud Storage, and you want to add the new permissions to your custom role. What should you do?
A. Create a new custom role with the new permissions and delete the old one.
    B. Edit the existing custom role and add the new permissions to it.
C. Ask developers to use a Google-managed role instead, as custom roles cannot be updated once created.
D. Use the Google Cloud CLI gcloud iam roles copy command to duplicate the role with updates.

Question 27
Your application running on a Compute Engine VM needs to read files from a Cloud Storage bucket. Which security best practice should you follow to grant this permission?
A. Generate a service account key (JSON file), store it on the VM, and configure the application to use it using the GOOGLE_APPLICATION_CREDENTIALS environment variable.
    B. Attach a custom service account to the VM instance and grant that service account the Storage Object Viewer role on the bucket.
C. Grant the allAuthenticatedUsers group the Storage Object Viewer role on the bucket.
D. Use the default compute service account and grant it the Project Owner role.

Question 28
You have an application running on an on-premises server that needs to access a Google Cloud Pub/Sub topic. You want to avoid downloading and managing long-lived service account keys due to security risks. Which Google Cloud feature should you use?
A. Identity-Aware Proxy (IAP)
B. OS Login
    C. Workload Identity Federation
D. Cloud VPN

Question 29
You have a pod running in a GKE cluster that needs to interact with the Cloud SQL Admin API. You want to follow the principle of least privilege and ensure that only this specific pod gets access, without affecting other pods on the same node. What is the recommended approach?
A. Attach a service account to the GKE node pool with the necessary permissions.
❌ Error    B. Export a service account key and store it as a Kubernetes Secret, then mount it to the pod.
    C. Configure GKE Workload Identity to bind a Kubernetes Service Account to a Google Cloud Service Account.
D. Use Cloud NAT to map the pod's IP address to a static external IP and whitelist it in Cloud SQL.

Question 30
A developer occasionally needs temporary, elevated privileges to perform administrative tasks via the Google Cloud CLI. Your security policy prohibits downloading or distributing long-lived service account keys. What is the most secure way to grant this access?
A. Have the developer share their user account credentials with a system administrator who performs the task.
B. Provide the developer with a service account key that has elevated privileges and instruct them to delete the key immediately after use.
    C. Allow the developer's user account to impersonate a privileged service account by granting them the Service Account Token Creator role on that service account.
D. Temporarily bind the Project Owner role to the developer's user account in IAM and remove it manually later.

Answer Key and Explanations
Question 1

Correct Answer: C

Why C is correct: Organization Policies allow you to programmatically restrict what configurations are allowed across your resource hierarchy (e.g., preventing the creation of external IPs). This restricts resources regardless of the user's IAM permissions.

Why A is incorrect: IAM controls who can access resources, but it cannot restrict specific granular configurations like "no external IPs" without stripping away networking permissions entirely.

Why B is incorrect: VPC Firewall rules control traffic flow in and out of the network, but they do not prevent an engineer from attaching an external IP to a VM.

Why D is incorrect: Quotas limit the number of resources you can consume (e.g., max 10 external IPs), but do not natively restrict developers from provisioning them if the quota limit hasn't been met.

Question 2

Correct Answer: B

Why B is correct: Google Cloud Directory Sync (GCDS) is the standard and supported tool used to securely synchronize users, groups, and contacts from an on-premises Active Directory to Cloud Identity/Google Workspace.

Why A is incorrect: Manual CSV imports are inefficient, error-prone, and do not provide continuous synchronization.

Why C is incorrect: While possible with the Admin SDK, writing a custom script is reinventing the wheel. GCDS is a purpose-built, supported solution for this exact scenario.

Why D is incorrect: Identity-Aware Proxy (IAP) is used to control access to web applications based on identity, not to synchronize directories.

Question 3

Correct Answer: B

Why B is correct: To send automated budget alerts to third-party communication tools like Slack, you must configure the budget alert to publish messages to a Pub/Sub topic, which can then trigger a Cloud Run function to format and send the webhook to Slack.

Why A is incorrect: Billing export data to BigQuery is not real-time, making it an ineffective solution for immediate budget alerting.

Why C is incorrect: Budget alerts can only send emails to users linked to the billing account (Billing Account Administrators/Users); they cannot natively send arbitrary emails to a generic Slack integration email without custom configuration.

Why D is incorrect: Billing data does not appear in Cloud Logging in a way that allows log-based metrics to track aggregated budget thresholds accurately.

Question 4

Correct Answer: C

Why C is correct: A QUOTA_EXCEEDED error signifies that your project has hit its soft limit for a specific resource (in this case, GPUs) in a specific region. The standard operational response is to request a quota limit increase via the IAM & Admin > Quotas page.

Why A is incorrect: Premium support plans do not automatically bypass quota limits. Quotas must be explicitly requested.

Why B is incorrect: Changing the machine shape does not resolve the quota issue if the issue is specifically related to the GPU quota.

Why D is incorrect: While deleting unused resources might free up quota, requesting an increase is the primary, direct way to scale operations without sacrificing other workloads.

Question 5

Correct Answer: B

Why B is correct: Cloud Asset Inventory (CAI) allows you to search across your entire organization for specific resource types and IAM policies. Searching for allUsers or allAuthenticatedUsers efficiently locates publicly accessible buckets.

Why A is incorrect: A custom script iterating through hundreds of projects is extremely slow, prone to API rate limits, and difficult to maintain.

Why C is incorrect: Access logs only show who has accessed the bucket. If a bucket is public but no one has accessed it yet, it will not appear in the logs, leaving a blind spot.

Why D is incorrect: SCC Event Threat Detection monitors for threats; while it can detect anomalies, CAI is the dedicated tool for querying the existing state and configuration of policies.

Question 6

Correct Answer: C

Why C is correct: Configuring a Cloud Billing export to BigQuery automatically streams detailed, granular cost and usage data into a dataset. Looker natively connects to BigQuery to visualize this data.

Why A is incorrect: The console Billing Reports are not customizable enough to build complex dashboards and do not integrate directly with Looker.

Why B is incorrect: CSV exports to Cloud Storage are legacy and much harder to query and maintain compared to the automated BigQuery export.

Why D is incorrect: Cloud Monitoring is for performance and health metrics (CPU, RAM), not granular billing data.

Question 7

Correct Answer: C

Why C is correct: Compute Engine (virtual machines) provides the deep infrastructure access needed to install custom Linux kernel modules and attach block storage (Persistent Disks) required by legacy, stateful monolithic apps.

Why A is incorrect: GKE uses containers. While it supports stateful workloads, containers share the host OS kernel, so custom kernel modules are difficult to manage and generally an anti-pattern.

Why B is incorrect: Cloud Run is for stateless, serverless containers and does not support custom kernels or traditional block storage attachments.

Why D is incorrect: Cloud Run functions are for event-driven, short-lived serverless code snippets, completely unsuited for stateful monoliths.

Question 8

Correct Answer: B

Why B is correct: "Baking" dependencies, configuration files, and software into a custom machine image ensures that instances are fully ready to serve traffic immediately upon boot, drastically reducing startup time.

Why A is incorrect: Increasing the maximum number of instances will not solve the underlying issue of how long each instance takes to boot and initialize.

Why C is incorrect: Restoring from a snapshot takes time, and you still have to run startup scripts to configure the OS, which is slower than using a pre-configured image.

Why D is incorrect: Changing the metric triggers scaling based on a different threshold, but the 5 to 7 minute delay to provision will still exist.

Question 9

Correct Answer: B

Why B is correct: GKE Autopilot is a fully managed deployment mode where Google provisions and manages the underlying node infrastructure, scales clusters automatically, and charges based on the pod-level CPU and memory requests.

Why A is incorrect: Standard clusters, even with Node Auto-Provisioning, still require you to manage node pools and pay for the underlying compute instances, regardless of pod utilization.

Why C is incorrect: While Cloud Run abstracts infrastructure, the team explicitly requested to deploy to Kubernetes (GKE).

Why D is incorrect: Standard regional clusters require you to manage the underlying compute nodes.

Question 10

Correct Answer: A

Why A is correct: Cloud Storage Archive is designed specifically for data accessed less than once a year. Unlike archive tiers in some other clouds, Google Cloud Storage provides millisecond latency (no delayed recovery time) for all storage classes, making Archive the cheapest and most appropriate option.

Why B is incorrect: Coldline is designed for data accessed up to once a quarter. Archive is more cost-effective for yearly access.

Why C is incorrect: Standard is for frequently accessed data and is the most expensive storage class.

Why D is incorrect: Autoclass transitions objects automatically based on access, but for strictly archived compliance data, placing it directly in Archive is more predictable and cost-effective.

Question 11

Correct Answer: B

Why B is correct: Cloud Spanner is Google's fully managed, horizontally scalable, relational database service that provides strong consistency across regions and handles massive global transaction volumes.

Why A is incorrect: Cloud SQL for PostgreSQL is a regional relational database and does not scale horizontally for massive global writes out-of-the-box like Spanner.

Why C is incorrect: Firestore is a NoSQL document database, not a relational database.

Why D is incorrect: Cloud Bigtable is a NoSQL wide-column database, not a relational database.

Question 12

Correct Answer: B

Why B is correct: Storage Transfer Service is the purpose-built service for securely and reliably migrating large datasets (like 50 TB) from on-premises environments, other clouds, or other GCS buckets into Google Cloud Storage. It handles retries, parallelization, and bandwidth management.

Why A is incorrect: Running gsutil cp or gcloud storage cp in a bash loop for 50 TB is highly prone to failure, lacks native job scheduling, and does not optimize parallel transfers as effectively.

Why C is incorrect: BigQuery Data Transfer Service is used to import data directly into BigQuery datasets, not into Cloud Storage buckets.

Why D is incorrect: Zipping 50 TB of data and uploading it via a web browser console is impractical, will almost certainly timeout or crash, and provides no recovery mechanisms.

Question 13

Correct Answer: C

Why C is correct: Google Cloud VPCs are global resources. Subnets within the same VPC, regardless of their region, can communicate using internal IP addresses by default, thanks to Google's global routing infrastructure.

Why A is incorrect: This is true in other clouds (like AWS, where VPCs are regional), but incorrect in Google Cloud.

Why B is incorrect: VPC Network Peering is used to connect different VPC networks together, not subnets within the same VPC.

Why D is incorrect: Cloud VPN is used to connect on-premises networks to a VPC, or connect VPCs across different projects/organizations, but is unnecessary for intra-VPC communication.

Question 14

Correct Answer: A

Why A is correct: To allow incoming traffic from the internet, you need an Ingress rule. The source must be 0.0.0.0/0 (representing all internet IPs). The target tag ensures the rule only applies to instances with the web-server tag. Finally, you allow TCP port 80 (HTTP).

Why B is incorrect: Egress rules govern outbound traffic from the VPC to the internet. The scenario requires inbound (Ingress) traffic.

Why C is incorrect: While using service accounts is a best practice, the scenario explicitly dictates using network tags (web-server), and HTTP uses TCP, not UDP.

Why D is incorrect: Ingress rules use source IP ranges or source tags to define where traffic comes from. Destination IP ranges are used in Egress rules.

Question 15

Correct Answer: C

Why C is correct: Configuring a Cloud Storage bucket as the remote backend for Terraform securely stores the state file centrally and natively supports state locking, preventing concurrent executions from corrupting the state.

Why A is incorrect: Storing state files in Git is a major security risk (secrets may be exposed) and Git merge conflicts do not properly lock state during execution.

Why B is incorrect: Relying on manual Slack communication is prone to human error and does not programmatically prevent concurrent state modification.

Why D is incorrect: While running sequentially avoids conflicts, engineering a custom Pub/Sub pipeline is unnecessary overhead when Terraform natively supports Cloud Storage backends.

Question 16

Correct Answer: B

Why B is correct: A Persistent Disk snapshot provides an incremental, point-in-time backup of the disk. This is the standard operational procedure for backing up Compute Engine attached disks.

Why A is incorrect: Creating an image is typically used as a template to create new instances, not as a routine point-in-time backup strategy for data disks.

Why C is incorrect: You cannot export a raw Persistent Disk directly to Cloud Storage in one click; you must snapshot it or export an image, but snapshotting is the immediate, native backup method.

Why D is incorrect: Local SSDs are ephemeral. If the VM terminates, the data on the Local SSD is lost permanently, making it a terrible backup destination.

Question 17

Correct Answer: B

Why B is correct: Kubernetes taints are applied to nodes to repel Pods that do not tolerate the taint. By applying a taint to the GPU node pool and a toleration to the GPU Pods, you ensure only the GPU Pods can schedule there.

Why A is incorrect: A DaemonSet runs a copy of a pod on every node, which does not restrict scheduling solely to the GPU nodes without additional node selectors/affinity.

Why C is incorrect: HPA scales the number of Pods based on metrics, but does not control where those pods are scheduled.

Why D is incorrect: Node Auto-provisioning manages cluster capacity dynamically but does not prevent non-GPU pods from landing on GPU nodes if capacity is available.

Question 18

Correct Answer: B

Why B is correct: Cloud Run natively supports traffic splitting between multiple revisions of a service. You can update this configuration directly in the console or via gcloud to precisely route 10% to the new revision and 90% to the old.

Why A is incorrect: Creating an entirely new service changes the application URL and introduces unnecessary load balancer complexity.

Why C is incorrect: While possible with complex custom architecture, it is unnecessary because Cloud Run has built-in traffic splitting.

Why D is incorrect: API Gateway manages API routing, authentication, and quotas, but using it solely to split traffic for a Cloud Run revision is overly complex and ignores built-in features.

Question 19

Correct Answer: D

Why D is correct: Cloud Storage lifecycle rules can automatically transition objects between storage classes. Since the data is "rarely accessed" (best suited for Archive) and must be retained for exactly 365 days, moving to Archive after 30 days and deleting after 365 days is the most cost-effective and automated method.

Why A is incorrect: Writing a custom Eventarc function is operational overhead and more expensive than using native built-in lifecycle policies.

Why B is incorrect: Nearline is designed for data accessed once a month. Archive is cheaper for data that is rarely accessed.

Why C is incorrect: A cron job running gcloud storage requires managing a VM, incurs compute costs, and is less reliable than native bucket lifecycle policies.

Question 20

Correct Answer: A

Why A is correct: Cloud Spanner supports Point-in-Time Recovery (PITR), allowing you to query or restore data from any microsecond in the past (up to a configured retention period, typically up to 7 days). This is the exact tool for recovering from an accidental drop.

Why B is incorrect: A daily backup from the previous night would result in up to 24 hours of data loss. PITR allows you to recover to exactly 4 hours ago.

Why C is incorrect: Google Cloud Support cannot natively "undelete" a table faster or better than you can by using the built-in PITR feature.

Why D is incorrect: Manually importing data and applying transaction logs is an immensely complex, manual process that is entirely unnecessary given Spanner's native PITR capabilities.

Question 21

Correct Answer: A

Why A is correct: You can promote an ephemeral external IP address to a static external IP address in the VPC > External IP addresses section. This ensures the IP remains assigned to your project and bastion host even after reboots.

Why B is incorrect: A NAT gateway allows internal instances to access the internet. It does not provide an external IP inbound to the bastion host.

Why C is incorrect: A subnet CIDR block dictates the range of internal IPs, not external IPs.

Why D is incorrect: Static routes control internal traffic routing within the VPC, they do not manage the assignment of external IP addresses.

Question 22

Correct Answer: B

Why B is correct: By default, Google Cloud hypervisor captures standard metrics like CPU, Disk I/O, and Network traffic. However, the hypervisor cannot see inside the OS to gauge memory (RAM) usage. You must install the Ops Agent to capture memory utilization metrics.

Why A is incorrect: The Cloud Monitoring API is generally enabled by default for standard metrics, but enabling it does not magically pull memory metrics without an agent on the VM.

Why C is incorrect: Creating a log-based metric implies parsing text logs for memory stats, which is inefficient. Memory is a time-series metric natively collected by the Ops Agent.

Why D is incorrect: While the service account needs the Metric Writer role, simply adding the role won't generate memory metrics without the Ops Agent installed to actually collect them.

Question 23

Correct Answer: B

Why B is correct: BigQuery is Google Cloud's enterprise data warehouse, specifically designed for complex, interactive standard SQL analytical queries on massive datasets. Routing logs to a BigQuery dataset with a 3-year partition expiration satisfies both the analytical and retention requirements perfectly.

Why A is incorrect: Cloud Storage Archive is excellent for cheap long-term retention, but you cannot run interactive, complex SQL queries directly on Archive storage without additional tools (like BigQuery Omni/external tables), making it less performant than native BigQuery.

Why C is incorrect: While Log Analytics on log buckets allows standard SQL queries, default buckets have restrictions and BigQuery remains the canonical, most robust destination for complex analytics and multi-year data retention.

Why D is incorrect: Using Dataflow and Cloud SQL is an over-engineered anti-pattern for log analytics, as Cloud SQL is not an analytical data warehouse.

Question 24

Correct Answer: B

Why B is correct: The Google Cloud Ops Agent can be configured with a custom receiver to continuously read, parse, and upload custom application log files (like /var/log/myapp.log) directly into Cloud Logging.

Why A is incorrect: A cron job uploading files to GCS and using Cloud Run functions is a massive over-complication of something the Ops Agent does natively.

Why C is incorrect: Cloud Logging does not "read" from Filestore mounts. Logs must be ingested via the Logging API, which the Ops Agent handles.

Why D is incorrect: While printing to stdout/stderr is a best practice for containers (GKE, Cloud Run), standard Compute Engine VMs do not automatically ingest stdout into Cloud Logging without the Ops Agent or a systemd journal configuration.

Question 25

Correct Answer: B

Why B is correct: IAM policies are inherited top-down. By granting the Compute Viewer role at the Folder level ("Development"), the user automatically inherits read-only access to Compute Engine resources in all projects within that folder, satisfying least privilege better than Org-level access.

Why A is incorrect: Granting access at the Organization level gives the user access to all projects, violating the principle of least privilege (they only need access to the "Development" folder).

Why C is incorrect: While granting access on each project individually works, it is tedious, unscalable, and difficult to manage as new projects are added to the folder.

Why D is incorrect: IAM roles are not granted at the billing account level to control access to project resources (like Compute Engine).

Question 26

Correct Answer: B

Why B is correct: Custom IAM roles are mutable. You can edit them at any time via the Google Cloud console, gcloud, or API to add or remove permissions as needed.

Why A is incorrect: You do not need to delete the old role and recreate it; roles can be updated in place.

Why C is incorrect: Custom roles can absolutely be updated.

Why D is incorrect: While you could copy it, doing so requires updating all IAM bindings to use the new copied role, which is unnecessary since you can simply update the existing role directly.

Question 27

Correct Answer: B

Why B is correct: The most secure way to authenticate a Compute Engine instance to other Google Cloud services is to attach a user-managed (custom) service account to the instance and apply the principle of least privilege by granting it only the necessary roles (e.g., Storage Object Viewer).

Why A is incorrect: Exporting and storing JSON keys on a VM is a major security risk. If the VM is compromised, the key is stolen. Attached service accounts use metadata server credentials securely rotated by Google.

Why C is incorrect: allAuthenticatedUsers grants access to anyone with a Google account, effectively making the data public, violating strict security boundaries.

Why D is incorrect: The default compute service account often has the broad Project Editor role by default, which violates the principle of least privilege.

Question 28

Correct Answer: C

Why C is correct: Workload Identity Federation allows external identities (like an on-premises Active Directory or AWS IAM) to impersonate a Google Cloud service account to access resources (like Pub/Sub) without needing to download, store, or rotate long-lived JSON service account keys.

Why A is incorrect: Identity-Aware Proxy (IAP) protects web applications and SSH/RDP access by verifying user identity, not external workload service authentication.

Why B is incorrect: OS Login is used to manage SSH access to Compute Engine instances using IAM, not to authenticate on-prem apps to GCP APIs.

Why D is incorrect: Cloud VPN connects networks securely, but it does not inherently provide IAM authentication for API calls.

Question 29

Correct Answer: C

Why C is correct: GKE Workload Identity is the recommended way to securely map a Kubernetes Service Account (KSA) to a Google Cloud Service Account (GSA). This ensures that only the specific Pod using that KSA receives the permissions, adhering strictly to least privilege.

Why A is incorrect: Attaching a service account to the node pool grants those permissions to every pod running on that node, violating least privilege.

Why B is incorrect: Exporting and managing service account keys as Kubernetes Secrets is less secure than Workload Identity, as keys can be leaked and must be rotated manually.

Why D is incorrect: Cloud NAT and IP whitelisting provide network-level security, but do not provide the IAM authentication required to call the Cloud SQL Admin API.

Question 30

Correct Answer: C

Why C is correct: Service Account impersonation allows a user to temporarily act as a service account and utilize its permissions. Granting the user the Service Account Token Creator role enables them to generate short-lived credentials dynamically, entirely avoiding the security risks of downloading long-lived JSON keys.

Why A is incorrect: Sharing credentials violates fundamental security and auditing principles (non-repudiation).

Why B is incorrect: Generating and distributing keys is exactly what the security policy prohibits.

Why D is incorrect: Temporarily binding Project Owner is overly broad (violating least privilege) and manual removal is prone to human error (forgetting to remove it).