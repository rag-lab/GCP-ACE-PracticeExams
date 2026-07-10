# ACE_Practice_Exam_18.md

## Google Cloud Associate Cloud Engineer - Practice Exam 2

### Question 1
Your company has just created a new Google Cloud account. Management wants to ensure that they are immediately notified if the monthly spending across all projects exceeds $2,000. What is the Google Cloud best practice for setting this up?

A. Create a custom metric in Cloud Monitoring to track billing and set an alert policy to trigger at $2,000.
    B. Create a budget in the Google Cloud Billing console and set an alert threshold at 100% of the $2,000 budget.
C. Write a Cloud Function that checks the Billing Export in BigQuery daily and sends an email if the cost exceeds $2,000.
D. Set a project quota limit of $2,000 to automatically shut down services when the limit is reached.

### Question 2
You are tasked with designing the resource hierarchy for a large enterprise. They have multiple departments (e.g., HR, Engineering, Finance), and each department has multiple isolated environments (Development, Staging, Production). You want to ensure that IAM policies and organizational constraints can be applied efficiently. Which hierarchy is the most appropriate?

A. Organization > Projects (one per department) > Folders (one per environment)
❌ Error       B. Organization > Folders (one per department) > Projects (one per environment)
    C. Organization > Folders (one per department) > Folders (one per environment) > Projects
D. Organization > Projects (one per environment) > Folders (one per department)

### Question 3
You have been working on your local workstation using the Google Cloud CLI (`gcloud`). You want to deploy a new Compute Engine virtual machine to the `us-west1-b` zone, but you do not want to type the `--zone` flag every time you run a `gcloud compute` command. How can you set the default zone for your active configuration?

    A. `gcloud config set compute/zone us-west1-b`
B. `gcloud compute project-info add-metadata --metadata google-compute-default-zone=us-west1-b`
C. `export GCLOUD_DEFAULT_ZONE=us-west1-b`
D. `gcloud init --zone=us-west1-b`

### Question 4
A new developer has joined your team. They need the ability to view all Compute Engine instances, their configurations, and their current state in the "Production" project. They should not be able to create, delete, or modify instances, nor should they have access to view data in Cloud Storage or BigQuery. Which IAM role should you grant them?

A. `roles/viewer`
B. `roles/compute.networkViewer`
C. `roles/browser`
    D. `roles/compute.viewer`

### Question 5
You are planning a migration of an on-premises web application to Google Cloud. The application will require three Compute Engine e2-standard-4 instances running 24/7, a 500 GB Cloud SQL database, and approximately 1 TB of outbound network traffic per month. You need to estimate the monthly cost of this architecture before getting approval. Which tool should you use?

A. Google Cloud Billing Export
B. Cost Table report in the Billing Console
    C. Google Cloud Pricing Calculator
D. Compute Engine Recommender

### Question 6
Your IoT application ingests thousands of temperature readings per second from sensors deployed globally. The data is time-series in nature, requires sub-millisecond read/write latency, and will eventually grow to several petabytes. You do not need complex SQL joins or transaction support. Which database service is the best fit?

A. Cloud SQL
B. Cloud Spanner
    C. Cloud Bigtable
D. Firestore

### Question 7
You have a Docker container image for a stateless Node.js microservice. The service will experience highly variable traffic, including periods of zero requests overnight. You want to deploy this container with the lowest possible operational overhead and only pay for the exact compute time used during request processing. Which service should you choose?

A. Compute Engine
B. Google Kubernetes Engine (GKE)
C. App Engine Standard
    D. Cloud Run

### Question 8
Your organization has 15 different Google Cloud projects managed by different teams. All of these projects need to securely connect back to your on-premises data center via a single, centralized Cloud Interconnect connection. You want your central network security team to manage the subnets, routes, and firewalls, while allowing the individual teams to create and manage their own VMs in their respective projects. What architecture should you implement?

    A. Create a Shared VPC in a central "Host" project and attach the 15 projects as "Service" projects.
B. Implement VPC Network Peering between all 15 projects in a full-mesh topology.
C. Create a Cloud VPN tunnel from each of the 15 projects directly to the on-premises network.
D. Use Cloud NAT in each project to route traffic back to the on-premises network.

### Question 9
Your company is legally required to keep backup copies of financial records for 7 years. These records are rarely accessed (perhaps once a year during an audit), but when they are needed, they must be accessible within a few hours. Cost minimization is a primary requirement. Which Cloud Storage class should you select?

A. Standard Storage
B. Nearline Storage
C. Coldline Storage
    D. Archive Storage

### Question 10
Your data analytics team needs to run an in-memory database caching application on Compute Engine. The application requires 1.4 TB of RAM and a moderate amount of CPU power. Which machine family should you provision?

A. Compute-optimized (C2)
    B. Memory-optimized (M2)
C. General-purpose (E2)
D. Accelerator-optimized (A2)

### Question 11
You are deploying a mission-critical microservices architecture to Google Kubernetes Engine (GKE). You must ensure that the cluster control plane and the worker nodes are highly available and resilient to the failure of a single Google Cloud zone. How should you create the cluster?

A. Create a zonal cluster and enable the Cluster Autoscaler.
    B. Create a regional cluster.
C. Create a zonal cluster and use a multi-zonal node pool.
❌ Error       D. Deploy two separate zonal clusters and put an External Application Load Balancer in front of them.

### Question 12
You have a large directory of files on your local on-premises server at `/data/backups/`. You need to upload this entire directory structure, including all nested folders and files, to a Cloud Storage bucket named `gs://my-company-backups`. Which command should you use?

A. `gcloud storage cp /data/backups/* gs://my-company-backups/`
    B. `gcloud storage cp --recursive /data/backups/ gs://my-company-backups/`
C. `gcloud storage mv /data/backups/ gs://my-company-backups/`
D. `gcloud storage sync /data/backups/ gs://my-company-backups/`

### Question 13
You are managing infrastructure as code using Terraform. You have made several changes to your `main.tf` file to add a new Cloud SQL instance and update a firewall rule. You want to deploy these changes to your Google Cloud project. Which command will actually provision the resources?

A. `terraform plan`
B. `terraform validate`
    C. `terraform apply`
D. `terraform init`

### Question 14
You manage a stateless application running on a Compute Engine Managed Instance Group (MIG). You need to deploy a new version of the application (a new instance template) to the MIG without causing any downtime for your users. What feature should you use?

A. Start an autohealing process.
    B. Trigger a Rolling Update on the MIG.
C. Delete the MIG and recreate it with the new template.
D. SSH into each instance and update the application manually.

### Question 15
You have finished developing a Python application locally and want to deploy it to the App Engine Standard environment. You have your `app.yaml` and `main.py` files ready in your current directory. Which `gcloud` command deploys the application?

A. `gcloud run deploy`
B. `gcloud app create`
C. `gcloud compute instances deploy`
    D. `gcloud app deploy`

### Question 16
You are configuring a Cloud SQL for PostgreSQL database for a production workload. To meet Service Level Agreement (SLA) requirements, the database must remain available even if an entire Google Cloud zone experiences an outage. Which configuration option must you select during database creation?

A. Enable point-in-time recovery.
B. Create a cross-region read replica.
    C. Enable High Availability (Regional).
D. Increase the automated backup retention period.

### Question 17
You have created a custom Virtual Private Cloud (VPC) network and deployed a Compute Engine instance into it. The instance does not have an external IP address. The instance needs to download software updates directly from standard public internet repositories. What is the most secure and cloud-native way to provide this outbound internet access?

A. Assign an ephemeral external IP address to the instance.
    B. Configure a Cloud NAT gateway for the VPC subnet.
C. Deploy an Identity-Aware Proxy (IAP) connector.
D. Create an egress firewall rule allowing traffic to `0.0.0.0/0` on port 443.

### Question 18
Your architecture involves a front-end web application that accepts user image uploads, and a back-end worker pool that resizes those images. You want to decouple these two systems so that if the back-end workers go down, the front-end can still accept uploads, and the workers can process them later when they recover. Which service should you place between the front-end and back-end?

A. Cloud SQL
B. Cloud Load Balancing
    C. Pub/Sub
D. Cloud Router

### Question 19
Users are complaining that your web application is slow. The application is hosted on a single Compute Engine virtual machine. You want to quickly check the CPU and memory utilization of this VM over the last 12 hours. Which Google Cloud console page should you visit?

A. Cloud Logging -> Logs Explorer
B. Cloud Trace
    C. Compute Engine -> VM instances -> Observability tab (Metrics)
D. Security Command Center

### Question 20
You have a custom Java application running on a Compute Engine VM instance. The application writes its custom debug logs to a local file at `/var/log/myapp.log`. You want to be able to search and analyze these logs centrally in the Google Cloud Console. What must you do?

    A. Install the Ops Agent on the VM and configure it to read `/var/log/myapp.log`.
B. Grant the VM's service account the `roles/logging.logWriter` role.
C. Write a cron job that uses `gcloud logging write` to push the logs every minute.
D. Change the application code to write logs directly to `/dev/stdout`.

### Question 21
You are troubleshooting a microservice running on Google Kubernetes Engine (GKE). A pod named `auth-service-pod` keeps crashing and restarting. You need to view the logs generated by the container *before* it crashed to understand the root cause. Which `kubectl` command should you use?

A. `kubectl describe pod auth-service-pod`
B. `kubectl logs auth-service-pod`
    C. `kubectl logs auth-service-pod --previous`
❌ Error       D. `kubectl exec -it auth-service-pod -- tail -f /var/log/messages`

### Question 22
You recently deployed a new Compute Engine VM instance with an external IP address to act as a web server on port 80. The web server process is running, but when you type the external IP address into your browser, the connection times out. What is the most likely cause of this issue?

A. The VM requires a Cloud NAT gateway to receive inbound traffic.
    B. You have not created an ingress firewall rule allowing TCP port 80 traffic.
C. The project quota for external IP addresses has been exceeded.
D. Identity-Aware Proxy (IAP) is blocking the unauthenticated request.

### Question 23
You have a Cloud Storage bucket used to store temporary batch processing files. These files are no longer needed after 30 days and cost you money to store indefinitely. What is the most automated and cost-effective way to remove these files?

A. Create a Cloud Function that runs daily and deletes files older than 30 days.
B. Use a Cloud Scheduler cron job to run a `gcloud storage rm` script every day.
    C. Configure an Object Lifecycle Management policy on the bucket to delete objects older than 30 days.
D. Manually delete the files from the Cloud Console once a month.

### Question 24
You have a new version (v2) of your App Engine application that you want to test in production. However, you only want 5% of your user traffic to be directed to this new version, while 95% remains on the stable version (v1). Which command should you use?

❌ Error       A. `gcloud app deploy --version=v2 --traffic-split=5`
    B. `gcloud app services set-traffic --splits v1=.95,v2=.05`
C. `gcloud app versions migrate v2 --percent=5`
D. `gcloud run services update --traffic v1=95,v2=5`

### Question 25
You have an application running on a Compute Engine VM. The application needs to read files from a highly restricted Cloud Storage bucket within the same project. Following the principle of least privilege, how should you grant the VM access to the bucket?

    A. Create a Service Account, grant it the `roles/storage.objectViewer` role on the bucket, and attach the Service Account to the VM.
B. Generate a Service Account key, download the JSON file to the VM, and set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.
C. Grant the default Compute Engine service account the `roles/storage.admin` role.
D. Make the Cloud Storage bucket publicly readable so the VM can access it via HTTP.

### Question 26
Your security compliance team has mandated that a specific Cloud Storage bucket containing sensitive Personally Identifiable Information (PII) must never be accidentally exposed to the public, even if an administrator incorrectly applies a public Access Control List (ACL) to an individual object. How can you enforce this?

A. Encrypt the bucket with Customer-Managed Encryption Keys (CMEK).
    B. Enable Uniform Bucket-Level Access and ensure Public Access Prevention is enforced.
C. Remove the `roles/storage.admin` role from all users.
D. Configure VPC Service Controls to restrict API access.

### Question 27
You need to grant a contractor the ability to start and stop Compute Engine instances in a project, but they must not be able to delete the instances, create new ones, or modify any network settings. You review the predefined IAM roles and find that none of them fit this exact requirement perfectly. What should you do?

A. Grant the contractor the `roles/compute.instanceAdmin.v1` role, as it is the closest fit.
B. Grant the contractor the `roles/editor` role but send them an email asking them not to delete anything.
    C. Create a Custom IAM Role containing only the `compute.instances.start` and `compute.instances.stop` permissions, and grant it to the contractor.
D. Add the contractor to a Google Group and restrict the group's quota to 0 instances.

### Question 28
You have a single Virtual Private Cloud (VPC) network. You have a group of "Web" VMs and a group of "Database" VMs. You want to ensure that only the "Web" VMs are allowed to send traffic to the "Database" VMs on TCP port 5432. What is the most efficient way to achieve this using Google Cloud Firewall?

A. Create a firewall rule allowing TCP 5432 and specify the individual IP addresses of the Web VMs in the source filter.
B. Create a separate VPC for the Database VMs and connect them using VPC Peering.
    C. Apply a network tag (e.g., `web`) to the Web VMs, a tag (e.g., `db`) to the Database VMs, and create an ingress firewall rule on the `db` tag allowing traffic from the `web` source tag on TCP 5432.
D. Use Cloud NAT to translate the Web VMs' IPs to a single IP, and allow that single IP in the Database firewall.

### Question 29
A production Compute Engine instance was unexpectedly deleted yesterday. You need to find out exactly which user account initiated the deletion. Where should you look in the Google Cloud Console?

A. Cloud Logging -> Data Access audit logs
    B. Cloud Logging -> Admin Activity audit logs
C. Security Command Center -> Findings
D. Compute Engine -> VM instances -> Deleted Instances tab

### Question 30
Your company has an internal web application deployed on App Engine. The application should only be accessible to your employees who are logged in with their corporate Google Workspace accounts. You do not want to set up a VPN or force users to connect to the corporate network to access it. Which Google Cloud service easily fulfills this requirement?

A. Cloud VPN
    B. Identity-Aware Proxy (IAP)
C. Cloud Armor
D. VPC Service Controls

---
---

## Answer Key and Explanations

### Question 1
**Correct Answer: B**

* **Why B is correct:** The Google Cloud Billing console has a built-in feature called "Budgets & alerts". This allows you to set a budget amount (e.g., $2,000) and specify thresholds (e.g., 50%, 90%, 100%) at which billing administrators will automatically receive email notifications. This is the native, intended way to handle cost alerting.
* **Why A is incorrect:** While you can view billing metrics in Cloud Monitoring, setting up a budget in the Billing console is the direct, standard, and easiest administrative practice.
* **Why C is incorrect:** Writing a custom Cloud Function to query BigQuery for billing alerts is severely over-engineered when the native Budgets feature exists.
* **Why D is incorrect:** Google Cloud does not natively support setting a hard dollar quota that automatically shuts down all services. Quotas are based on resource counts or API requests, not dollars. You can build automation via Pub/Sub to disable billing, but B is the correct answer for *notifying* management.

### Question 2
**Correct Answer: C**

* **Why C is correct:** The standard Google Cloud resource hierarchy flows from Organization -> Folders -> Projects. Using Folders for Departments (e.g., Engineering), and sub-folders for Environments (e.g., Production, Dev) within those departments, allows you to group related Projects effectively. This lets you apply IAM policies and Organization Policies hierarchically (e.g., applying a policy to the Engineering folder affects all its environment folders and projects).
* **Why A is incorrect:** You cannot place Folders inside of Projects. Folders contain Projects.
* **Why B is incorrect:** Having one Project per environment (e.g., one massive "Production" project for the entire company) is an anti-pattern. Projects should be isolated boundaries for specific workloads or teams, not company-wide monoliths.
* **Why D is incorrect:** Again, you cannot place Folders inside of Projects.

### Question 3
**Correct Answer: A**

* **Why A is correct:** The `gcloud config set` command modifies your active gcloud configuration. Setting the `compute/zone` property ensures that all subsequent `gcloud compute` commands will default to that zone if the `--zone` flag is omitted.
* **Why B is incorrect:** This command adds metadata to the project, which can affect where APIs spin up resources in some cases, but it does not change your local CLI's configuration behavior directly.
* **Why C is incorrect:** The correct environment variable for overriding the gcloud zone is `CLOUDSDK_COMPUTE_ZONE`, not `GCLOUD_DEFAULT_ZONE`. However, `gcloud config set` (A) is the preferred, persistent method.
* **Why D is incorrect:** `gcloud init` is used for the initial setup of a configuration (authenticating, picking a project), not typically used just to change a zone on an existing configuration.

### Question 4
**Correct Answer: D**

* **Why D is correct:** The `roles/compute.viewer` predefined role provides exactly what is needed: read-only access to get and list Compute Engine resources. It follows the principle of least privilege by not granting access to other services (like Storage or BigQuery).
* **Why A is incorrect:** `roles/viewer` is a basic (primitive) role that grants read access to almost *all* resources in the entire project, which violates the requirement that they should not see Storage or BigQuery data.
* **Why B is incorrect:** `roles/compute.networkViewer` only grants read access to VPC networking resources (firewalls, subnets, routes), not the VM instances themselves.
* **Why C is incorrect:** `roles/browser` allows a user to browse the resource hierarchy and view IAM policies, but does not grant permission to view inside the project at Compute resources.

### Question 5
**Correct Answer: C**

* **Why C is correct:** The Google Cloud Pricing Calculator is a web-based tool designed specifically to estimate the future monthly costs of Google Cloud services based on user-defined configurations (VM sizes, database storage, network egress) *before* those resources are provisioned.
* **Why A is incorrect:** Billing Export sends actual usage data to BigQuery for retrospective analysis, not for future estimations of unprovisioned resources.
* **Why B is incorrect:** The Cost Table report shows you your current/historical invoice data, not estimates for new architectures.
* **Why D is incorrect:** The Recommender provides optimization advice for *currently running* infrastructure, not estimation for unbuilt architectures.

### Question 6
**Correct Answer: C**

* **Why C is correct:** Cloud Bigtable is a fully managed, scalable NoSQL wide-column database suitable for both real-time access and analytics workloads. It excels at high-throughput, low-latency, heavy-write workloads like IoT time-series data and can scale to petabytes.
* **Why A is incorrect:** Cloud SQL is a relational database. It is not designed to handle thousands of time-series writes per second scaling to petabytes.
* **Why B is incorrect:** Cloud Spanner is a strongly consistent relational database. While it scales well, it is built for massive transactional consistency, and is generally overkill (and more expensive) for simple IoT time-series data where NoSQL (Bigtable) is the standard pattern.
* **Why D is incorrect:** Firestore is a document database optimized for web and mobile client synchronization, not for heavy, high-throughput IoT time-series ingestion.

### Question 7
**Correct Answer: D**

* **Why D is correct:** Cloud Run is a managed serverless compute platform that runs stateless containers. It automatically abstracts away all infrastructure management, scales rapidly to handle traffic spikes, and crucially, scales to zero when there are no requests, meaning you only pay for exact compute milliseconds used.
* **Why A is incorrect:** Compute Engine requires you to provision, patch, and manage the underlying VMs. It does not natively scale to zero (VMs incur costs while running idle).
* **Why B is incorrect:** GKE is a powerful container orchestration platform, but it has significant operational overhead (managing the cluster) and does not scale perfectly to zero (you pay for the control plane and base nodes).
* **Why C is incorrect:** While App Engine Standard is serverless, it runs specific language runtimes, not arbitrary custom Docker containers (that requires App Engine Flexible, which doesn't scale to zero). Cloud Run is the native choice for stateless containers.

### Question 8
**Correct Answer: A**

* **Why A is correct:** Shared VPC is designed precisely for this scenario. It allows an organization to connect resources from multiple projects (Service Projects) to a common Virtual Private Cloud (VPC) network in a central project (Host Project). The central networking team manages the Host project (subnets, firewalls, routing to on-prem), while developers manage their compute instances in their respective Service projects.
* **Why B is incorrect:** A full-mesh VPC Peering setup across 15 projects is highly complex to manage, limits centralized firewall control, and does not natively solve the single centralized connection to on-premises easily.
* **Why C is incorrect:** Creating 15 separate VPN tunnels is inefficient, expensive, and decentralizes network management, violating the central security team requirement.
* **Why D is incorrect:** Cloud NAT provides outbound internet access. It does not provide secure, private routing back to an on-premises data center.

### Question 9
**Correct Answer: D**

* **Why D is correct:** Archive Storage has the lowest storage cost and is specifically designed for data accessed less than once a year (like long-term compliance backups). It still offers millisecond/hour latency when access is actually needed, unlike traditional off-site tape backups.
* **Why A is incorrect:** Standard Storage is for frequently accessed ("hot") data and has the highest monthly storage cost.
* **Why B is incorrect:** Nearline is for data accessed roughly once a month.
* **Why C is incorrect:** Coldline is for data accessed roughly once a quarter. Archive is the most cost-effective for yearly access.

### Question 10
**Correct Answer: B**

* **Why B is correct:** The Memory-optimized (M2/M3) machine family is specifically built for large in-memory databases (like SAP HANA) and in-memory analytics workloads. They offer the highest memory-to-core ratios (up to 12 TB of RAM).
* **Why A is incorrect:** Compute-optimized (C2) instances offer high per-core performance for compute-bound workloads (gaming, HPC), not memory-bound ones.
* **Why C is incorrect:** General-purpose (E2/N2) instances provide a balance of compute and memory, suitable for web servers and standard databases, but do not scale to 1.4 TB of RAM efficiently.
* **Why D is incorrect:** Accelerator-optimized (A2) instances are attached to GPUs for machine learning and massively parallel compute tasks.

### Question 11
**Correct Answer: B**

* **Why B is correct:** A regional GKE cluster replicates the Kubernetes control plane (master nodes) across multiple zones within a region, and by default, spreads the worker nodes across those zones as well. If one zone fails, the cluster remains fully operational.
* **Why A is incorrect:** A zonal cluster only has a single control plane in one specific zone. If that zone goes down, you lose the ability to manage the cluster.
* **Why C is incorrect:** While multi-zonal node pools spread the *worker nodes* across zones, the *control plane* remains in a single zone. It is not highly available.
* **Why D is incorrect:** Running two separate clusters and manually balancing between them is an operational nightmare and completely unnecessary when Regional Clusters natively solve the problem.

### Question 12
**Correct Answer: B**

* **Why B is correct:** Using the `gcloud storage cp` (or `gsutil cp`) command, the `--recursive` (or `-r`) flag is required to copy an entire directory tree, including all subdirectories and their contents, to a Cloud Storage bucket.
* **Why A is incorrect:** The `*` wildcard might copy the files in the top level of the directory, but it will not recursively copy nested folders.
* **Why C is incorrect:** `mv` stands for move. This would delete the files from the local on-premises server after uploading, which is generally not desired for creating a backup.
* **Why D is incorrect:** While `rsync` could work, `sync` is not a valid subcommand for `gcloud storage` or `gsutil`. (The command is `rsync`, not `sync`).

### Question 13
**Correct Answer: C**

* **Why C is correct:** `terraform apply` executes the actions proposed in the Terraform plan. This is the command that reaches out to the Google Cloud APIs and provisions, updates, or deletes the actual infrastructure.
* **Why A is incorrect:** `terraform plan` only performs a dry run, showing you what *will* happen without actually doing it.
* **Why B is incorrect:** `terraform validate` checks the syntax of the `.tf` files.
* **Why D is incorrect:** `terraform init` initializes the working directory, downloading necessary provider plugins, but does not deploy resources.

### Question 14
**Correct Answer: B**

* **Why B is correct:** A Rolling Update (managed via the MIG updater) allows you to update the instances in a MIG to a new instance template gradually. You can control the speed and surge capacity, ensuring that a certain percentage of instances are always online serving traffic, resulting in zero downtime.
* **Why A is incorrect:** Autohealing checks for unhealthy instances and recreates them based on the *existing* template; it does not deploy a new template.
* **Why C is incorrect:** Deleting and recreating the MIG will cause total downtime for the application.
* **Why D is incorrect:** Manually SSHing into managed instances is a severe anti-pattern. MIG instances are meant to be immutable. Autohealing or autoscaling would eventually overwrite your manual changes anyway.

### Question 15
**Correct Answer: D**

* **Why D is correct:** `gcloud app deploy` is the standard command used to deploy code, configuration (`app.yaml`), and associated files to App Engine.
* **Why A is incorrect:** `gcloud run deploy` is for deploying containerized applications to Cloud Run, not App Engine.
* **Why B is incorrect:** `gcloud app create` initializes an App Engine application in a Google Cloud project (done only once per project), it does not deploy your code.
* **Why C is incorrect:** There is no `gcloud compute instances deploy` command.

### Question 16
**Correct Answer: C**

* **Why C is correct:** Configuring High Availability (Regional) for Cloud SQL automatically provisions a primary database instance in one zone and a standby instance in another zone within the same region. It uses synchronous replication. If the primary zone fails, Cloud SQL automatically fails over to the standby instance.
* **Why A is incorrect:** Point-in-time recovery is used to recover data from accidental deletion or corruption by restoring a backup, it does not provide instant architectural failover for zone outages.
* **Why B is incorrect:** Cross-region read replicas are used for disaster recovery (DR) across entirely different geographic regions or to scale read traffic. They require manual promotion in the event of a failure and are not the standard mechanism for automated, localized HA.
* **Why D is incorrect:** Backups protect data, but do not keep the database "available" (online serving traffic) during an outage.

### Question 17
**Correct Answer: B**

* **Why B is correct:** Cloud NAT (Network Address Translation) is a fully managed service that allows instances without external IP addresses (internal VMs) to securely access the public internet. The responses come back to the VM, but the NAT gateway drops any unsolicited inbound traffic from the internet.
* **Why A is incorrect:** Assigning an external IP address violates the premise of keeping the instance internal, exposing it directly to the internet which is a security risk.
* **Why C is incorrect:** IAP provides secure *inbound* access to your instances (e.g., SSH without external IPs). It does not provide outbound internet access for the instance itself to download updates.
* **Why D is incorrect:** Egress firewall rules allow traffic to leave the VPC, but without a public IP (via NAT or direct assignment), internet routers cannot route the packets or send responses back.

### Question 18
**Correct Answer: C**

* **Why C is correct:** Cloud Pub/Sub is a fully managed, highly available messaging service. The front-end acts as a Publisher, sending messages (events containing the image metadata) to a Topic. The back-end workers act as Subscribers, pulling messages from a Subscription. This asynchronous pattern perfectly decouples the systems and buffers requests if the workers go down.
* **Why A is incorrect:** While a database *can* act as a queue, it is an anti-pattern. Databases are not optimized for message queuing, polling, and acknowledgement workflows like Pub/Sub is.
* **Why B is incorrect:** Load Balancing distributes synchronous network traffic; it does not queue or store messages if the backend is down. If the workers are down, the load balancer will simply return a 502 Bad Gateway to the frontend.
* **Why D is incorrect:** Cloud Router is used for dynamic network routing (BGP) between VPCs and on-prem networks, unrelated to application decoupling.

### Question 19
**Correct Answer: C**

* **Why C is correct:** The most direct way to view infrastructure metrics like CPU, Memory, Disk, and Network utilization for a specific VM is by navigating to the Compute Engine page, selecting the VM instance, and viewing the Observability/Monitoring tab. (Metrics are collected by Cloud Monitoring under the hood).
* **Why A is incorrect:** Cloud Logging shows text-based log entries (events, errors), not continuous time-series performance graphs like CPU utilization.
* **Why B is incorrect:** Cloud Trace is used for distributed tracing—finding latency bottlenecks in application code/API calls, not raw VM infrastructure metrics.
* **Why D is incorrect:** Security Command Center identifies security vulnerabilities and misconfigurations, not performance metrics.

### Question 20
**Correct Answer: A**

* **Why A is correct:** To ingest custom application logs from a non-standard file location (like `/var/log/myapp.log`) on a VM into Cloud Logging, you must install the Ops Agent on the VM and configure its `config.yaml` file to tail that specific file path.
* **Why B is incorrect:** While the VM's service account *does* need this role to write logs, granting the role alone does not magically teach Google Cloud how to find and read your custom text file.
* **Why C is incorrect:** Polling a file with a bash cron job every minute is inefficient, misses logs that roll over quickly, and is not the standard way to ingest logs. The Ops Agent tails the file continuously.
* **Why D is incorrect:** Writing to standard output (`/dev/stdout`) works automatically for containerized environments (like GKE or Cloud Run) because their runtimes automatically capture stdout. Standard Compute Engine VMs do not natively capture arbitrary process stdout to Cloud Logging without an agent.

### Question 21
**Correct Answer: C**

* **Why C is correct:** In Kubernetes, when a container crashes and restarts, `kubectl logs <pod-name>` will only show you the logs of the *new, currently running* container. To see the logs of the container that failed (which is essential for finding the crash cause), you append the `--previous` flag.
* **Why A is incorrect:** `kubectl describe` shows pod events and state transitions (e.g., "OOMKilled" or "CrashLoopBackOff"), but it does not output the application's actual standard out/error logs.
* **Why B is incorrect:** This command only shows logs for the current container incarnation. If it just restarted, it might be empty.
* **Why D is incorrect:** `kubectl exec` runs a command inside the *current* running container. If the container keeps crashing, you won't be able to stay in it. Furthermore, it doesn't give you the logs of the dead container.

### Question 22
**Correct Answer: B**

* **Why B is correct:** By default, Google Cloud VPCs have an implied "deny all" ingress firewall rule. Even if your VM has an external IP and the web server is running, traffic from the internet cannot reach the VM unless you explicitly create an ingress firewall rule allowing traffic on TCP port 80.
* **Why A is incorrect:** Cloud NAT is used for *outbound* traffic from internal IPs. Since the VM has an external IP and expects *inbound* requests, NAT is not applicable.
* **Why C is incorrect:** If the quota was exceeded, you wouldn't have been able to assign the external IP address to the VM during creation.
* **Why D is incorrect:** IAP does not block standard external HTTP traffic unless you specifically put an Application Load Balancer in front of the VM and configure IAP on the backend service.

### Question 23
**Correct Answer: C**

* **Why C is correct:** Cloud Storage Object Lifecycle Management allows you to define declarative rules on a bucket (e.g., "Delete objects where Age > 30 days"). Google Cloud evaluates and executes this automatically in the background with zero compute cost or operational overhead.
* **Why A is incorrect:** Running a custom Cloud Function requires writing code, paying for compute time, and managing the function's deployment, which is unnecessary when Lifecycle Management is native.
* **Why B is incorrect:** A cron job running a script on a VM or Cloud Run introduces operational complexity and is an anti-pattern for a feature built natively into Cloud Storage.
* **Why D is incorrect:** Manual deletion is not automated and is prone to human error or neglect.

### Question 24
**Correct Answer: B**

* **Why B is correct:** App Engine allows you to split traffic between multiple versions of an application. The `gcloud app services set-traffic` command with the `--splits` flag explicitly defines the percentage of traffic that goes to each specified version, making it perfect for A/B or canary testing.
* **Why A is incorrect:** The `gcloud app deploy` command does not natively support complex fractional traffic splitting flags during the deploy step; you deploy the version first (often with `--no-promote`), and then use `set-traffic`.
* **Why C is incorrect:** `migrate` is used to gracefully move 100% of traffic from one version to another.
* **Why D is incorrect:** `gcloud run` commands are for Cloud Run, not App Engine.

### Question 25
**Correct Answer: A**

* **Why A is correct:** The fundamental best practice for granting workloads access to Google Cloud services is to create a dedicated, custom Service Account, grant that account the exact minimum IAM role required (`roles/storage.objectViewer` for reading), and attach it to the Compute Engine instance. The application then uses Application Default Credentials (ADC) via the metadata server seamlessly.
* **Why B is incorrect:** Downloading and storing JSON service account keys on a VM is a major security risk (they can be leaked or stolen) and creates an administrative burden for key rotation. ADC (Option A) handles key rotation automatically in the background.
* **Why C is incorrect:** The default Compute Engine service account has the broad Editor role on the entire project by default. Granting it further Admin roles violates the principle of least privilege.
* **Why D is incorrect:** Making a highly restricted bucket public so a local VM can read it is a catastrophic security violation.

### Question 26
**Correct Answer: B**

* **Why B is correct:** Uniform Bucket-Level Access disables all individual object ACLs and forces the bucket to rely strictly on IAM policies. Public Access Prevention is an organizational constraint (or bucket-level setting) that ensures that even if an IAM policy tries to grant access to `allUsers` or `allAuthenticatedUsers`, it will be blocked and the bucket will remain private.
* **Why A is incorrect:** Encryption (CMEK) protects data at rest from Google's physical disks. If the bucket is made public via IAM/ACL, anyone on the internet can still download the files (Google transparently decrypts it for authorized/public requests).
* **Why C is incorrect:** Removing the admin role mitigates risk, but a project Owner or Editor could still make a mistake. Public Access Prevention acts as a hard guardrail.
* **Why D is incorrect:** While VPC Service Controls adds a strong perimeter, it is highly complex. The direct and specific solution for "preventing public exposure of a bucket" is Public Access Prevention combined with Uniform Bucket-Level Access.

### Question 27
**Correct Answer: C**

* **Why C is correct:** When predefined IAM roles do not meet the exact principle of least privilege requirements (they have too many permissions, or too few), the correct action is to create a Custom IAM Role. You can select the precise API permissions required (`compute.instances.start` and `compute.instances.stop`) and bind that role to the contractor.
* **Why A is incorrect:** `instanceAdmin.v1` includes permissions to create, delete, and modify instances and attached disks, giving the contractor far too much power.
* **Why B is incorrect:** Relying on verbal/written agreements for security boundaries rather than technical IAM enforcement is a critical security failure.
* **Why D is incorrect:** Quotas are for cost and capacity management, not security/access control. If quota is 0, they couldn't even start existing instances.

### Question 28
**Correct Answer: C**

* **Why C is correct:** Google Cloud VPC Firewalls rely heavily on Network Tags. By assigning a tag like `web` to the front-end instances and `db` to the backend instances, you can create a single, clean ingress firewall rule on the `db` target tag that explicitly allows TCP 5432 traffic originating from the `web` source tag. This rule scales automatically as VMs are added or removed.
* **Why A is incorrect:** Specifying individual IP addresses is rigid, hard to maintain, and breaks in cloud environments where IP addresses are often ephemeral or scale up/down automatically.
* **Why B is incorrect:** Putting instances in separate VPCs just for port isolation is unnecessary and introduces VPC Peering complexity and costs.
* **Why D is incorrect:** Cloud NAT provides outbound internet access. It is not used for internal VPC traffic management or firewall bypassing.

### Question 29
**Correct Answer: B**

* **Why B is correct:** Admin Activity audit logs record all API calls or administrative actions that modify the configuration or metadata of a resource. Deleting a VM instance is a modifying action, so it is recorded in the Admin Activity audit logs, including the identity (email) of the user who issued the delete API call.
* **Why A is incorrect:** Data Access audit logs record API calls that read the configuration/metadata or read/write user-provided data (e.g., querying a BigQuery table). Deleting a resource falls under Admin Activity.
* **Why C is incorrect:** Security Command Center alerts on misconfigurations and vulnerabilities, it doesn't log routine administrative actions like deleting a VM (unless it triggers a specific custom threat rule).
* **Why D is incorrect:** There is no "Deleted Instances tab" in the Compute Engine UI. Once deleted, they are gone from the dashboard.

### Question 30
**Correct Answer: B**

* **Why B is correct:** Identity-Aware Proxy (IAP) allows you to establish a central authorization layer for applications accessed by HTTPS. You can wrap your App Engine app with IAP and configure an IAM policy stating that only members of your corporate Google Workspace domain can access it. Users just authenticate via the standard Google login screen; no VPN is needed.
* **Why A is incorrect:** The prompt specifically requested not to use a VPN.
* **Why C is incorrect:** Cloud Armor is a Web Application Firewall (WAF) designed to protect against DDoS attacks, SQL injection, and cross-site scripting. It does not handle user identity authentication.
* **Why D is incorrect:** VPC Service Controls creates a security perimeter to prevent data exfiltration between Google Cloud services, it does not provide an end-user web authentication portal for web apps.