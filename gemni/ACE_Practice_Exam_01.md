# Google Cloud Associate Cloud Engineer - Practice Exam 1

## Question 1
You want to analyze your Google Cloud cost data in BigQuery for custom reporting. What should you do?
A. Export the billing data manually as CSV and upload to BigQuery.
B. Enable Cloud Billing export to BigQuery.
C. Use Cloud Dataflow to stream billing API data to BigQuery.
D. Use the Pricing Calculator to export to BigQuery.

## Question 2
You are switching between multiple Google Cloud projects in your local terminal. What is the most efficient way to manage different project configurations without specifying the project flag every time?
A. Create multiple gcloud configurations using 'gcloud config configurations create'.
B. Create a bash script to set environment variables before running commands.
C. Re-authenticate using 'gcloud auth login' every time you switch projects.
D. Use the Google Cloud Console instead of the CLI.

## Question 3
Your finance team wants to be alerted automatically in a Slack channel when spending exceeds $1,000. How should you set this up?
A. Create a billing budget and link it to a Pub/Sub topic to trigger a Cloud Function.
B. Write a cron job that calls the Billing API every hour.
C. Set a budget alert to send an email to a Google Group.
D. Configure an anomaly detection alert in Cloud Monitoring.

## Question 4
You are deploying a critical database on Compute Engine. It must survive a zone failure without manual intervention and with minimal downtime. Which storage type should you attach?
A. Zonal persistent disk
B. Local SSD
C. Regional persistent disk
D. Cloud Storage bucket

## Question 5
Your application requires global load balancing but you want to minimize network egress costs. You do not require traffic to travel over Google's private backbone. Which Network Service Tier should you choose?
A. Premium Tier
B. Standard Tier
C. Enterprise Tier
D. Dedicated Tier

## Question 6
Your team is migrating containerized workloads to Google Kubernetes Engine (GKE) but lacks Kubernetes administrative expertise. You want to offload node management and OS patching to Google. Which option should you choose?
A. GKE Standard
B. GKE Autopilot
C. Compute Engine Managed Instance Groups
D. Cloud Run

## Question 7
You need to store regulatory compliance logs for 10 years. The data will likely be read less than once a year. Which Cloud Storage class is the most cost-effective?
A. Standard
B. Nearline
C. Coldline
D. Archive

## Question 8
You have a containerized web application that serves HTTP requests. It needs to scale to zero when not in use to save costs. Where should you deploy it?
A. Google Kubernetes Engine (GKE)
B. Compute Engine
C. App Engine Standard
D. Cloud Run

## Question 9
You are creating a custom VPC network for a multi-tier application. Which configuration is valid for subnets?
A. Subnets can span multiple regions.
B. Subnets must have non-overlapping IP CIDR ranges within the VPC.
C. A single subnet can exist in multiple VPCs.
D. Subnets in different regions must use the exact same CIDR block.

## Question 10
You need to apply a VPC firewall rule to a specific subset of Compute Engine instances across different subnets. What is the most robust and secure method?
A. Use network tags.
B. Specify individual VM IP addresses in the rule.
C. Apply the firewall rule to the instances' attached Service Account.
D. Create separate subnets for these instances.

## Question 11
You exported a MySQL database dump to a Cloud Storage bucket. You now need to import it into a new Cloud SQL instance. What prerequisite must be met first?
A. The bucket must be public.
B. The Cloud SQL instance's service account needs the 'storage.objectViewer' role on the bucket.
C. You must use Cloud Dataflow to transform the SQL file.
D. The Cloud SQL instance must be stopped during the import.

## Question 12
Your team runs nightly batch processing jobs that take 2 hours to complete. These jobs are fault-tolerant and can be restarted if interrupted. How can you minimize compute costs?
A. Use Spot/Preemptible VMs.
B. Use committed use discounts for the instances.
C. Use sustained use discounts.
D. Run the jobs on App Engine.

## Question 13
You need to check if a specific Compute Engine instance has exceeded 80% CPU utilization in the last 7 days. Which tool should you use?
A. Compute Engine console VM instances list
B. Cloud Logging
C. Cloud Monitoring Metrics Explorer
D. Cost Table report

## Question 14
Your security team requires all administrative audit logs to be archived in a separate, central project's BigQuery dataset. How do you implement this?
A. Create a Cloud Logging sink in the source project with a destination of the BigQuery dataset in the central project.
B. Manually download the logs daily and upload them to BigQuery.
C. Configure the BigQuery Data Transfer Service to pull logs.
D. Give the security team Owner access to the source project.

## Question 15
You configured a Managed Instance Group (MIG) with an autohealing health check. An instance fails the health check continuously. What does the MIG do?
A. It sends an alert to Cloud Monitoring and waits for manual intervention.
B. It deletes the instance and scales down the MIG size.
C. It recreates the instance using the MIG's instance template.
D. It pauses the entire MIG to prevent cascading failures.

## Question 16
You attempt to provision 10 VMs with NVIDIA T4 GPUs in 'us-central1' but receive a 'Quota exceeded' error. What is the proper resolution?
A. Change the machine type to a larger general-purpose instance.
B. Submit a quota increase request in the IAM & Admin > Quotas page.
C. Purchase a committed use discount for GPUs.
D. Deploy the VMs using a different billing account.

## Question 17
You need to grant a new developer permission to view Compute Engine instances and restart them, but they must NOT be able to delete instances. Which IAM approach is best?
A. Grant the basic 'roles/editor' role.
B. Grant the 'roles/compute.instanceAdmin.v1' role.
C. Create a custom IAM role with only 'compute.instances.get', 'list', 'start', and 'stop' permissions.
D. Grant the developer Service Account User role.

## Question 18
An application running on a Compute Engine instance needs to read files from a Cloud Storage bucket. How should the application authenticate?
A. Use the default Compute Engine service account or a user-managed service account attached to the VM.
B. Hardcode a user's username and password in the application code.
C. Download a service account JSON key and store it on the VM's file system.
D. Use an API key embedded in the application.

## Question 19
You need to securely SSH into a Compute Engine VM that does NOT have an external public IP address. What is the Google-recommended approach?
A. Deploy a bastion host with a public IP address.
B. Assign a temporary public IP to the VM, SSH in, then remove it.
C. Use Identity-Aware Proxy (IAP) TCP forwarding.
D. Connect over the public internet using a custom port.

## Question 20
Which type of Cloud Audit Log records when a user reads metadata or configuration information (e.g., listing Compute Engine instances), and is disabled by default to save storage costs?
A. Admin Activity logs
B. Data Access logs
C. System Event logs
D. Policy Denied logs

---
# Answer Key

### Question 1
**Correct Answer: B**

**Why B is correct:**
Cloud Billing export natively sends daily detailed cost data directly to BigQuery for analysis.

**Why A is incorrect:**
Manual exports are not continuous or automated and require manual effort.

**Why C is incorrect:**
Dataflow is unnecessary overhead since a native continuous export feature exists.

**Why D is incorrect:**
The Pricing calculator is for estimating future costs of unprovisioned resources, not exporting incurred costs.

### Question 2
**Correct Answer: A**

**Why A is correct:**
gcloud configurations allow you to save and easily activate distinct sets of properties (like project ID, compute zone, and account).

**Why B is incorrect:**
While possible, bash scripts are manual workarounds compared to native gcloud configurations.

**Why C is incorrect:**
Re-authenticating does not automatically change the active project property.

**Why D is incorrect:**
Using the Console is not a CLI solution as requested for local terminal usage.

### Question 3
**Correct Answer: A**

**Why A is correct:**
Pub/Sub topics linked to billing budgets can trigger Cloud Functions to send messages to external webhooks like Slack.

**Why B is incorrect:**
A custom cron job is inefficient and prone to errors when native budget alerts exist.

**Why C is incorrect:**
Emails to a Google Group will not directly send automated alerts to a Slack channel.

**Why D is incorrect:**
Cloud Monitoring anomaly detection is for performance metrics, not direct billing thresholds.

### Question 4
**Correct Answer: C**

**Why C is correct:**
Regional persistent disks synchronously replicate data between two zones in the same region, providing HA during a single zone failure.

**Why A is incorrect:**
Zonal persistent disks only exist in one zone and would become unavailable during a zone failure.

**Why B is incorrect:**
Local SSDs are ephemeral and tied to the physical host, making them unsuitable for persistent database high availability.

**Why D is incorrect:**
Cloud Storage is an object store, not block storage required for a standard database file system.

### Question 5
**Correct Answer: B**

**Why B is correct:**
Standard Tier routes traffic over the public internet, which lowers costs at the expense of potential latency, fitting the requirement perfectly.

**Why A is incorrect:**
Premium Tier routes traffic over Google's low-latency global backbone, which is more expensive.

**Why C is incorrect:**
Enterprise Tier is not a valid Google Cloud Network Service Tier.

**Why D is incorrect:**
Dedicated Tier is a fabricated term, not a valid GCP networking tier.

### Question 6
**Correct Answer: B**

**Why B is correct:**
GKE Autopilot manages the entire cluster infrastructure, including nodes, patching, and scaling, offloading operational overhead.

**Why A is incorrect:**
GKE Standard requires the user to manage the node pools and their scaling/patching configurations.

**Why C is incorrect:**
Managed Instance Groups run VMs, not managed Kubernetes containers natively.

**Why D is incorrect:**
Cloud Run runs stateless containers, but the prompt specifically asks to use GKE without node management.

### Question 7
**Correct Answer: D**

**Why D is correct:**
Archive storage is designed for data accessed less than once a year and offers the lowest storage costs.

**Why A is incorrect:**
Standard storage is for frequently accessed data and has the highest storage cost.

**Why B is incorrect:**
Nearline is for data accessed once a month, which is too frequent for this scenario.

**Why C is incorrect:**
Coldline is for data accessed once a quarter.

### Question 8
**Correct Answer: D**

**Why D is correct:**
Cloud Run is specifically designed to run stateless containers, scale based on HTTP traffic, and scale to zero.

**Why A is incorrect:**
GKE requires running node pools that do not scale to zero completely (the control plane and minimum nodes incur costs).

**Why B is incorrect:**
Compute Engine VMs do not natively scale to zero based on HTTP requests without complex custom scaling logic.

**Why C is incorrect:**
App Engine Standard scales to zero but runs code from source, not custom containers (unless using custom runtimes which are less native than Cloud Run).

### Question 9
**Correct Answer: B**

**Why B is correct:**
Subnets within the same VPC must have unique, non-overlapping IP ranges to route traffic correctly.

**Why A is incorrect:**
Subnets in Google Cloud are regional resources; they cannot span multiple regions.

**Why C is incorrect:**
A subnet belongs strictly to one VPC network.

**Why D is incorrect:**
Using the same CIDR block for subnets in the same VPC is invalid due to routing conflicts.

### Question 10
**Correct Answer: C**

**Why C is correct:**
Service Accounts provide a strict, identity-based perimeter; only users with explicit IAM permissions to the service account can apply the rule to a VM.

**Why A is incorrect:**
Network tags can be easily modified by anyone with compute.instances.update permission, making them less secure than Service Accounts.

**Why B is incorrect:**
Hardcoding IP addresses is fragile and scales poorly as instances are created or deleted.

**Why D is incorrect:**
Creating separate subnets just for firewall rules creates unnecessary network architecture complexity.

### Question 11
**Correct Answer: B**

**Why B is correct:**
Cloud SQL uses its own service account to perform the import; this service account must have permission to read the bucket.

**Why A is incorrect:**
Making the bucket public exposes sensitive database dumps to the internet, which is a massive security risk.

**Why C is incorrect:**
Dataflow is not needed; Cloud SQL supports direct SQL dump imports natively.

**Why D is incorrect:**
The Cloud SQL instance must be running, not stopped, to execute the data import operation.

### Question 12
**Correct Answer: A**

**Why A is correct:**
Spot (Preemptible) VMs are highly discounted instances that can be terminated by Compute Engine at any time, perfect for fault-tolerant batch jobs.

**Why B is incorrect:**
Committed use discounts require a 1- or 3-year commitment, which may not be necessary if workloads fluctuate.

**Why C is incorrect:**
Sustained use discounts are automatically applied for VMs running most of the month; nightly 2-hour jobs will not trigger them.

**Why D is incorrect:**
App Engine has execution time limits and is not designed for heavy background batch VM processing.

### Question 13
**Correct Answer: C**

**Why C is correct:**
Cloud Monitoring Metrics Explorer allows you to query, chart, and analyze historical time-series metrics like CPU utilization over custom timeframes.

**Why A is incorrect:**
The Compute Engine console shows basic current metrics, not historical charting over 7 days easily.

**Why B is incorrect:**
Cloud Logging stores text-based event logs, not time-series numerical metric data.

**Why D is incorrect:**
The Cost Table report shows billing data, not infrastructure performance metrics.

### Question 14
**Correct Answer: A**

**Why A is correct:**
A Cloud Logging sink dynamically routes log entries matching a filter to supported destinations like BigQuery, even across projects.

**Why B is incorrect:**
Manual downloads are operationally inefficient and prone to human error.

**Why C is incorrect:**
The BigQuery Data Transfer Service does not natively pull real-time Cloud Logging data; sinks push the data.

**Why D is incorrect:**
Giving Owner access violates the principle of least privilege and does not actually move the logs.

### Question 15
**Correct Answer: C**

**Why C is correct:**
When an instance fails the autohealing health check, the MIG automatically recreates it using the exact specifications in the instance template.

**Why A is incorrect:**
Autohealing does not wait for manual intervention; it takes automated action.

**Why B is incorrect:**
The MIG does not permanently scale down; it attempts to maintain the target size.

**Why D is incorrect:**
Pausing the MIG would cause a massive outage; it only recreates the specific failing instance.

### Question 16
**Correct Answer: B**

**Why B is correct:**
Google Cloud imposes default resource quotas per region; to get more, you must explicitly request a quota increase via the Console.

**Why A is incorrect:**
Changing the machine type to general-purpose removes the requested GPUs, failing the application requirements.

**Why C is incorrect:**
Committed use discounts handle pricing, not hard infrastructure quota limits.

**Why D is incorrect:**
Changing billing accounts does not bypass regional resource quotas and breaks organizational governance.

### Question 17
**Correct Answer: C**

**Why C is correct:**
Custom roles allow you to enforce the principle of least privilege by hand-picking exact permissions like start and stop without delete.

**Why A is incorrect:**
The Editor basic role grants far too many permissions, including deletion, across all services.

**Why B is incorrect:**
The compute.instanceAdmin.v1 role allows full management, including the ability to delete instances.

**Why D is incorrect:**
The Service Account User role only allows attaching identities; it does not grant permissions to start or stop instances natively.

### Question 18
**Correct Answer: A**

**Why A is correct:**
Attaching a service account to the VM provides seamless, secure, temporary credentials to the application via the metadata server without managing keys.

**Why B is incorrect:**
Hardcoding passwords is a critical security vulnerability and violates all best practices.

**Why C is incorrect:**
Storing JSON keys on the VM is insecure and creates key rotation and management overhead compared to attached service accounts.

**Why D is incorrect:**
API keys are for anonymous access or simple APIs (like Maps), not for secure Cloud Storage data access.

### Question 19
**Correct Answer: C**

**Why C is correct:**
IAP TCP forwarding allows secure SSH/RDP access to private VMs by tunneling traffic through Google's identity verification edge servers.

**Why A is incorrect:**
While bastion hosts work, they require managing extra infrastructure, public IPs, and firewall rules.

**Why B is incorrect:**
Assigning temporary IPs is a security risk and operationally tedious.

**Why D is incorrect:**
You cannot connect over the public internet to a VM that has no public IP address.

### Question 20
**Correct Answer: B**

**Why B is correct:**
Data Access logs record API calls that read configuration/metadata or read/write user-provided data. They generate high volume and are disabled by default.

**Why A is incorrect:**
Admin Activity logs record API calls that modify configuration or metadata and are always enabled by default.

**Why C is incorrect:**
System Event logs record Google system actions, not user API calls.

**Why D is incorrect:**
Policy Denied logs record when VPC Service Controls deny an action, not standard read operations.

