# Google Cloud Associate Cloud Engineer (ACE) - Practice Exam 2

## Questions

### Question 1
You are deploying a new version of your web application to App Engine Standard Environment. You want to test this new version with a small subset of your users before fully rolling it out. What is the easiest way to achieve this?

A. Deploy the new application to a completely separate App Engine project and use a third-party DNS service to route 10% of traffic to the new project.
B. Deploy the new version to the existing service and use the App Engine Traffic Splitting feature to route 10% of traffic to the new version.
C. Modify your application code to randomly serve the new UI to 10% of users.
D. Create an External HTTP(S) Load Balancer and configure an algorithm to split traffic between two App Engine instances.

### Question 2
You frequently use Google Cloud Shell to manage your environment. You installed a custom script in the `/home/user/` directory yesterday, but today when you opened Cloud Shell, the script is gone. However, another script you stored in your home directory last week is still there. Why might the recent script be missing?

A. Cloud Shell directories are entirely ephemeral and reset every time you log out.
B. The script was stored in the ephemeral `/tmp/` directory, not the persistent home directory.
C. You did not run `gcloud config save` before exiting the session.
D. Cloud Shell home directories have a strict 1 GB limit, and old files are deleted to make room.

### Question 3
An external vendor needs to upload a large data file directly into your Cloud Storage bucket. The vendor does not have a Google account, and you do not want to make the bucket publicly writable. What is the most secure way to allow this upload?

A. Create a temporary Google Cloud user account for the vendor.
B. Generate a Signed URL for the bucket with HTTP PUT method allowed, and send the URL to the vendor.
C. Change the bucket permissions to `allUsers` with `roles/storage.objectCreator` for one hour, then revert it.
D. Set up an FTP server on Compute Engine to receive the file and copy it to the bucket.

### Question 4
You have a Managed Instance Group (MIG) serving a web application. Traffic spikes unpredictably. You want to ensure the MIG adds more instances automatically when the average CPU utilization exceeds 70%. What should you configure?

A. A Cloud Monitoring Alert Policy that triggers a Cloud Function to run a `gcloud` scale command.
B. An Autoscaling policy on the MIG based on the CPU utilization metric set to a target of 70%.
C. A scheduled cron job that scales the group up during known peak hours.
D. A Cloud Load Balancer with CPU-based backend scaling.

### Question 5
Your company has multiple departments, each with its own Google Cloud project. To simplify network management and centralize firewall rules, you want all projects to share a single VPC network. Which feature should you use?

A. VPC Network Peering
B. Shared VPC
C. Cloud VPN
D. Cloud Interconnect

### Question 6
You are an administrator for your organization. A new finance manager joins the company and needs to view past invoices and payment history in Google Cloud, but should not be able to modify any infrastructure resources. Which IAM role should you grant them?

A. `roles/billing.admin`
B. `roles/viewer`
C. `roles/billing.viewer`
D. `roles/browser`

### Question 7
You are creating a new BigQuery dataset to store user analytics data. Due to data sovereignty laws, this data must reside physically within the European Union. At what level in BigQuery do you define the geographic location of the data?

A. At the Project level.
B. At the Dataset level.
C. At the Table level.
D. At the Organization level.

### Question 8
You have a Google Kubernetes Engine (GKE) cluster. You want to ensure that the nodes in your cluster are automatically updated to the latest stable Kubernetes version without any manual intervention. What should you enable?

A. Node Auto-Repair
B. Cluster Autoscaler
C. Node Auto-Upgrades
D. Horizontal Pod Autoscaler

### Question 9
Your on-premises data center needs a dedicated, highly available, and low-latency physical connection to Google Cloud that supports at least 10 Gbps throughput to transfer massive datasets. Which networking service meets this requirement?

A. Dedicated Interconnect
B. Cloud VPN
C. Partner Interconnect
D. Direct Peering

### Question 10
Your application serves video assets globally. You want to store these assets in Cloud Storage and ensure they are highly available across multiple regions to protect against region-wide outages. Which bucket location type should you choose?

A. Regional
B. Multi-region
C. Dual-region
D. Zonal

### Question 11
A junior developer accidentally deleted a production Google Cloud project. You need to recover the project immediately. Under what conditions is project recovery possible?

A. Projects cannot be recovered once deleted; the deletion is instantaneous and permanent.
B. The project can be recovered within 30 days of deletion from the Resource Manager.
C. The project can be recovered at any time by contacting Google Cloud Support.
D. The project can only be recovered if a project-level backup was previously configured.

### Question 12
You are migrating an existing Node.js application to Cloud Run. The application is capable of handling multiple concurrent requests per instance efficiently. To reduce the number of instances spawned and lower costs, which Cloud Run configuration should you adjust?

A. Increase the CPU allocation.
B. Set the execution environment to generation 2.
C. Increase the Concurrency setting (e.g., to 80).
D. Decrease the Memory allocation.

### Question 13
You have 10 web server VMs and 5 database VMs in the same VPC network. You want to create a firewall rule that allows incoming port 80 traffic only to the web servers. What is the most robust and secure way to target the web servers in the firewall rule?

A. List the internal IP addresses of all 10 web servers in the firewall rule's target IPs.
B. Target the firewall rule using the specific Service Account attached to the web server VMs.
C. Target the firewall rule to the entire VPC network.
D. Assign a static external IP to each web server and use those in the firewall rule.

### Question 14
You want to create a custom dashboard in Cloud Monitoring to display CPU utilization, memory usage, and active connections for your Compute Engine instances on a single screen. What is the first step to group these resources?

A. Create a new Cloud Logging sink.
B. Create a new Workspace (or use the default project scope) in Cloud Monitoring.
C. Export the metrics to BigQuery and use Looker Studio.
D. Enable the Stackdriver API on the Compute Engine instances.

### Question 15
You want to run a piece of Python code automatically every time a new file is uploaded to a specific Cloud Storage bucket. You want a fully managed, serverless solution. Which service should you use?

A. App Engine Standard
B. Cloud Functions (Event-driven)
C. Compute Engine with a startup script
D. Google Kubernetes Engine

### Question 16
Your application needs to securely connect to an external third-party API using a sensitive API key. You do not want to hardcode this API key in your source code or store it in plain text configuration files. Which Google Cloud service is designed specifically to manage, version, and access this API key securely?

A. Cloud Key Management Service (KMS)
B. Cloud Identity
C. Secret Manager
D. Cloud Storage encrypted buckets

### Question 17
You are planning to migrate an application to App Engine. The application relies on custom operating system-level binaries (C++ libraries) that must be installed on the underlying OS. Which App Engine environment must you use?

A. App Engine Standard Environment
B. App Engine Flexible Environment
C. Cloud Functions
D. Both Standard and Flexible support custom OS binaries.

### Question 18
You just installed the Google Cloud CLI (`gcloud`) on a new workstation. You want to authenticate, set your default project, and configure your default compute region. What single command starts an interactive prompt to do all of this?

A. `gcloud auth login`
B. `gcloud config set project`
C. `gcloud setup`
D. `gcloud init`

### Question 19
Your company is designing a globally distributed application that requires a relational database. The database must provide strong consistency, support standard SQL, and scale horizontally across multiple regions globally to handle massive petabyte-scale workloads. Which database service fits this description?

A. Cloud SQL
B. Bigtable
C. Cloud Spanner
D. Firestore

### Question 20
A developer complains that their Compute Engine VM cannot access a specific Cloud Storage bucket. You verify the VM has a service account attached. You want to check if the attached service account actually has the `storage.objects.get` permission on that specific bucket. Which tool provides the quickest way to simulate and verify this specific IAM permission?

A. IAM Policy Troubleshooter
B. Security Command Center
C. Logs Explorer
D. Identity-Aware Proxy

---

## Answer Key and Explanations

### Question 1
Correct Answer: B
Why B is correct:
App Engine natively supports Traffic Splitting. You can deploy multiple versions of a single service and configure App Engine to route a specific percentage of traffic (e.g., 10%) to the new version for A/B testing or canary deployments.
Why A is incorrect:
Creating an entirely new project and using third-party DNS is overly complex and ignores App Engine's built-in capabilities.
Why C is incorrect:
Modifying application code to handle routing is an anti-pattern. Traffic routing should be handled by the infrastructure/platform layer.
Why D is incorrect:
App Engine handles its own load balancing and traffic splitting; you do not need to manually configure an External Load Balancer just to split traffic between App Engine versions.

### Question 2
Correct Answer: B
Why B is correct:
In Google Cloud Shell, only the `/home/user/` directory (the $HOME directory) is persistent across sessions (up to 5 GB). All other directories, including `/tmp/` or `/usr/`, are part of an ephemeral Docker container that is destroyed and recreated when the session ends. If the script was saved outside the home directory, it will be lost.
Why A is incorrect:
Cloud Shell home directories are persistent, not ephemeral.
Why C is incorrect:
`gcloud config save` does not exist and is not related to file persistence.
Why D is incorrect:
The limit is 5 GB, not 1 GB, and Cloud Shell does not randomly delete files to make room; it simply rejects new files if the quota is reached.

### Question 3
Correct Answer: B
Why B is correct:
Signed URLs provide cryptographic, time-limited access to perform specific actions (like a PUT upload) on specific Cloud Storage objects without requiring the user to have a Google account or broad permissions.
Why A is incorrect:
Creating a temporary user account for an external vendor adds administrative overhead and requires managing passwords and lifecycle.
Why C is incorrect:
Opening the bucket to `allUsers` (the entire internet) even temporarily is a severe security risk.
Why D is incorrect:
Setting up an FTP server on a VM is a legacy pattern, adding immense operational overhead when Cloud Storage handles this natively via Signed URLs.

### Question 4
Correct Answer: B
Why B is correct:
Managed Instance Groups (MIGs) have a built-in Autoscaler. You simply configure an autoscaling policy targeting a specific metric, such as CPU utilization at 70%, and the MIG will automatically add or remove instances to maintain that average.
Why A is incorrect:
Using a Cloud Function triggered by an alert is reinventing the wheel and is much slower and more error-prone than native MIG autoscaling.
Why C is incorrect:
A scheduled cron job is for predictable spikes (e.g., 9 AM every Monday). The prompt states traffic spikes are "unpredictable."
Why D is incorrect:
The Load Balancer routes traffic; it does not directly manage the lifecycle (scaling up/down) of the backend VMs. The MIG handles scaling.

### Question 5
Correct Answer: B
Why B is correct:
Shared VPC allows an organization to connect resources from multiple separate projects to a common VPC network in a central "host" project. It allows for centralized network management and security policies while keeping project administration decentralized.
Why A is incorrect:
VPC Peering connects two separate VPCs. Managing many peered VPCs is complex and does not centralize the network into a single VPC.
Why C is incorrect:
Cloud VPN connects Google Cloud networks to on-premises networks over the internet.
Why D is incorrect:
Cloud Interconnect connects on-premises networks to Google Cloud physically.

### Question 6
Correct Answer: C
Why C is correct:
The `roles/billing.viewer` role grants permission to view billing account costs, invoices, and payment history, but does not allow modifying the billing account or viewing/modifying any infrastructure resources.
Why A is incorrect:
`roles/billing.admin` would allow the manager to modify billing settings, link/unlink projects, and manage billing administrators.
Why B is incorrect:
`roles/viewer` grants read-only access to all infrastructure resources in a project, which violates the requirement that they should only see billing data.
Why D is incorrect:
`roles/browser` allows navigating the organizational hierarchy but provides no billing viewing rights.

### Question 7
Correct Answer: B
Why B is correct:
In BigQuery, data location (multi-region or specific region like `eu` or `us-central1`) is defined at the Dataset level upon creation. Once a dataset is created, its location cannot be changed. All tables within the dataset inherit this location.
Why A is incorrect:
A project can contain datasets in multiple different locations.
Why C is incorrect:
Tables exist within datasets and cannot have a separate geographic location from their parent dataset.
Why D is incorrect:
Location is not set at the Organization level.

### Question 8
Correct Answer: C
Why C is correct:
Node Auto-Upgrades ensure that the worker nodes in your GKE cluster are automatically upgraded to the cluster control plane's version without manual intervention.
Why A is incorrect:
Node Auto-Repair detects and recreates unhealthy nodes; it does not upgrade them to new Kubernetes versions.
Why B is incorrect:
Cluster Autoscaler adds or removes nodes based on resource demands, not versions.
Why D is incorrect:
Horizontal Pod Autoscaler scales the number of pod replicas, not nodes.

### Question 9
Correct Answer: A
Why A is correct:
Dedicated Interconnect provides direct physical connections between your on-premises network and Google's network. It is highly available, low-latency, and supports up to 10 Gbps or 100 Gbps per circuit.
Why B is incorrect:
Cloud VPN runs over the public internet. While encrypted, it is subject to internet latency and generally tops out at 3 Gbps per tunnel, which does not meet the 10 Gbps requirement.
Why C is incorrect:
Partner Interconnect is used when you cannot physically reach a Google colocation facility and must use a third-party service provider. Speeds vary and usually cap at 10 Gbps, but Dedicated is the direct enterprise answer for massive throughput.
Why D is incorrect:
Direct Peering connects networks for internet routing (BGP), but does not provide access to internal VPC IPs like Interconnect does.

### Question 10
Correct Answer: B
Why B is correct:
Multi-region buckets store data redundantly across multiple geographical regions within a broader area (like the US, EU, or Asia). This provides the highest level of availability and protection against a single region failing.
Why A is incorrect:
Regional buckets store data in a single region. If that region goes down, the data is temporarily inaccessible.
Why C is incorrect:
Dual-region stores data in exactly two specific regions. Multi-region covers more and is the broader choice for "global" availability within a continent.
Why D is incorrect:
There is no "Zonal" storage class for Cloud Storage.

### Question 11
Correct Answer: B
Why B is correct:
When a Google Cloud project is shut down (deleted), it enters a 30-day pending deletion state. During this 30-day window, a project owner or organizational admin can easily recover it via the Resource Manager.
Why A is incorrect:
Deletion is not instantaneous. There is a 30-day grace period.
Why C is incorrect:
After 30 days, the project and its resources are permanently deleted and cannot be recovered, even by Support.
Why D is incorrect:
Google Cloud manages the 30-day state automatically; no explicit backup configuration is required to pause the deletion.

### Question 12
Correct Answer: C
Why C is correct:
Cloud Run allows you to configure concurrency, which is the maximum number of requests that can be processed simultaneously by a given container instance. By increasing concurrency (default is 80, max is 1000), fewer instances need to spin up to handle high traffic, reducing costs.
Why A is incorrect:
Increasing CPU allocation makes each instance more expensive, though it might be necessary if the high concurrency demands more compute.
Why B is incorrect:
Generation 2 execution environments improve file system performance and network speed but don't explicitly alter the concurrency routing math.
Why D is incorrect:
Decreasing memory might cause the Node.js app to crash under concurrent load and doesn't directly address the instance count logic.

### Question 13
Correct Answer: B
Why B is correct:
Targeting firewall rules by Service Account is the most robust and secure method in Google Cloud. It dynamically applies to any VM running as that service account, regardless of its IP, and is strictly controlled by IAM permissions.
Why A is incorrect:
Hardcoding internal IP addresses is brittle. If a VM is recreated, its internal IP might change, breaking the firewall rule.
Why C is incorrect:
Targeting the entire VPC network would allow traffic to the database VMs as well, violating the principle of least privilege.
Why D is incorrect:
Assigning static external IPs to internal VMs is insecure and unnecessary just to manage internal firewall rules.

### Question 14
Correct Answer: B
Why B is correct:
In Cloud Monitoring, all monitoring, alerting, and dashboarding happens within a Workspace scope. By default, every project has its own scope. You open the Workspace (via the Cloud Console) to begin creating custom dashboards.
Why A is incorrect:
Cloud Logging sinks export log entries to destinations like BigQuery or Pub/Sub. They are not used to build monitoring dashboards for time-series metrics.
Why C is incorrect:
While Looker Studio can visualize BigQuery data, exporting to BigQuery is not the first step to use the native Cloud Monitoring dashboard feature.
Why D is incorrect:
The Stackdriver API is mostly enabled by default for core metrics. While an agent can be installed, creating the Workspace/Dashboard is the administrative step.

### Question 15
Correct Answer: B
Why B is correct:
Event-driven Cloud Functions are serverless, single-purpose functions that can automatically trigger in response to Google Cloud events, such as a file creation (`google.storage.object.finalize`) in a Cloud Storage bucket.
Why A is incorrect:
App Engine Standard is for hosting web applications and HTTP APIs. While it can receive webhooks, it is not purely event-driven serverless like Cloud Functions.
Why C is incorrect:
Compute Engine is IaaS. A startup script runs only when the VM boots, not in response to real-time bucket events.
Why D is incorrect:
GKE requires managing Kubernetes clusters, which is not a fully managed, zero-infrastructure serverless solution for a simple code snippet.

### Question 16
Correct Answer: C
Why C is correct:
Secret Manager is a secure, fully managed centralized service that allows you to store, manage, and audit access to sensitive data such as API keys, passwords, and certificates.
Why A is incorrect:
Cloud KMS manages cryptographic keys used to encrypt data, but it does not store the payload (the API key itself) natively like Secret Manager does.
Why B is incorrect:
Cloud Identity manages user authentication and groups, not application secrets.
Why D is incorrect:
While Cloud Storage is encrypted at rest, using a bucket file to manage an API key lacks native secret versioning, structured payload management, and granular auditing found in Secret Manager.

### Question 17
Correct Answer: B
Why B is correct:
App Engine Flexible Environment runs application containers on Compute Engine VMs, allowing you to use custom runtimes, install third-party OS-level binaries, and write to local disk.
Why A is incorrect:
App Engine Standard runs in a heavily sandboxed environment. You cannot install custom OS packages or arbitrary C++ binaries.
Why C is incorrect:
Cloud Functions is a highly restricted serverless environment that does not support arbitrary OS-level installations.
Why D is incorrect:
Only the Flexible environment supports custom OS binaries.

### Question 18
Correct Answer: D
Why D is correct:
`gcloud init` is the standard initialization command. It launches an interactive prompt that authenticates your user account, allows you to pick a default project, and set default compute regions/zones.
Why A is incorrect:
`gcloud auth login` only handles authentication; it does not prompt you to set up project or region configurations.
Why B is incorrect:
`gcloud config set project` only sets the project, requiring separate commands for authentication and region setup.
Why C is incorrect:
`gcloud setup` is not a valid command.

### Question 19
Correct Answer: C
Why C is correct:
Cloud Spanner is a fully managed relational database service that provides strong consistency, standard SQL semantics, and can scale horizontally to petabytes of data across multiple regions globally.
Why A is incorrect:
Cloud SQL is a regional relational database that scales vertically (up to a limit) but cannot scale horizontally across regions with strong consistency like Spanner.
Why B is incorrect:
Bigtable is a NoSQL wide-column database. It does not support standard SQL or relational schemas.
Why D is incorrect:
Firestore is a NoSQL document database, not a relational SQL database.

### Question 20
Correct Answer: A
Why A is correct:
The IAM Policy Troubleshooter allows you to enter a principal (the service account), a resource (the bucket), and a permission (`storage.objects.get`). It analyzes the IAM policies and tells you explicitly if the principal has access and which policy binding grants or denies it.
Why B is incorrect:
Security Command Center detects broad vulnerabilities and threats, but it is not a targeted IAM simulation tool.
Why C is incorrect:
Logs Explorer can show you "permission denied" errors after they happen, but it does not simulate or troubleshoot the IAM policy hierarchy directly.
Why D is incorrect:
Identity-Aware Proxy secures web applications and SSH tunnels; it has nothing to do with Storage bucket IAM evaluation.
