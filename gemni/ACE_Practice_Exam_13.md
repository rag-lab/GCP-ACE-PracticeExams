# ACE_Practice_Exam_13.md

## Google Cloud Associate Cloud Engineer (ACE) Practice Exam 2

### Questions

#### Question 1
You are deploying several resources from your local terminal using the Google Cloud CLI (`gcloud`). You are working exclusively in the `us-east1-b` zone and want to stop appending `--zone=us-east1-b` to every Compute Engine command. Which command should you run to establish this as your default zone for the current session?
❌ Error     A. `gcloud init set zone us-east1-b`
    B. `gcloud config set compute/zone us-east1-b`
C. `gcloud compute zones default us-east1-b`
D. `export GOOGLE_CLOUD_ZONE=us-east1-b`

#### Question 2
Your finance team requires a highly granular, queryable report of Google Cloud spending to allocate costs to specific internal departments. They want to use standard SQL to analyze usage down to the individual resource label level. What is the most efficient and supported way to provide this data?
A. Export the billing data as a CSV file from the Cloud Console and import it into a Cloud SQL database daily.
    B. Enable Cloud Billing export to BigQuery, which will automatically stream detailed daily cost and usage data into a designated dataset.
C. Write a Cloud Function that calls the Cloud Billing API every hour and writes the JSON response to Cloud Storage.
D. Use the Google Cloud Pricing Calculator to generate an estimate based on current resources and share the saved link.

#### Question 3
Your data science team needs to run a machine learning batch training job that takes approximately 18 hours to complete. The job checkpoints its progress every 15 minutes, meaning if the server stops, the job can resume from the last checkpoint without losing significant progress. You want to minimize compute costs as much as possible. Which Compute Engine provisioning model should you choose?
A. Shielded VMs
B. Committed Use Discount (CUD) VMs
    C. Spot VMs (Spot Instances)
D. Sole-tenant nodes

#### Question 4
A large retail company has a centralized network security team and several independent development teams. The security team must maintain absolute control over subnets, IP ranges, and firewall rules. However, the development teams need the autonomy to create and manage their own Compute Engine instances and Kubernetes clusters within those pre-approved subnets. Which networking architecture should you implement?
    A. Create a Shared VPC, designating the security team's project as the host project and the development teams' projects as service projects.
B. Create separate VPC networks in each development project and connect them all to the security team's project using VPC Network Peering.
C. Implement Cloud VPN tunnels between all development projects and a central security project.
D. Use a single default VPC network in one project and grant all developers the `Compute Network Admin` role.

#### Question 5
You have a local directory containing 50,000 small text files that you need to upload to a Cloud Storage bucket named `gs://corporate-archive-data`. You want the upload to be fast, multi-threaded, and able to resume automatically if your local internet connection drops. Which command should you use?
A. `gcloud storage cp --recursive ./local-data gs://corporate-archive-data`
    B. `gcloud storage rsync ./local-data gs://corporate-archive-data`
C. `gsutil cp -z ./local-data gs://corporate-archive-data`
D. `gcloud compute instances move ./local-data gs://corporate-archive-data`

#### Question 6
You are managing a frontend web application deployed on a Compute Engine Managed Instance Group (MIG). You need to release a new version of the application. You want to update the instances gradually so that the application remains fully available during the update process, and you want the system to automatically pause the rollout if the new instances fail their health checks. Which action should you take?
A. Delete the existing instance template, create a new one with the same name, and restart the MIG.
    B. Perform a Rolling Update on the MIG, specifying the new instance template and configuring the max surge and max unavailable parameters.
C. Manually SSH into each instance in the MIG one by one and run `git pull` and `systemctl restart`.
D. Create a completely new MIG, update the DNS records to point to the new group, and then delete the old MIG.

#### Question 7
Your team has deployed a microservice using App Engine Standard. You have just deployed a new version of the application (Version V2), but you do not want to route all user traffic to it immediately. You want to route exactly 10% of user traffic to V2 for canary testing, while keeping 90% of traffic on Version V1. How should you configure this?
    A. Use the Cloud Console to configure Traffic Splitting in App Engine, routing by IP address or Cookie, assigning 90% to V1 and 10% to V2.
B. Deploy an external HTTP(S) Load Balancer in front of App Engine and configure the backend service capacity dynamically.
C. Create a Cloud DNS weighted routing policy that resolves 10% of DNS queries to V2's unique URL.
❌ Error     D. Modify the `app.yaml` file of V2 to include `traffic_split: 10` and redeploy.

#### Question 8
You are designing an asynchronous order-processing system. The web frontend receives user orders and needs to pass them to a backend processing service. To handle massive spikes in traffic (like Black Friday sales) without dropping orders or overwhelming the backend, you need a highly durable message broker to buffer the requests. Which Google Cloud service natively provides this decoupled messaging architecture?
A. Cloud SQL
    B. Cloud Pub/Sub
C. Cloud Endpoints
D. Cloud Dataproc

#### Question 9
A production application running on a Compute Engine Linux VM is rapidly running out of storage space on its boot disk. You need to increase the size of the persistent disk from 100 GB to 250 GB. The application cannot experience any downtime or reboots. What are the correct steps to accomplish this?
A. You cannot resize a boot disk without stopping the instance. You must stop the VM, edit the disk size, and start the VM.
B. Create a new 250 GB disk, attach it to the VM, format it, and manually copy all OS files over using the `dd` command.
C. Increase the disk size to 250 GB via the Google Cloud Console or CLI. The Linux OS will immediately and automatically recognize and utilize the new space without further action.
    D. Increase the disk size to 250 GB via the Google Cloud Console or CLI, then SSH into the VM and use native OS tools (like `growpart` and `resize2fs`) to expand the file system into the newly provisioned space.

#### Question 10
You need to be notified immediately via email and Slack if the average CPU utilization of any instance in your production Managed Instance Group exceeds 85% for more than 5 consecutive minutes. Which Google Cloud tool should you use to configure this?
A. Cloud Logging sink
    B. Cloud Monitoring Alerting Policies
C. Cloud Trace
D. Compute Engine Autohealing health checks

#### Question 11
A junior developer accidentally executed a `DROP TABLE` command on a production Cloud SQL for MySQL database exactly 30 minutes ago. You need to restore the database to its exact state from 31 minutes ago. What is required for you to successfully perform this Point-in-Time Recovery (PITR)?
A. You must have taken a manual snapshot 31 minutes ago.
    B. Automated backups and binary logging must have been enabled on the Cloud SQL instance prior to the incident.
C. The database must be configured with a multi-region read replica.
D. You must open a critical support ticket with Google Cloud Support to retrieve the underlying storage blocks.

#### Question 12
Your company has an internal corporate directory application deployed on Compute Engine. It does not have a public external IP address. You want to allow remote employees to securely access this web application from their home internet connections without requiring them to install and connect to a traditional corporate VPN. Which service should you implement?
A. Cloud NAT
    B. Identity-Aware Proxy (IAP)
❌ Error     C. VPC Network Peering
D. Cloud CDN

#### Question 13
You have a fleet of backend Compute Engine instances that do not have external IP addresses for security reasons. However, these instances occasionally need to download software updates and security patches directly from the public internet (e.g., from Ubuntu's package repositories). How should you route this outbound traffic?
A. Assign temporary ephemeral external IPs to the instances via a cron job during patch windows.
B. Route the traffic through an External HTTP(S) Load Balancer configured as a forward proxy.
    C. Configure a Cloud NAT gateway on the VPC router in the region where the instances reside.
D. Create an egress firewall rule allowing port 80/443 to `0.0.0.0/0`.

#### Question 14
A developer requires temporary elevated privileges to execute a specific deployment script from their local workstation. Rather than generating and distributing a highly privileged Service Account JSON key (which poses a security risk if leaked), you want the developer to authenticate using their own Google Workspace credentials and "borrow" the service account's identity. Which IAM role must you grant the developer on the target Service Account?
A. `roles/iam.serviceAccountUser`
    B. `roles/iam.serviceAccountTokenCreator`
C. `roles/iam.serviceAccountAdmin`
D. `roles/editor`

#### Question 15
Your company is deploying a global fleet of millions of IoT sensors. These sensors will stream massive volumes of timestamped telemetry data continuously (millions of writes per second). You need a database that provides single-digit millisecond latency, scales horizontally to handle this massive write throughput, and integrates seamlessly with data analytics pipelines. Which database is the best fit?
    A. Cloud Bigtable
B. Cloud SQL for SQL Server
C. Firestore in Datastore mode
❌ Error     D. Cloud Spanner

#### Question 16
You have deployed a set of pods running a web frontend in a Google Kubernetes Engine (GKE) cluster. Currently, these pods are only accessible from within the cluster. You need to expose this frontend to external internet traffic and ensure Google Cloud automatically provisions a Network Load Balancer. Which Kubernetes resource should you create?
A. A Service of type `ClusterIP`
❌ Error     B. A Service of type `NodePort`
    C. A Service of type `LoadBalancer`
D. An `Ingress` object specifying a backend pod.

#### Question 17
You are auditing a Google Cloud project to determine who modified an IAM policy last week. You open Cloud Logging. Which type of audit log will contain this specific event, and do you need to manually enable it?
A. Data Access audit logs; it must be enabled manually.
B. Admin Activity audit logs; it must be enabled manually.
    C. Admin Activity audit logs; it is enabled by default and cannot be disabled.
D. System Event audit logs; it is enabled by default and cannot be disabled.

#### Question 18
You have analyzed your organization's Compute Engine usage over the last year. You notice that regardless of seasonal traffic spikes, you consistently run a baseline of 50 `n2-standard-4` instances 24 hours a day, 7 days a week. You want to significantly reduce the cost of these baseline instances over the next 3 years. Which pricing model should you apply?
A. Sustained Use Discounts (SUDs)
B. Preemptible VM instances
    C. Committed Use Discounts (CUDs)
D. Flat-rate pricing

#### Question 19
Your compliance department has mandated that a newly created Cloud Storage bucket containing sensitive PII must enforce consistent access control. You need to guarantee that no user can accidentally use Access Control Lists (ACLs) to grant public access to an individual file inside the bucket, overriding IAM policies. What should you configure on the bucket?
    A. Enable Uniform Bucket-Level Access.
B. Apply an Object Retention Lock.
C. Set the default storage class to Coldline.
D. Enable Cloud Key Management Service (KMS) Customer-Managed Encryption Keys (CMEK).

#### Question 20
You have a project containing multiple Compute Engine instances. You need to SSH into an instance named `db-admin-host` via the Google Cloud Console. However, when you click the "SSH" button, the connection times out. The VM is running, you have the `Compute OS Login` role, and OS Login is enabled. What is the most likely network configuration issue preventing access?
    A. The instance does not have a public IP address, and Identity-Aware Proxy (IAP) TCP forwarding is not configured or allowed by firewall rules.
B. The VPC network does not have Cloud NAT enabled.
C. You have not manually uploaded your personal public SSH key to the instance metadata.
D. The instance is in a different region than your local physical workstation.

---

### Answer Key and Explanations

#### Question 1
**Correct Answer:** B

* **Why B is correct:** The `gcloud config set` command modifies the properties in your active gcloud configuration. Setting `compute/zone` ensures that any compute command requiring a zone will default to this value.
* **Why A is incorrect:** `gcloud init` is used for the initial setup flow (authenticating, picking a project) but `set zone` is not a valid subcommand of `init`.
* **Why C is incorrect:** This is completely invalid syntax. There is no `zones default` command group under `gcloud compute`.
* **Why D is incorrect:** While you can set environment variables for some SDKs, `gcloud config` is the standard, persistent, and supported method for configuring the CLI environment.

#### Question 2
**Correct Answer:** B

* **Why B is correct:** Enabling Cloud Billing export to BigQuery is the Google-recommended best practice for detailed billing analysis. It streams detailed data (including labels and project-level breakdown) into a BigQuery dataset where the finance team can query it natively using standard SQL.
* **Why A is incorrect:** CSV exports from the console do not contain the highly granular, resource-level label data required, and manually importing daily is an inefficient operational anti-pattern.
* **Why C is incorrect:** Writing custom scripts to poll the API is unnecessary when Google provides a native, highly reliable, automatic export feature directly to BigQuery.
* **Why D is incorrect:** The Pricing Calculator generates *estimates* for future or theoretical workloads; it does not report on actual historical usage or spend.

#### Question 3
**Correct Answer:** C

* **Why C is correct:** Spot VMs (which replaced Preemptible VMs) offer massive discounts (up to 91%) compared to standard instances. Because Google can terminate them at any time to reclaim capacity, they are perfect for fault-tolerant, checkpointed batch jobs.
* **Why A is incorrect:** Shielded VMs provide enhanced security (verifiable integrity) against rootkits/bootkits; they do not inherently lower compute costs.
* **Why B is incorrect:** CUDs require a 1-year or 3-year strict contract commitment for consistent baseline resources. They are not designed for sporadic, 18-hour batch jobs.
* **Why D is incorrect:** Sole-tenant nodes dedicate an entire physical server to your project for compliance or licensing reasons. They are significantly more expensive than standard multi-tenant VMs.

#### Question 4
**Correct Answer:** A

* **Why A is correct:** Shared VPC natively solves this exact organizational requirement. It allows a centralized host project (owned by security) to define the VPC, subnets, and firewalls, while allowing service projects (owned by developers) to attach resources (VMs, GKE clusters) to those pre-approved subnets without giving developers network admin rights.
* **Why B is incorrect:** VPC Peering connects networks, but it leaves the developers with full control over their own VPCs and firewall rules, violating the security team's requirement for centralized control.
* **Why C is incorrect:** Cloud VPN connects external on-premises networks to Google Cloud. Using it to connect internal Google Cloud projects is an expensive, high-latency architectural anti-pattern.
* **Why D is incorrect:** Granting `Compute Network Admin` to developers breaks the principle of least privilege and allows them to alter the firewall rules the security team is trying to enforce.

#### Question 5
**Correct Answer:** B

* **Why B is correct:** For massively multi-file uploads or synchronizing local directories with a bucket, `gcloud storage rsync` is highly optimized. It compares the source and destination and only uploads missing/changed files, making it inherently resumable and fast. *(Note: `gcloud storage` is the modern CLI replacing the older `gsutil`)*.
* **Why A is incorrect:** While `cp --recursive` works, if the connection drops halfway through 50,000 files, restarting the `cp` command will attempt to re-upload everything from scratch, wasting time and bandwidth.
* **Why C is incorrect:** The `-z` flag in `gsutil` compresses files during upload; it does not make the transfer automatically resumable at the directory level like `rsync`.
* **Why D is incorrect:** The `compute instances move` command is for moving Virtual Machines between zones, not for uploading local data files to Cloud Storage.

#### Question 6
**Correct Answer:** B

* **Why B is correct:** A Rolling Update replaces instances in a MIG gradually according to parameters you set (`max surge` dictates how many extra instances can be spun up, `max unavailable` dictates how many can go offline). The updater natively integrates with health checks and will pause if new instances are unhealthy, ensuring zero downtime.
* **Why A is incorrect:** Deleting a template and restarting a MIG does not guarantee a safe, zero-downtime, health-checked rollout. It is a highly disruptive manual action.
* **Why C is incorrect:** Manually SSHing into instances defeats the entire purpose of an autoscaling Managed Instance Group. Any instances added later by the autoscaler would not have the manually applied updates.
* **Why D is incorrect:** While blue/green deployments are valid, a Rolling Update is the native, built-in mechanism for updating an existing MIG without requiring DNS propagation delays.

#### Question 7
**Correct Answer:** A

* **Why A is correct:** App Engine natively supports Traffic Splitting. You can deploy multiple versions of a service simultaneously and configure the exact percentage of traffic routed to each version via the Console or CLI, splitting by IP address, HTTP Cookie, or random selection.
* **Why B is incorrect:** App Engine manages its own front-end routing. Placing a complex custom Load Balancer in front of App Engine solely for traffic splitting adds unnecessary infrastructure and cost.
* **Why C is incorrect:** DNS caching by ISPs and client devices makes DNS-based weighted routing highly inaccurate for precise canary testing (like 10%). App Engine's internal router handles this flawlessly.
* **Why D is incorrect:** The `app.yaml` file defines the configuration for a *single* version deployment (like runtime, handlers, scaling). It does not govern inter-version traffic splitting logic.

#### Question 8
**Correct Answer:** B

* **Why B is correct:** Cloud Pub/Sub is a global, fully managed real-time messaging service. It decouples senders (publishers) from receivers (subscribers), durably storing message data until it is acknowledged, making it the perfect shock absorber for traffic spikes in asynchronous architectures.
* **Why A is incorrect:** Cloud SQL is a relational database. While you can write custom queueing logic in SQL, it scales poorly under massive write spikes and suffers from database locking issues.
* **Why C is incorrect:** Cloud Endpoints is an API management proxy for securing and monitoring APIs. It is not a durable message queue.
* **Why D is incorrect:** Cloud Dataproc is a managed Hadoop and Spark service for big data analytics, completely unrelated to real-time microservice messaging.

#### Question 9
**Correct Answer:** D

* **Why D is correct:** Resizing a persistent disk is a two-step process. First, you must allocate the larger block size in the Google Cloud infrastructure (via Console/CLI). Second, you must log into the guest operating system and tell the OS to expand its partition and file system into that newly provided raw space.
* **Why A is incorrect:** Persistent disks attached to Compute Engine instances can be resized dynamically while the instance is running, without downtime.
* **Why B is incorrect:** Creating a new disk and manually copying bit-by-bit via `dd` is a massive operational headache and requires application downtime to guarantee data consistency during the copy.
* **Why C is incorrect:** The Linux guest OS will see that the underlying block device is larger, but it will not automatically expand its formatted file system partition. You must execute OS-level commands to use the space.

#### Question 10
**Correct Answer:** B

* **Why B is correct:** Cloud Monitoring Alerting Policies allow you to define conditions based on specific metrics (e.g., "CPU Utilization > 85% for 5 minutes"). When the condition is met, the policy triggers notifications to configured channels, including Email, Slack, SMS, or PagerDuty.
* **Why A is incorrect:** Cloud Logging sinks are used to route log text data to destinations (like BigQuery or Storage) for long-term retention. They do not evaluate numerical performance metrics over time to trigger alerts.
* **Why C is incorrect:** Cloud Trace is an APM (Application Performance Management) tool used to discover latency bottlenecks in microservice architectures, not to alert on hypervisor CPU metrics.
* **Why D is incorrect:** Autohealing health checks determine if an application is responsive (e.g., returning HTTP 200). If it fails, the VM is recreated. It does not send Slack/Email notifications based on granular CPU thresholds.

#### Question 11
**Correct Answer:** B

* **Why B is correct:** Point-in-Time Recovery (PITR) relies on two things: a base automated backup and continuous binary logs (which record every single transaction). To restore to 31 minutes ago, Cloud SQL restores the last daily backup and replays the binary logs exactly up to that specific timestamp.
* **Why A is incorrect:** PITR eliminates the need for manual snapshots at the exact moment of failure. The binary logs cover the gaps between daily backups.
* **Why C is incorrect:** A read replica handles read traffic scaling and high availability. If you drop a table on the primary, that deletion is immediately replicated to the read replica, meaning it will not save you from human error.
* **Why D is incorrect:** PITR is a self-service feature available directly in the Cloud Console or CLI; you do not need Google Support to execute it.

#### Question 12
**Correct Answer:** B

* **Why B is correct:** Identity-Aware Proxy (IAP) establishes a central authorization layer for applications accessed by HTTPS and SSH/TCP. It allows you to verify a user's Google Workspace identity and context before granting access to internal applications, effectively replacing traditional VPNs for application access (Zero Trust model).
* **Why A is incorrect:** Cloud NAT allows private instances to initiate *outbound* connections to the internet. It does not allow *inbound* connections from remote users to an internal web application.
* **Why C is incorrect:** VPC Peering connects two Google Cloud networks together. It does not solve the problem of remote employees on residential home networks.
* **Why D is incorrect:** Cloud CDN is a content delivery network for caching static web assets globally. It is not an identity or secure access gateway.

#### Question 13
**Correct Answer:** C

* **Why C is correct:** Cloud NAT (Network Address Translation) is designed exactly for this scenario. It allows VMs without external IP addresses to access the internet for updates. The NAT gateway translates the private internal IP to a public IP on the way out, and routes the returning data back to the instance, while blocking all unsolicited inbound connections.
* **Why A is incorrect:** Assigning temporary public IPs exposes the VM directly to the internet, creating a massive security vulnerability during the patch window.
* **Why B is incorrect:** An External Load Balancer handles *inbound* traffic from the internet to your VMs. It cannot be used as an outbound forward proxy for VMs to browse the internet.
* **Why D is incorrect:** Egress firewall rules allow traffic to leave the VM, but without a public IP or a NAT gateway to perform address translation, the traffic will be dropped by the internet router because private IPs (RFC 1918) cannot be routed publicly.

#### Question 14
**Correct Answer:** B

* **Why B is correct:** The `Service Account Token Creator` role (`roles/iam.serviceAccountTokenCreator`) allows a user to create short-lived OAuth 2.0 access tokens, OpenID Connect ID tokens, and sign JSON Web Tokens (JWTs) on behalf of a service account. This allows the user to impersonate the service account using the `--impersonate-service-account` flag in `gcloud`.
* **Why A is incorrect:** `Service Account User` allows a user to attach a service account to a resource (like deploying a VM that runs *as* the SA), but it does not allow the user to impersonate the SA locally.
* **Why C is incorrect:** `Service Account Admin` allows users to create, delete, and manage the configuration of Service Accounts, not generate authentication tokens to act as them.
* **Why D is incorrect:** The primitive `editor` role on a project does not inherently grant `iam.serviceAccountTokenCreator` on service accounts.

#### Question 15
**Correct Answer:** A

* **Why A is correct:** Cloud Bigtable is a fully managed, scalable NoSQL wide-column database optimized for extremely high write throughput and low-latency reads. It is the standard Google Cloud architecture choice for massive time-series telemetry, IoT data, and financial tick data.
* **Why B is incorrect:** Relational databases like SQL Server cannot horizontally scale to handle millions of writes per second without extreme complexity and cost.
* **Why C is incorrect:** Firestore is a document database excellent for mobile/web app backends and user profiles, but it is not optimized for the relentless, high-throughput time-series ingestion generated by millions of IoT sensors.
* **Why D is incorrect:** Cloud Spanner is built for global, strongly consistent relational transactions (like inventory or banking). It is significantly more expensive and functionally overkill for simple IoT telemetry writes compared to Bigtable.

#### Question 16
**Correct Answer:** C

* **Why C is correct:** In Kubernetes, creating a Service of type `LoadBalancer` automatically triggers the underlying cloud provider (Google Cloud) to provision an external Network Load Balancer, assign it an external IP address, and route external internet traffic to the pods.
* **Why A is incorrect:** `ClusterIP` is the default service type and only exposes the service on a cluster-internal IP. It is entirely unreachable from the public internet.
* **Why B is incorrect:** `NodePort` opens a specific port on every underlying VM node's IP. While technically accessible externally, it bypasses managed load balancing and is not recommended for production internet exposure.
* **Why D is incorrect:** An `Ingress` object provides HTTP/HTTPS routing and provisions an Application Load Balancer (L7), not a Network Load Balancer (L4).

#### Question 17
**Correct Answer:** C

* **Why C is correct:** Admin Activity audit logs record actions that modify the configuration or metadata of resources (e.g., changing IAM policies, creating VMs). Because these logs are critical for security, Google Cloud enables them by default for all services, and they cannot be disabled by the user.
* **Why A is incorrect:** Data Access logs record actions that read or write user-provided data (e.g., reading a row from BigQuery, downloading a file from Storage). They are very high volume.
* **Why B is incorrect:** Admin Activity logs do not need to be manually enabled.
* **Why D is incorrect:** System Event logs record actions taken by Google systems on your behalf (e.g., live migration of a VM). They do not record user-initiated IAM changes.

#### Question 18
**Correct Answer:** C

* **Why C is correct:** Committed Use Discounts (CUDs) are ideal for predictable, steady-state baseline workloads. By committing to pay for a specific amount of vCPUs and memory for 1 or 3 years, you receive deep discounts (up to 57%) compared to on-demand pricing.
* **Why A is incorrect:** Sustained Use Discounts (SUDs) are automatic discounts applied when you run an instance for a significant portion of a billing month. However, CUDs offer substantially deeper savings for long-term planned baselines.
* **Why B is incorrect:** Preemptible/Spot VMs can be shut down by Google at any time. You cannot use them for a required 24/7 continuous baseline workload.
* **Why D is incorrect:** Flat-rate pricing was a model associated specifically with BigQuery analytics slots, not Compute Engine virtual machines.

#### Question 19
**Correct Answer:** A

* **Why A is correct:** Uniform Bucket-Level Access disables the older, legacy system of individual object Access Control Lists (ACLs). Once enabled, only Google Cloud IAM policies (at the bucket or project level) determine who can access the data, preventing users from accidentally making single files public via an ACL slip-up.
* **Why B is incorrect:** Object Retention Locks prevent data from being deleted or modified for a specific time period (WORM storage). It does not govern who can view the data.
* **Why C is incorrect:** Coldline is a storage class for infrequently accessed data. It has no bearing on security or access control mechanisms.
* **Why D is incorrect:** CMEK encrypts the data at rest using a key you manage. It does not prevent a user from accidentally configuring the bucket ACLs to allow public download of the encrypted data (which the service would transparently decrypt upon request).

#### Question 20
**Correct Answer:** A

* **Why A is correct:** If a VM lacks an external public IP, you cannot SSH directly from the internet. To use the Console's "SSH" button on a private VM, you must configure Identity-Aware Proxy (IAP) TCP forwarding and ensure a firewall rule allows ingress from Google's IAP IP range (`35.235.240.0/20`) on port 22.
* **Why B is incorrect:** Cloud NAT handles *outbound* internet access for private VMs. SSH is an *inbound* connection, which Cloud NAT does not facilitate.
* **Why C is incorrect:** Because OS Login is enabled, Google Cloud IAM automatically manages the SSH keys for you. You do not manually upload keys to instance metadata.
* **Why D is incorrect:** Google Cloud console SSH access routes through Google's control plane. Your physical geographic location relative to the VM's region does not cause the connection to time out.