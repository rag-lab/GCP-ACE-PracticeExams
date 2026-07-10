# ACE_Practice_Exam_17.md

## Google Cloud Associate Cloud Engineer - Practice Exam 1

### Question 1
You have just joined a new organization and need to initialize the Google Cloud CLI (`gcloud`) on your local workstation. You will be working across three different Google Cloud projects and need an efficient way to switch between them. What should you do?

A. Run `gcloud init` every time you need to switch to a different project.
B. Create a separate virtual machine for each project and install the Google Cloud CLI on each one.
    C. Use `gcloud config configurations create` to create a separate configuration for each project, and use `gcloud config configurations activate` to switch between them.
D. Set the `GOOGLE_CLOUD_PROJECT` environment variable in your `.bashrc` file and edit it manually whenever you need to switch projects.

### Question 2
Your company is planning a massive data migration to Google Cloud. The dataset is currently 150 TB and resides in an on-premises data center with a slow 50 Mbps internet connection. You need to move this data to Cloud Storage as quickly as possible. Which migration method should you choose?

A. Write a script using the `gsutil rsync` command to upload the data directly to Cloud Storage.
    B. Order a Transfer Appliance, load the data locally, and ship it back to Google.
C. Setup Cloud VPN and use Storage Transfer Service to transfer the data.
D. Compress the data into a single ZIP file and upload it using the Google Cloud Console.

### Question 3
Your development team requires a managed compute platform to run stateless, containerized web applications. The applications experience unpredictable traffic, occasionally scaling down to zero requests for hours, and spiking to thousands of requests per second during marketing campaigns. The team wants to minimize operational overhead and only pay when the code is actively executing. Which service is the most appropriate choice?

A. Google Kubernetes Engine (GKE) Autopilot
B. Compute Engine with a Managed Instance Group
    C. Cloud Run
D. App Engine Flexible Environment

### Question 4
You have a set of legacy virtual machines (VMs) running on Compute Engine that do not have external IP addresses. However, these VMs need to download security patches from external, third-party package repositories on the internet. How can you provide outbound internet access to these VMs securely?

A. Assign a static external IP address to each VM, download the patches, and then release the IP address.
    B. Configure a Cloud NAT gateway and a Cloud Router in the VPC network where the VMs reside.
C. Create a firewall rule with a priority of 1000 to allow all egress traffic on port 443.
D. Set up Identity-Aware Proxy (IAP) to proxy outbound requests to the internet.

### Question 5
You are deploying a new internal web application to a Compute Engine virtual machine. The VM belongs to a custom VPC network. When you attempt to connect to the web application from your local machine via HTTP (port 80) using the VM's external IP address, the connection times out. What is the most likely cause of this issue?

    A. The VPC network does not have an ingress firewall rule allowing TCP port 80 traffic from your IP address.
B. You need to configure an Internal HTTP(S) Load Balancer to route the traffic.
C. Identity-Aware Proxy (IAP) is blocking the connection.
D. The virtual machine has not been granted the `roles/compute.networkUser` IAM role.

### Question 6
Your data science team runs highly parallelized, fault-tolerant batch processing jobs that take between 10 to 30 minutes to complete. They want to execute these jobs on Compute Engine but are strictly mandated to minimize costs. Which VM provisioning model should they use?

A. E2 micro machine types
B. Committed use discounts
C. Shielded VMs
    D. Spot VMs

### Question 7
You want to deploy a new version of an application to the App Engine Standard environment. You want to test the new version in production, but you do not want any user traffic to be routed to it until you have manually verified that it works correctly. Which `gcloud` command should you run?

A. `gcloud app deploy --version=v2 --stop-previous-version`
    B. `gcloud app deploy --no-promote`
C. `gcloud app deploy --traffic-split=0`
D. `gcloud app deploy --no-route`

### Question 8
You are the billing administrator for a Google Cloud project. You want to receive an email notification when the monthly spending exceeds $500, and another when it exceeds $1,000. What is the most efficient way to achieve this?

A. Write a Cloud Function that queries the Billing Export dataset in BigQuery every hour and sends an email via SendGrid.
    B. Set up a billing budget in the Google Cloud Console with alert thresholds set at $500 and $1000.
C. Create a Cloud Monitoring alert policy based on the `billing/estimated_charges` metric.
D. Go to the Quotas page and set a hard cap limit of $1000 for the project.

### Question 9
Your company requires a globally distributed, highly available, and strongly consistent relational database to handle transactional data for a financial application. The database will need to store terabytes of data and scale horizontally to meet growing demand. Which Google Cloud service should you choose?

A. Cloud SQL for PostgreSQL
B. Cloud Bigtable
    C. Cloud Spanner
D. Firestore

### Question 10
You need to grant an external auditor the ability to view the configurations and metadata of all resources within a specific Google Cloud project. The auditor should not be able to read any data stored within the resources (such as object contents in Cloud Storage or rows in BigQuery) or modify any configurations. Which predefined IAM role is the best fit?

    A. `roles/viewer`
B. `roles/browser`
C. `roles/editor`
❌ Error     D. `roles/iam.securityReviewer`

### Question 11
You have a containerized application running on a Compute Engine virtual machine. You want to automate the deployment of this specific container image to the VM upon creation using the `gcloud` command-line tool. Which command should you use?

❌ Error     A. `gcloud compute instances create my-vm --container-image=gcr.io/my-project/my-image:latest`
    . `gcloud compute instances create-with-container my-vm --container-image=gcr.io/my-project/my-image:latest`
C. `gcloud compute instances start my-vm --docker-image=gcr.io/my-project/my-image:latest`
D. `gcloud compute instances create my-vm --metadata=docker-image=gcr.io/my-project/my-image:latest`

### Question 12
Your compliance department mandates that all administrative actions (such as deleting a VM or modifying IAM policies) must be logged and stored in a central Cloud Storage bucket for 5 years. How should you implement this requirement?

A. Enable Data Access audit logs in the Cloud Console and set a lifecycle policy on the default Cloud Logging bucket.
    B. Create a Cloud Logging sink that filters for Admin Activity audit logs and sets the destination to the central Cloud Storage bucket.
C. Write a bash script on a Compute Engine instance that runs a `gcloud logging read` command every night and copies the output to the Cloud Storage bucket.
D. Set up a Pub/Sub topic to receive all logs and trigger a Cloud Function that writes them to the Cloud Storage bucket.

### Question 13
You are managing a Google Kubernetes Engine (GKE) cluster. Your workload consists of pods that handle varying amounts of CPU-intensive tasks. During peak hours, the existing pods utilize 100% of their CPU limits, causing severe latency. You need to configure the cluster to automatically add more identical pods to handle the load when the average CPU utilization exceeds 80%. Which feature should you configure?

❌ Error     A. Cluster Autoscaler
B. Vertical Pod Autoscaler (VPA)
    C. Horizontal Pod Autoscaler (HPA)
D. Node Auto-provisioning

### Question 14
You need to connect an on-premises network to your Google Cloud Virtual Private Cloud (VPC) network. The connection requires an encrypted tunnel over the public internet, and you want to ensure dynamic routing is supported so that new on-premises subnets are automatically learned by Google Cloud. What should you implement?

A. Cloud Interconnect (Dedicated)
    B. HA VPN with Cloud Router
C. Classic VPN with static routing
D. VPC Network Peering

### Question 15
You are planning the deployment of a new web application that will serve users globally. The application will run on Compute Engine managed instance groups deployed in multiple regions (us-central1, europe-west1, and asia-east1). You need a single global IP address to distribute user traffic to the region closest to them, while also terminating SSL/TLS certificates. Which Load Balancing option should you choose?

    A. Global external Application Load Balancer
B. External proxy Network Load Balancer
C. Internal Application Load Balancer
D. External passthrough Network Load Balancer

### Question 16
You accidentally deleted an important file named `financial_report.csv` from a Cloud Storage bucket two days ago. Object Versioning was enabled on the bucket prior to the deletion. How can you recover the deleted file?

A. Contact Google Cloud Support within 7 days to request an emergency data restoration.
    B. Use the Google Cloud Console to view the object history, locate the noncurrent version of the file, and restore it.
C. Use the `gcloud storage rm --undelete` command.
D. It is impossible to recover the file once it is deleted.

### Question 17
You are creating a new Google Cloud project using the Cloud Console. As part of your organization's security posture, you must ensure that users cannot create external IP addresses for any new Compute Engine instances within this project. How can you enforce this requirement?

A. Remove the `roles/compute.networkAdmin` role from all users.
 ❌ Error    B. Create an ingress firewall rule that blocks port 0-65535 on the VPC network.
    C. Configure an Organization Policy with the `compute.vmExternalIpAccess` constraint set to deny.
D. Disable the Compute Engine API in the project.

### Question 18
You need to deploy a managed instance group (MIG) that automatically scales based on custom metrics published to Cloud Monitoring by your application. Which combination of steps is required to achieve this?

A. Create a MIG, configure autohealing, and set the scaling policy to target the custom metric.
    B. Create an instance template, create a MIG, and configure autoscaling based on the custom Cloud Monitoring metric.
C. Create an instance template, create a MIG, and write a Cloud Function that scales the group using the Compute Engine API.
D. Create an unmanaged instance group and configure a Cloud Monitoring alert to trigger a script when the metric spikes.

### Question 19
Your team is building a data pipeline. Files are uploaded continuously to a Cloud Storage bucket. Each time a file is uploaded, a message needs to be placed into a messaging queue so that a cluster of worker VMs can process the file asynchronously. Which Google Cloud service combination should you use to implement this?

    A. Configure Cloud Storage to send Pub/Sub notifications to a Pub/Sub topic.
B. Use a Cloud Scheduler cron job to pull logs from Cloud Logging and send them to Cloud Storage.
C. Configure Cloud Storage object lifecycle rules to trigger a Cloud Run function.
D. Write a Cloud Function that periodically scans the bucket and writes directly to a Cloud SQL database.

### Question 20
You want to SSH into a Compute Engine VM instance that only has an internal IP address. You do not have a VPN or Cloud Interconnect configured. You want to use the Google Cloud Console to securely connect to the instance through your web browser without provisioning a bastion host. Which service enables this?

A. Cloud NAT
    B. Identity-Aware Proxy (IAP) TCP forwarding
C. VPC Service Controls
D. Cloud Endpoints

### Question 21
You are setting up a Cloud Storage bucket to host a static website. You have uploaded your `index.html` and `style.css` files. What must you do to ensure that anyone on the internet can view your website?

    A. Grant the `roles/storage.objectViewer` role to `allUsers` on the bucket.
B. Enable Uniform Bucket-Level Access and grant the `roles/viewer` role to `allAuthenticatedUsers`.
C. Create an App Engine application to serve the static files from the bucket.
D. Set the bucket's default storage class to Standard.

### Question 22
A developer has left your company. You need to immediately revoke their access to your Google Cloud environment. What is the Google Cloud best practice for managing user access to prevent this administrative overhead in the future?

A. Share a single generic Google Account credentials among all developers.
B. Manage individual user permissions directly via IAM policies on every resource.
    C. Organize users into Google Groups and grant IAM roles to the groups rather than individual users.
D. Require users to request access every time they log into the Cloud Console.

### Question 23
You are writing a script to deploy infrastructure using Terraform. You have written your `main.tf` configuration file and have already run `terraform init`. You want to see what resources Terraform will create, modify, or destroy without actually applying the changes to your Google Cloud environment. Which command should you use?

A. `terraform apply --dry-run`
    B. `terraform plan`
C. `terraform preview`
D. `terraform validate`

### Question 24
Your application generates millions of log entries per day, storing them in Cloud Logging. To comply with local regulations, you must keep all application logs for exactly 3 years (1095 days). After 3 years, the logs must be automatically deleted. What is the most cost-effective way to meet this requirement?

    A. Create a log sink to a Cloud Storage bucket and configure an Object Lifecycle Management policy to delete objects older than 1095 days.
B. Configure the default `_Default` log bucket retention period to 1095 days.
C. Create a log sink to a BigQuery dataset and set the table expiration time to 1095 days.
D. Write a custom script that deletes logs from Cloud Logging via the API when they reach 1095 days old.

### Question 25
You are deploying a Node.js application to App Engine. Your `app.yaml` file specifies `env: standard`. The application requires a connection to a Cloud SQL database within the same project. How should you handle authenticating the App Engine service to Cloud SQL?

A. Generate a service account JSON key, bundle it with the source code, and deploy it.
B. Open the Cloud SQL firewall to allow connections from `0.0.0.0/0`.
    C. Grant the default App Engine service account the `roles/cloudsql.client` IAM role.
D. Hardcode the database username and password in the `app.yaml` file.

### Question 26
Your team uses a custom VPC network with two subnets: Subnet-A in `us-central1` and Subnet-B in `europe-west1`. You launch a virtual machine in Subnet-A and another in Subnet-B. Both VMs only have internal IP addresses. By default, can these two VMs communicate with each other using their internal IP addresses?

A. No, VMs in different regions cannot communicate via internal IP addresses; they require external IP addresses.
B. No, you must configure a Cloud VPN between the two subnets for internal communication.
    C. Yes, VPCs are global resources and subnets can route to each other across regions by default, provided firewall rules allow the traffic.
D. Yes, but only if you configure VPC Network Peering between the two subnets.

### Question 27
You are trying to authenticate to a Google Kubernetes Engine (GKE) cluster from your local terminal to manage Kubernetes resources using `kubectl`. You have already installed the Google Cloud CLI and `kubectl`. Which command should you execute to configure your local `kubeconfig` file with the cluster credentials?

A. `gcloud config set container/cluster [CLUSTER_NAME]`
B. `kubectl config use-context [CLUSTER_NAME]`
    C. `gcloud container clusters get-credentials [CLUSTER_NAME] --region [REGION]`
D. `gcloud auth login --cluster [CLUSTER_NAME]`

### Question 28
You are architecting an application that reads large media files from Cloud Storage, processes them on Compute Engine VMs, and then deletes the files. The VMs need permission to perform these actions on the specific bucket. What is the most secure way to grant the VMs these permissions?

    A. Create a Service Account, grant it the `roles/storage.objectAdmin` role, and attach this Service Account to the Compute Engine VMs.
B. Create an Access Control List (ACL) on the bucket granting the VMs' IP addresses full control.
C. Generate an OAuth 2.0 client ID and hardcode it into the processing application.
D. Grant the `roles/storage.admin` role to the default Compute Engine service account.

### Question 29
You have a Cloud Storage bucket containing thousands of historical images. You want to implement a policy where any image that is older than 365 days is automatically moved to the Archive storage class to reduce costs. What feature should you use?

A. Cloud Storage Transfer Service
    B. Object Lifecycle Management
C. Cloud Functions triggered by Cloud Storage
D. Cloud Storage Versioning

### Question 30
Your company manages two separate Google Cloud projects: Project A (Development) and Project B (Production). A developer needs to view the configuration of a Compute Engine instance in Project B to debug an issue. The developer's user account currently only has permissions in Project A. How can you grant them the necessary access to Project B following the principle of least privilege?

A. Ask the developer to switch their `gcloud` configuration to Project B; they will automatically inherit read access.
B. Grant the developer the `roles/compute.viewer` role at the organization level.
    C. Grant the developer the `roles/compute.viewer` role specifically in Project B.
D. Create a service account in Project B, grant it the `roles/editor` role, and give the developer the keys.

---
---

## Answer Key and Explanations

### Question 1
**Correct Answer: C**

* **Why C is correct:** The `gcloud config configurations` feature is specifically designed to manage multiple environments or projects. You can create different configurations (which store properties like project ID, account, and default region) and quickly switch between them using the `activate` command.
* **Why A is incorrect:** Running `gcloud init` every time is a tedious, interactive process meant for initial setup, not for rapidly switching contexts.
* **Why B is incorrect:** Creating separate VMs for CLI operations is an unnecessary administrative burden and incurs compute costs.
* **Why D is incorrect:** While setting an environment variable overrides the active configuration, manually editing `.bashrc` is less efficient and prone to error compared to using built-in configuration management.

### Question 2
**Correct Answer: B**

* **Why B is correct:** For massive datasets (like 150 TB) over a slow internet connection (50 Mbps), an online transfer would take months or years. Transfer Appliance is a hardware device shipped to your location, allowing you to load data locally at high speeds and ship it to Google to be uploaded to Cloud Storage offline.
* **Why A is incorrect:** `gsutil rsync` over a 50 Mbps link for 150 TB is mathematically unfeasible and would take far too long.
* **Why C is incorrect:** Storage Transfer Service is excellent for cloud-to-cloud or fast online on-prem transfers, but the bottleneck here is the 50 Mbps internet connection, which VPN will not bypass.
* **Why D is incorrect:** The Google Cloud Console cannot handle a single 150 TB ZIP file upload, and compressing it does not solve the massive bandwidth limitation.

### Question 3
**Correct Answer: C**

* **Why C is correct:** Cloud Run is a fully managed serverless platform for containerized applications. It automatically scales out based on traffic and scales down to zero, meaning you only pay during the exact moments your code is executing. It perfectly matches the requirement for stateless containers with unpredictable traffic.
* **Why A is incorrect:** While GKE Autopilot manages node infrastructure, it is generally intended for complex Kubernetes workloads and does not scale entirely to zero (you pay for base cluster resources).
* **Why B is incorrect:** Compute Engine MIGs require you to define instance templates, manage OS updates, and they cannot scale seamlessly to zero without custom, complex engineering.
* **Why D is incorrect:** App Engine Flexible runs containers but does not scale down to zero; a minimum of one instance must always be running.

### Question 4
**Correct Answer: B**

* **Why B is correct:** Cloud NAT (Network Address Translation) is the Google Cloud managed service that allows internal-only VMs to securely access the internet for updates and patches without exposing them to inbound internet traffic. It works in conjunction with a Cloud Router.
* **Why A is incorrect:** Assigning external IPs directly exposes the VMs to the public internet, violating the premise of keeping them internal-only for security reasons.
* **Why C is incorrect:** Egress firewall rules allow traffic to leave the VPC, but without an external IP or NAT, the traffic cannot route over the internet.
* **Why D is incorrect:** IAP is used to securely connect *inbound* to Google Cloud resources (like SSH or HTTP access) without an external IP. It does not provide *outbound* internet access for the VMs.

### Question 5
**Correct Answer: A**

* **Why A is correct:** By default, Google Cloud VPC networks have an implied deny-all ingress firewall rule. If you create a custom VPC or a new VM and do not explicitly create a firewall rule allowing TCP port 80 (HTTP) traffic, the connection from the outside world will time out.
* **Why B is incorrect:** An internal load balancer is for traffic within the VPC network, not for routing external traffic from your local machine over the internet.
* **Why C is incorrect:** IAP protects applications by verifying user identity; it does not passively block traffic and cause a raw connection timeout unless explicitly configured and hit via HTTPS.
* **Why D is incorrect:** `roles/compute.networkUser` is used to allow a user to attach a VM to a Shared VPC network; it does not affect firewall packet routing.

### Question 6
**Correct Answer: D**

* **Why D is correct:** Spot VMs (formerly Preemptible VMs) offer the lowest cost for Compute Engine (up to 91% discount). Because the batch jobs are fault-tolerant and short-lived (10-30 minutes), they can easily handle the risk of being terminated by Google Cloud if capacity is needed elsewhere.
* **Why A is incorrect:** E2 micro instances are cheap, but they are severely resource-constrained and likely unsuitable for "highly parallelized" processing jobs.
* **Why B is incorrect:** Committed use discounts require a 1-year or 3-year commitment and are designed for steady-state workloads, not intermittent batch jobs.
* **Why C is incorrect:** Shielded VMs provide enhanced security features (like Secure Boot), which does not address the cost-optimization requirement.

### Question 7
**Correct Answer: B**

* **Why B is correct:** By default, `gcloud app deploy` routes 100% of traffic to the newly deployed version. The `--no-promote` flag deploys the new version but prevents it from automatically receiving any traffic. This allows you to manually test the version via its specific URL before migrating traffic.
* **Why A is incorrect:** `--stop-previous-version` stops the old version, which would cause an outage if the new version is not handling traffic or fails.
* **Why C is incorrect:** `--traffic-split` requires you to specify version IDs and percentages after the version is deployed using `gcloud app services set-traffic`, not during the initial `app deploy` command.
* **Why D is incorrect:** `--no-route` is not a valid flag for `gcloud app deploy`.

### Question 8
**Correct Answer: B**

* **Why B is correct:** Google Cloud Billing Budgets allow you to specify a target amount and set multiple alert threshold rules (e.g., at 50%, 90%, 100%, or specific dollar amounts). This triggers an email notification to billing admins automatically without writing code.
* **Why A is incorrect:** Writing a custom Cloud Function and querying BigQuery is massively over-engineered for a simple billing alert.
* **Why C is incorrect:** While Cloud Monitoring can track billing metrics, the built-in Billing Budgets feature in the Billing Console is the standard, most efficient, and direct way to achieve this.
* **Why D is incorrect:** Google Cloud does not natively support "hard caps" via the Quotas page that automatically shut down projects based on billing amounts. Quotas are based on API usage or resource counts, not dollar limits.

### Question 9
**Correct Answer: C**

* **Why C is correct:** Cloud Spanner is a fully managed, globally distributed, horizontally scalable, and strongly consistent relational database service. It is designed precisely for massive, global transactional workloads like financial applications.
* **Why A is incorrect:** Cloud SQL for PostgreSQL is a regional service and does not scale horizontally for writes.
* **Why B is incorrect:** Cloud Bigtable is a NoSQL, wide-column database. It is not relational and does not support SQL queries or complex multi-row ACID transactions.
* **Why D is incorrect:** Firestore is a NoSQL document database, suited for web and mobile apps, not a strictly relational database for financial transactions.

### Question 10
**Correct Answer: A**

* **Why A is correct:** The `roles/viewer` predefined role grants read-only access to view configurations, metadata, and state of resources, but *does not* grant access to read the underlying data stored within resources like Cloud Storage objects or BigQuery tables.
* **Why B is incorrect:** The `roles/browser` role only allows a user to browse the project hierarchy (folders, organizations) and view IAM policies, but it does not allow viewing resource configurations.
* **Why C is incorrect:** `roles/editor` grants permissions to modify resources, which violates the requirement that the auditor cannot modify configurations.
* **Why D is incorrect:** `roles/iam.securityReviewer` is specific to viewing IAM policies, roles, and audit logs; it does not grant broad read access to all resource metadata.

### Question 11
**Correct Answer: B**

* **Why B is correct:** The `create-with-container` subcommand is specifically designed to deploy a container to a Compute Engine VM. It automatically provisions a Container-Optimized OS and configures it to pull and run the specified image on startup.
* **Why A is incorrect:** `gcloud compute instances create` provisions a standard VM without container-specific bootstrapping. `--container-image` is not a valid flag for this standard command.
* **Why C is incorrect:** The `start` command is for booting up an already existing, stopped VM; it does not create a new one.
* **Why D is incorrect:** While you can use metadata to configure containers on Container-Optimized OS, the `create-with-container` wrapper command (B) is the official and correct CLI abstraction for this task.

### Question 12
**Correct Answer: B**

* **Why B is correct:** Cloud Logging allows you to create sinks to route log entries to various destinations, including Cloud Storage. By filtering for Admin Activity logs and setting the destination to a GCS bucket with a 5-year retention policy (using Object Lifecycle Management or Bucket Lock), you meet the requirement natively.
* **Why A is incorrect:** The default `_Default` log bucket retention period cannot be extended to 5 years (maximum is 3650 days, but using a sink to Cloud Storage is the standard practice for long-term archiving due to cost).
* **Why C is incorrect:** Writing a custom bash script running on a VM is fragile, adds operational overhead, and is not a cloud-native best practice compared to managed log sinks.
* **Why D is incorrect:** Routing to Pub/Sub to trigger a Cloud Function to write to Storage is an over-engineered anti-pattern when a direct Logging-to-Storage sink is fully supported.

### Question 13
**Correct Answer: C**

* **Why C is correct:** The Horizontal Pod Autoscaler (HPA) monitors resource metrics (like CPU utilization) and automatically scales the *number* of pod replicas up or down to meet demand.
* **Why A is incorrect:** Cluster Autoscaler adds or removes *nodes* (VMs) in the cluster when pods cannot be scheduled due to lack of space, not pods themselves.
* **Why B is incorrect:** Vertical Pod Autoscaler (VPA) automatically adjusts the CPU and memory requests/limits for individual pods (making them bigger), rather than adding *more* identical pods.
* **Why D is incorrect:** Node Auto-provisioning manages the creation of new node pools based on pod specifications, not the scaling of the pods themselves.

### Question 14
**Correct Answer: B**

* **Why B is correct:** HA VPN provides an encrypted IPsec tunnel over the public internet. By combining it with Cloud Router, you enable Border Gateway Protocol (BGP), which provides dynamic routing to automatically exchange subnet routes between on-premises and Google Cloud.
* **Why A is incorrect:** Cloud Interconnect provides a dedicated, direct physical connection bypassing the public internet, which contradicts the "over the public internet" requirement.
* **Why C is incorrect:** Classic VPN does not support dynamic routing (BGP) with Cloud Router by default in the way HA VPN does, and it relies on static routes which violates the dynamic requirement.
* **Why D is incorrect:** VPC Network Peering connects two Google Cloud VPC networks together, not an on-premises network to Google Cloud.

### Question 15
**Correct Answer: A**

* **Why A is correct:** The Global external Application Load Balancer operates at Layer 7. It provides a single global Anycast IP address, routes HTTP(S) traffic to the closest healthy backend region, and natively supports SSL/TLS termination.
* **Why B is incorrect:** External proxy Network Load Balancer operates at Layer 4 (TCP/UDP) and is not designed for HTTP(S) specific traffic distribution and advanced L7 routing, though it does support global IPs.
* **Why C is incorrect:** Internal Load Balancers are used for traffic within the VPC, not for serving external users globally.
* **Why D is incorrect:** External passthrough Network Load Balancers are regional resources, meaning they cannot distribute traffic globally across multiple regions using a single IP.

### Question 16
**Correct Answer: B**

* **Why B is correct:** Because Object Versioning was enabled, Cloud Storage kept a noncurrent version of the object when it was "deleted". You can view this noncurrent version in the console (or via CLI) and restore it by copying it back to the live version.
* **Why A is incorrect:** Google Cloud Support does not restore individually deleted user objects. Object lifecycle and versioning are the user's responsibility.
* **Why C is incorrect:** There is no `--undelete` flag in the `gcloud storage rm` command. You must explicitly copy the archived version over the deleted one.
* **Why D is incorrect:** This is false because Object Versioning acts as a safety net specifically to allow recovery from accidental deletions.

### Question 17
**Correct Answer: C**

* **Why C is correct:** Organization Policies allow administrators to place programmatic constraints on supported Google Cloud resources. Setting the `compute.vmExternalIpAccess` constraint to deny (or limiting it to specific approved instances) prevents anyone in the project, regardless of their IAM roles, from creating external IPs.
* **Why A is incorrect:** Even if you remove this role, an owner or editor could simply re-grant it to themselves. Organization policies override IAM roles.
* **Why B is incorrect:** A firewall rule blocks network traffic but does not prevent the actual creation and assignment of the external IP resource to the VM.
* **Why D is incorrect:** Disabling the Compute Engine API would prevent the creation of *all* VMs (internal and external), which stops the team from working entirely.

### Question 18
**Correct Answer: B**

* **Why B is correct:** To autoscale a MIG, you must have a base Instance Template (which defines the VM shape) and then create the MIG itself. You can then attach an Autoscaler policy to the MIG and configure it to scale based on a custom metric published to Cloud Monitoring.
* **Why A is incorrect:** Autohealing replaces unhealthy instances; it does not add or remove instances based on load metrics. An Instance Template is also missing from this step.
* **Why C is incorrect:** Writing a custom Cloud Function to manage scaling is an anti-pattern. Google Cloud natively supports autoscaling based on custom metrics without external code.
* **Why D is incorrect:** Unmanaged instance groups do not support autoscaling.

### Question 19
**Correct Answer: A**

* **Why A is correct:** Cloud Storage can be natively configured to send a notification directly to a Pub/Sub topic whenever an object is created, updated, or deleted. This allows the worker VMs (acting as subscribers) to pull messages asynchronously and process the files.
* **Why B is incorrect:** Cloud Scheduler is for time-based cron jobs. It cannot detect and trigger immediately when a file is uploaded.
* **Why C is incorrect:** Object lifecycle rules are used for deleting objects or changing their storage class (e.g., Standard to Coldline), not for triggering external code or queues.
* **Why D is incorrect:** Scanning a bucket periodically is inefficient, does not scale, introduces latency, and is an anti-pattern compared to event-driven Pub/Sub notifications.

### Question 20
**Correct Answer: B**

* **Why B is correct:** IAP (Identity-Aware Proxy) TCP forwarding allows you to establish an encrypted tunnel over which you can forward SSH, RDP, and other traffic to VM instances that do not have external IP addresses, directly from the console or CLI.
* **Why A is incorrect:** Cloud NAT provides outbound internet access *from* internal VMs. It does not allow inbound connections *to* the VMs.
* **Why C is incorrect:** VPC Service Controls is used to mitigate data exfiltration risks by setting security perimeters around Google Cloud services, not for providing SSH access.
* **Why D is incorrect:** Cloud Endpoints is an API management system, unrelated to SSH access to VMs.

### Question 21
**Correct Answer: A**

* **Why A is correct:** To make objects in a bucket publicly readable (which is required for a static website), you must grant the `roles/storage.objectViewer` role to the special identifier `allUsers`.
* **Why B is incorrect:** `allAuthenticatedUsers` refers to anyone with a valid Google Account, not the general public internet. A public website must be accessible without logging in.
* **Why C is incorrect:** App Engine is a compute service. While it can serve static files, it is not required. Cloud Storage can host static websites natively without needing a compute layer.
* **Why D is incorrect:** Changing the storage class does not affect access controls or public visibility.

### Question 22
**Correct Answer: C**

* **Why C is correct:** The best practice for IAM is to organize users by job function into Google Groups (e.g., `dev-team@company.com`) and apply IAM roles to the group. When an employee leaves, you simply remove them from the group in Google Workspace/Cloud Identity, instantly revoking their access across all Google Cloud resources.
* **Why A is incorrect:** Sharing credentials violates security compliance, makes auditing impossible, and provides no way to revoke access for one person without disrupting everyone else.
* **Why B is incorrect:** Managing permissions on a per-user, per-resource basis leads to a massive administrative burden, configuration drift, and "orphan" permissions when users leave.
* **Why D is incorrect:** This creates immense friction for developers and does not solve the core IAM organization problem.

### Question 23
**Correct Answer: B**

* **Why B is correct:** The `terraform plan` command creates an execution plan. It evaluates the current state against the desired state defined in your `.tf` files and outputs exactly what actions (create, update, destroy) it will take, acting as a dry run.
* **Why A is incorrect:** `terraform apply` executes the changes. While some tools have `--dry-run` flags, in Terraform, the native way to preview is `terraform plan`.
* **Why C is incorrect:** `terraform preview` is not a valid Terraform command.
* **Why D is incorrect:** `terraform validate` checks the syntax and internal consistency of your configuration files, but it does not evaluate state or show what infrastructure will be created.

### Question 24
**Correct Answer: A**

* **Why A is correct:** Routing logs to a Cloud Storage bucket is the standard, most cost-effective solution for long-term log retention. You can apply a bucket Object Lifecycle Management policy to automatically delete the log files exactly 1095 days after creation.
* **Why B is incorrect:** The maximum retention period for a custom Cloud Logging bucket is 3650 days, so this is technically possible, but Cloud Storage is significantly cheaper for cold, long-term archival storage than keeping logs indexed in Cloud Logging. (Note: Since 3 years is supported natively in Logging now, GCS is still the *most cost-effective* for pure compliance archival).
* **Why C is incorrect:** BigQuery is an analytics engine. While you can store logs there, it is more expensive than Cloud Storage for simple archival storage.
* **Why D is incorrect:** Custom scripts are unreliable, hard to maintain, and completely unnecessary given the native lifecycle features of Cloud Storage.

### Question 25
**Correct Answer: C**

* **Why C is correct:** App Engine runs using a default service account. By granting this service account the `roles/cloudsql.client` IAM role, App Engine can securely authenticate and connect to the Cloud SQL instance using the Cloud SQL Auth Proxy built into the environment without needing passwords or exposed IPs.
* **Why A is incorrect:** Downloading and bundling JSON keys is a severe security risk. Keys can be leaked in source control. IAM and attached service accounts are the best practice.
* **Why B is incorrect:** Opening the firewall to `0.0.0.0/0` exposes the database to the entire public internet, which is a major security vulnerability.
* **Why D is incorrect:** Hardcoding credentials in source code or plain text config files is a severe security violation.

### Question 26
**Correct Answer: C**

* **Why C is correct:** In Google Cloud, VPC networks are global resources. Subnets within the same VPC, even if they are in completely different geographical regions, can communicate with each other using internal IP addresses natively via Google's global fiber network, assuming firewall rules allow the traffic.
* **Why A is incorrect:** Google Cloud uniquely supports global VPCs, so internal cross-region communication is fully supported.
* **Why B is incorrect:** Cloud VPN is used to connect an external network (like on-premises) to Google Cloud, not to connect internal subnets within the same VPC.
* **Why D is incorrect:** VPC Network Peering is used to connect two *different* VPC networks together, not two subnets within the *same* VPC.

### Question 27
**Correct Answer: C**

* **Why C is correct:** The `gcloud container clusters get-credentials` command fetches the authentication credentials for a specific GKE cluster and automatically merges them into your local `~/.kube/config` file, allowing `kubectl` to communicate with the cluster.
* **Why A is incorrect:** `gcloud config set container/cluster` sets a default cluster for future `gcloud` commands, but it does not fetch the credentials or configure `kubectl`.
* **Why B is incorrect:** `kubectl config use-context` switches between existing contexts in your `kubeconfig` file, but it assumes the credentials have already been fetched.
* **Why D is incorrect:** `gcloud auth login` authenticates you to Google Cloud generally, but does not fetch Kubernetes-specific cluster certificates.

### Question 28
**Correct Answer: A**

* **Why A is correct:** The Google Cloud best practice for granting workloads access to Google Cloud APIs is to create a dedicated Service Account, grant it the minimum required IAM roles (least privilege), and attach that Service Account to the Compute Engine VMs. The VMs then seamlessly authenticate to Cloud Storage using the metadata server.
* **Why B is incorrect:** IP-based ACLs do not provide robust identity-based security and are heavily discouraged in favor of IAM.
* **Why C is incorrect:** Hardcoding credentials is a security risk. Service accounts handle credential rotation automatically.
* **Why D is incorrect:** The default Compute Engine service account has the broad Editor role on the entire project by default. Using it violates the principle of least privilege. You should use a custom service account for specific workloads.

### Question 29
**Correct Answer: B**

* **Why B is correct:** Object Lifecycle Management allows you to define rules on a Cloud Storage bucket. You can create a rule that says: "If Age >= 365 days, SetStorageClass to ARCHIVE." This happens automatically with zero compute overhead.
* **Why A is incorrect:** Storage Transfer Service is for moving data between buckets or clouds, not for changing the storage class of objects in place based on age.
* **Why C is incorrect:** Using Cloud Functions to manually check object ages and rewrite them is expensive, slow, and completely redundant since Lifecycle Management does this natively.
* **Why D is incorrect:** Versioning keeps history of modified/deleted objects; it does not change storage classes based on time.

### Question 30
**Correct Answer: C**

* **Why C is correct:** IAM permissions are project-specific. To give a user access to a resource in Project B, you simply navigate to the IAM page in Project B and grant their specific user account (or their Google Group) the required role (`roles/compute.viewer`).
* **Why A is incorrect:** Switching configurations in the CLI does not magically grant permissions. The user account still needs explicit IAM grants in Project B.
* **Why B is incorrect:** Granting permissions at the Organization level would give the developer access to *every* project in the company, violating the principle of least privilege.
* **Why D is incorrect:** Creating a service account and passing keys is insecure and bypasses individual auditability. The developer should authenticate with their own identity.