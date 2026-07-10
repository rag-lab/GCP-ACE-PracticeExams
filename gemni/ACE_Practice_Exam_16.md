# ACE_Practice_Exam_16

## Question 1
Your security team has mandated that no developer should be able to assign external IP addresses to Compute Engine virtual machines in the "development" folder, regardless of the permissions they hold at the project level. How should you enforce this requirement?

A. Create an IAM policy on the folder to remove the Compute Network Admin role.
    B. Create an Organization Policy on the "development" folder setting the `constraints/compute.vmExternalIpAccess` constraint to deny all.
C. Create a VPC firewall rule blocking port 80 and 443 egress traffic for the development subnet.
D. Remove the default route to the internet gateway from the VPC network used in the development folder.

## Question 2
Your finance team wants to receive an email notification if the monthly infrastructure cost for a specific Google Cloud project exceeds $1,000. You need to configure this with the least amount of operational overhead. What should you do?

A. Create a billing export to BigQuery, write a scheduled query to check the cost, and trigger a Pub/Sub alert.
B. Create a Cloud Monitoring alert using the default billing metrics.
    C. Create a budget in Cloud Billing, link it to the specific project, and set threshold rules to alert billing administrators.
D. Use Cloud Asset Inventory to monitor the deployed resources and estimate their hourly run rate.

## Question 3
You are managing users via Cloud Identity. A team of data scientists needs to run queries and read dataset contents in BigQuery for a specific project. Following the principle of least privilege, they must not be able to create, update, or delete datasets or tables. Which Identity and Access Management (IAM) roles should you grant to the team's group at the project level?

A. `roles/bigquery.admin`
    B. `roles/bigquery.user` and `roles/bigquery.dataViewer`
C. `roles/bigquery.dataEditor`
D. `roles/viewer`

## Question 4
Your company manages hundreds of Google Cloud projects. The security team needs an automated, scalable way to search across the entire organization to identify any Cloud Storage buckets that are publicly accessible (e.g., where the member `allUsers` has access). Which approach should you choose?

A. Write a bash script that iterates through all projects using `gcloud projects list` and `gcloud storage buckets list`.
❌ Error     B. Export Cloud Logging to BigQuery and query for bucket creation events that include public access policies.
    C. Use Cloud Asset Inventory to search for IAM policies across the organization where the member is `allUsers`.
D. Use Google Cloud Directory Sync to audit access logs.

## Question 5
You are attempting to deploy 50 `n2-standard-4` Compute Engine instances in the `us-central1` region. The deployment fails with a `QUOTA_EXCEEDED` error. What should you do to resolve this issue?

    A. Navigate to the Quotas page in IAM & Admin, find the Compute Engine N2 CPU quota for `us-central1`, and submit a quota increase request.
B. Upgrade your Google Cloud Support plan to Premium.
C. Change the machine type to `e2-standard-4` to bypass the quota limitation.
D. Disable and re-enable the Compute Engine API to reset your regional limits.

## Question 6
You are designing a globally distributed application and need to verify which Google Cloud regions currently support Cloud Spanner and Cloud Run functions before finalizing your architecture. What is the most reliable and immediate way to find this information?

A. Attempt to create the resources using `gcloud` and specify random regions until it succeeds.
    B. Check the official Google Cloud "Products available by location" documentation page.
C. Submit a Google Cloud Support ticket asking for the available regions.
D. Look at the Cloud Asset Inventory dashboard.

## Question 7
You have developed a stateless, containerized web application written in Go. The application experiences unpredictable traffic patterns, frequently scaling to zero during the night and occasionally spiking to thousands of requests per second during the day. You want to minimize operational overhead and only pay for compute when actively processing requests. Which compute service should you choose?

A. Compute Engine with a Managed Instance Group (MIG)
B. Google Kubernetes Engine (GKE) Autopilot
    C. Cloud Run
D. Cloud Run functions

## Question 8
You are migrating a monolithic, high-performance database to Compute Engine. The database requires extremely high IOPS and throughput. You also need the flexibility to dynamically tune and decouple the storage performance from the VM's compute shape (vCPUs and memory). Which block storage option is best suited for this workload?

 ❌ Error    A. Zonal Persistent Disk (pd-ssd)
B. Regional Persistent Disk (pd-balanced)
    C. Google Cloud Hyperdisk Extreme
D. Cloud Storage Standard

## Question 9
You need to create an autoscaled group of Compute Engine instances that will host a stateless frontend application. You must ensure that all new instances are created with identical OS images, machine types, and labels. What must you create first?

A. A target pool
    B. An instance template
C. A regional persistent disk
D. A load balancer backend service

## Question 10
Your development team wants to deploy multiple containerized microservices to Kubernetes. They want to focus entirely on their workloads and do not want to manage node pools, perform VM upgrades, or calculate cluster capacity. They only want to pay for the Pod resources (CPU, memory, and ephemeral storage) they actually request. Which deployment option should you choose?

❌ Error     A. Deploy a GKE Standard cluster with node auto-provisioning enabled.
    B. Deploy a GKE Autopilot cluster.
C. Deploy a private GKE Standard cluster in a custom mode VPC.
D. Deploy the containers to a Compute Engine Managed Instance Group.

## Question 11
You want to automatically trigger a containerized application every time a new image file is uploaded to a specific Cloud Storage bucket. The processing application can take up to 30 minutes to process a single image. You want to implement this using modern, serverless event-driven architecture on Google Cloud. What should you do?

    A. Configure an Eventarc trigger with Cloud Storage as the event provider and a Cloud Run service as the destination.
B. Write a bash script on a Compute Engine VM that polls the bucket every minute using the Google Cloud CLI.
C. Use Cloud Scheduler to call a Cloud Run function every minute to check the bucket for new files.
D. Configure the Cloud Storage bucket to export logs directly to the application endpoint.

## Question 12
You are storing financial compliance records that must be retained for 7 years. You only expect to access this data if a legal audit occurs, which typically happens less than once a year. You need to choose the most cost-effective storage option. Which Cloud Storage class should you use?

A. Standard Storage
B. Nearline Storage
C. Coldline Storage
    D. Archive Storage

## Question 13
You are designing a global e-commerce application. You need a relational database that provides strong consistency, supports horizontal scalability across multiple geographical regions, and offers high availability with zero downtime for schema changes. Which database service is the best fit?

A. Cloud SQL for MySQL
    B. Cloud Spanner
C. BigQuery
D. Firestore

## Question 14
Your security team wants to implement advanced network security controls for your Google Cloud environment. They want to define firewall policies centrally and apply them based on identity and organizational hierarchy (like Secure Tags) rather than just traditional network IP addresses or network tags. Which service should you configure?

A. VPC firewall rules
    B. Cloud Next Generation Firewall (Cloud NGFW) policies
C. VPC Service Controls
D. Google Cloud Armor

## Question 15
Your operations team manages all application deployments using Kubernetes YAML manifests and `kubectl`. They now want to provision and manage Google Cloud infrastructure (such as Cloud Storage buckets, Cloud SQL instances, and IAM policies) using the exact same Kubernetes-native workflow. Which tool should you implement?

❌ Error     A. Terraform
    B. Config Connector
C. Google Cloud Deployment Manager
D. Application Design Center

## Question 16
You are planning to perform a major OS upgrade on a critical Compute Engine virtual machine. You want a reliable and fast way to restore the VM to its exact current state, including the operating system and data, in case the upgrade fails. What should you do?

    A. Take a standard snapshot of the VM's boot disk before starting the upgrade.
❌ Error     B. Export the boot disk to a Cloud Storage Archive bucket.
C. Stop the VM and copy the files to another VM via SSH.
D. Enable OS Login on the VM.

## Question 17
You have a GKE Standard cluster running a high-traffic web application. Traffic steadily increases during business hours, requiring more Pods to handle the load, and drops significantly at night. You want the number of Pod replicas to scale automatically based on the CPU utilization of the application. Which Kubernetes feature should you configure?

A. Cluster Autoscaler
B. Vertical Pod Autoscaler (VPA)
    C. Horizontal Pod Autoscaler (HPA)
D. Node Auto-Provisioning (NAP)

## Question 18
You are deploying a new version of a critical Cloud Run application (Revision 2). You want to perform a canary deployment, routing exactly 10% of incoming user traffic to Revision 2 while keeping 90% of the traffic on the stable Revision 1. How should you accomplish this?

A. Deploy Revision 2 to a different Google Cloud region and use a Global External Application Load Balancer to split traffic based on geographic origin.
    B. Use the Google Cloud Console or CLI to update the Cloud Run service traffic splitting parameters, allocating 90% to Revision 1 and 10% to Revision 2.
C. Create a second Cloud Run service and configure Cloud DNS weighted routing to split the traffic.
D. Update the `Dockerfile` of the application to programmatically handle and split incoming traffic.

## Question 19
You have a Cloud Storage bucket used for daily database backups. Backups older than 30 days are rarely accessed and should be transitioned to a cheaper storage class. Backups older than 365 days must be permanently deleted to comply with data retention policies. How can you automate this process?

A. Create an Eventarc trigger that calls a Cloud Run function daily to move and delete objects.
B. Run the `gcloud storage` CLI in a bash script scheduled via cron on a Compute Engine VM.
    C. Configure Object Lifecycle Management rules on the bucket to `SetStorageClass` to Archive after 30 days and `Delete` after 365 days.
D. Export the data to BigQuery and partition the table by date to auto-expire rows.

## Question 20
You manage a Cloud SQL for PostgreSQL instance. Yesterday at 2:00 PM, a junior database administrator accidentally dropped a critical table. You need to restore the database to the state it was in exactly 5 minutes before the table was dropped (1:55 PM). What is the best way to accomplish this?

A. Restore the database from the automated daily backup taken the previous night.
B. Export a SQL dump using `pg_dump` and import it into a new instance.
    C. Perform a point-in-time recovery (PITR) to 1:55 PM.
D. Create a read replica of the instance and promote it to the primary instance.

## Question 21
You have deployed an application behind an External Application Load Balancer. You want to map your custom domain, `www.example-company.com`, to the static external IP address of the load balancer. Which Google Cloud service should you use to create and manage your domain's authoritative zone and DNS records?

A. Cloud Domains
    B. Cloud DNS
C. Cloud NAT
D. Identity-Aware Proxy (IAP)

## Question 22
Your custom application writes a specific error message, `"CRITICAL: DB_CONNECTION_FAILED"`, to its standard output logs whenever it loses connection to the database. These logs are ingested into Cloud Logging. You want to receive an email alert if this error occurs more than 5 times in a 10-minute window. What should you do?

    A. Create a log-based metric in Cloud Logging for the specific string, and then create a Cloud Monitoring alert policy based on that metric.
B. Create a Cloud Monitoring Uptime Check for the application's health endpoint.
C. Export the logs to BigQuery and write a scheduled query that sends an email using a custom Apps Script.
D. Monitor the Personalized Service Health dashboard periodically for database outages.

## Question 23
Your security team requires that all VPC Flow Logs and Cloud Audit Logs be retained for 3 years for compliance reasons. The default retention period in Cloud Logging is insufficient, and the team needs the ability to perform complex SQL analysis on the historical log data. What should you configure?

    A. Create a Log Router sink in Cloud Logging with BigQuery as the destination.
B. Create a Log Router sink in Cloud Logging with Cloud Storage as the destination.
C. Manually download logs as CSV files and upload them to BigQuery every week.
D. Increase the retention period of the `_Default` log bucket in Cloud Logging to 3 years.

## Question 24
You have an unmanaged Compute Engine instance running an Apache web server and a custom Java application. You need to collect standard system metrics (CPU, memory, disk I/O) as well as the custom Apache application logs, and send all this telemetry to Google Cloud Observability. Which agent should you install on the virtual machine?

A. Google Cloud Managed Service for Prometheus
    B. The Ops Agent
C. The standalone Cloud Logging agent (`google-fluentd`)
D. The standalone Cloud Monitoring agent (`collectd`)

## Question 25
You grant the `roles/viewer` IAM role to a user at the Google Cloud Organization level. Later, another administrator grants the same user the `roles/editor` role on a specific Project within that organization. According to Google Cloud IAM policy inheritance rules, what level of access does the user have on that specific Project?

A. Viewer only, because Organization-level policies are more restrictive and always override Project-level policies.
    B. Editor, because IAM policies allow for the union of all granted permissions in the hierarchy.
C. No access, because the conflicting roles cause an IAM denial state.
D. Editor only for resources created after the project role was granted.

## Question 26
You have a Compute Engine VM running an application that needs to upload files to a specific Cloud Storage bucket (`my-upload-bucket`). Following the principle of least privilege, how should you configure the identity and permissions for this VM?

    A. Create a custom service account, grant it `roles/storage.objectAdmin` on the bucket, and attach the service account to the VM.
B. Leave the VM using the default Compute Engine service account and grant the bucket `roles/storage.admin`.
C. Generate a service account JSON key, store it locally on the VM's file system, and configure the application to authenticate using the key.
D. Grant the `allUsers` principal the `roles/storage.objectCreator` role on the bucket to allow any VM to upload.

## Question 27
A developer needs temporary administrative access to run a Terraform script that provisions complex networking resources in a project. Instead of downloading a highly privileged Service Account JSON key to their local machine—which poses a security risk—what is the most secure, Google Cloud-native approach?

A. Ask the developer to log in using the Google Workspace super admin account.
    B. Use Service Account impersonation by granting the developer the `roles/iam.serviceAccountTokenCreator` role on the target service account.
C. Create a temporary standard user account, share the password, and delete the account afterward.
D. Create a JSON key, but enforce a policy that deletes it immediately after the script finishes.

## Question 28
You are running an application in an on-premises Kubernetes cluster. The application needs to read data from a Google Cloud Storage bucket. You want to avoid the operational overhead and security risk of managing long-lived Google Cloud service account JSON keys on-premises. How should you authenticate the on-premises application to Google Cloud?

A. Establish a Cloud VPN and rely on internal IP addresses for authentication.
B. Create a service account JSON key, encrypt it using Cloud KMS, and store it in the on-premises cluster's secrets manager.
    C. Configure Workload Identity Federation to allow the on-premises identity provider to impersonate a Google Cloud service account.
D. Sync the on-premises Active Directory with Cloud Identity using Google Cloud Directory Sync (GCDS).

## Question 29
You are building an automated pipeline that invokes a custom Cloud Run service. The Cloud Run service requires authentication and does not allow unauthenticated invocations. You need to securely authenticate a request originating from a Compute Engine VM to the Cloud Run service. What type of token must the application running on the VM request from the metadata server to successfully authenticate?

A. An OAuth 2.0 Access Token
    B. An Identity (OIDC) Token
C. A SAML assertion
D. A refresh token

## Question 30
You manage a GKE Standard cluster. One specific Pod in the cluster runs a backend API that needs read/write access to a Cloud SQL instance. Other Pods running in the same cluster must NOT have access to the database. How can you implement this securely using Google Cloud best practices?

A. Attach a service account with Cloud SQL access to the underlying GKE nodes.
B. Create a Kubernetes Secret containing a GCP Service Account JSON key and mount it exclusively to the specific Pod.
    C. Configure GKE Workload Identity, bind the Kubernetes Service Account used by the Pod to a Google Cloud Service Account, and grant the Google Cloud SA access to Cloud SQL.
D. Use a VPC firewall rule to block the IP addresses of all unauthorized Pods from reaching the database.

---

## Answer Key and Explanations

### Question 1
Correct Answer: B

**Why B is correct:**
Organization Policies enable centralized, programmatic control over your organization's cloud resources. The `constraints/compute.vmExternalIpAccess` constraint specifically restricts which VMs can be assigned external IP addresses. Applying this at the folder level ensures all projects within the folder inherit the restriction, regardless of the IAM permissions a user holds.

**Why A is incorrect:**
IAM policies control *who* can perform actions, not *what* actions are allowed on resources. Even if you remove the Compute Network Admin role, a project owner or someone with Editor permissions could still assign an external IP. 

**Why C is incorrect:**
A firewall rule only blocks traffic on specified ports; it does not prevent the actual creation and assignment of an external IP address to a virtual machine.

**Why D is incorrect:**
Removing the default route breaks internet egress for the entire VPC, including instances without external IPs that might rely on Cloud NAT. It does not prevent a user from assigning an external IP address to a VM.

### Question 2
Correct Answer: C

**Why C is correct:**
Cloud Billing budgets allow you to track your Google Cloud spend. You can link a budget to a specific project and set alert threshold rules (e.g., 50%, 90%, 100% of $1,000). When costs exceed these thresholds, Google Cloud automatically sends email notifications to billing administrators or designated Pub/Sub topics with minimal operational overhead.

**Why A is incorrect:**
While possible, this requires significant operational overhead (creating BigQuery datasets, writing queries, scheduling them, and building a Pub/Sub alerting mechanism). It is over-engineered for a simple cost alert.

**Why B is incorrect:**
Cloud Monitoring is primarily for performance and infrastructure metrics (CPU, memory, latency). Billing metrics in Monitoring are not real-time and are not the standard or easiest way to set financial threshold alerts.

**Why D is incorrect:**
Cloud Asset Inventory is used to view, monitor, and analyze Google Cloud and Anthos assets and their metadata, not for generating automated billing alerts or tracking spend.

### Question 3
Correct Answer: B

**Why B is correct:**
According to the principle of least privilege, you should only grant the permissions required to perform the task. `roles/bigquery.user` allows users to run jobs (queries) within the project. `roles/bigquery.dataViewer` allows users to view datasets and read data within tables. Neither role grants permissions to delete datasets or tables.

**Why A is incorrect:**
`roles/bigquery.admin` grants full control over BigQuery resources, including the ability to delete datasets and tables, which violates the requirement.

**Why C is incorrect:**
`roles/bigquery.dataEditor` allows users to update and delete data within tables, which violates the requirement that they must not be able to update or delete.

**Why D is incorrect:**
`roles/viewer` is a basic role that grants view access across all resources in the project, but it does *not* grant the necessary `bigquery.jobs.create` permission required to actually run queries.

### Question 4
Correct Answer: C

**Why C is correct:**
Cloud Asset Inventory allows you to view, monitor, and analyze all resources and IAM policies across an entire organization. You can use its search capabilities (`gcloud asset search-all-iam-policies`) to quickly find policies associated with `allUsers` or `allAuthenticatedUsers`, providing a scalable, automated way to identify publicly accessible buckets.

**Why A is incorrect:**
Writing a bash script to iterate through hundreds of projects and thousands of buckets is slow, unscalable, prone to rate-limiting errors, and difficult to maintain.

**Why B is incorrect:**
Cloud Logging only captures logs for events moving forward (or within the retention period). It would not identify buckets that were made public years ago unless the logs were continuously exported and maintained since creation.

**Why D is incorrect:**
Google Cloud Directory Sync (GCDS) is used to synchronize users and groups from an on-premises Active Directory to Cloud Identity/Google Workspace. It has nothing to do with auditing Google Cloud resources or IAM policies.

### Question 5
Correct Answer: A

**Why A is correct:**
Google Cloud enforces quotas on resource usage to prevent unforeseen spikes in usage and billing. The `QUOTA_EXCEEDED` error for compute instances usually means you have hit your regional CPU limit. You must navigate to the Quotas page in the Google Cloud Console and submit a request to increase the Compute Engine N2 CPU quota for `us-central1`.

**Why B is incorrect:**
While Premium Support offers faster response times, simply upgrading your support plan does not automatically increase your resource quotas. You still must manually request an increase.

**Why C is incorrect:**
Changing the machine type to `e2-standard-4` consumes a different quota (E2 CPUs instead of N2 CPUs). While it might bypass the immediate block if you have available E2 quota, it changes the architecture of your deployment, which is not solving the underlying quota issue for the requested hardware.

**Why D is incorrect:**
Disabling and re-enabling an API does not reset quotas. Quotas are tied to your billing account and project, and disabling the API could disrupt other running services.

### Question 6
Correct Answer: B

**Why B is correct:**
The official Google Cloud documentation maintains a "Products available by location" page. This is the single source of truth for verifying which Google Cloud services (like Spanner or Cloud Run) are available in specific regions and zones. 

**Why A is incorrect:**
Using trial and error via `gcloud` is inefficient, time-consuming, and does not guarantee you have mapped all available regions accurately.

**Why C is incorrect:**
Submitting a support ticket for publicly documented information is an inefficient use of time and resources.

**Why D is incorrect:**
Cloud Asset Inventory tracks resources you have *already* deployed; it does not provide a directory of service availability across Google Cloud global regions.

### Question 7
Correct Answer: C

**Why C is correct:**
Cloud Run is a fully managed serverless platform for containerized applications. It automatically scales stateless containers up to handle massive spikes in traffic and scales down to zero when there is no traffic, ensuring you only pay for the exact compute time used. It is perfect for HTTP-driven Go applications.

**Why A is incorrect:**
A Compute Engine MIG requires provisioning virtual machines, configuring autoscaling policies, and paying for underlying VM uptime even when traffic is low (scaling to absolute zero is complex and slow for VMs compared to Cloud Run). 

**Why B is incorrect:**
GKE Autopilot manages nodes for you, but it is meant for complex Kubernetes workloads. It incurs a baseline cluster fee and does not scale to zero natively as rapidly or simply as Cloud Run for a single web application.

**Why D is incorrect:**
Cloud Run functions (formerly Cloud Functions) are designed for single-purpose, event-driven snippets of code, not typically for hosting full containerized web applications.

### Question 8
Correct Answer: C

**Why C is correct:**
Google Cloud Hyperdisk Extreme is a next-generation block storage service that allows you to dynamically provision and tune IOPS and throughput independently of the Compute Engine instance size. This is specifically designed for top-tier database workloads requiring maximum performance flexibility.

**Why A is incorrect:**
Zonal Persistent Disk (pd-ssd) performance is strictly tied to the size of the VM (vCPU count) and the size of the disk. You cannot decouple and scale IOPS independently.

**Why B is incorrect:**
Regional Persistent Disk provides synchronous replication across two zones for high availability, but its performance is also tied to disk size and VM shape, making it unsuitable for decoupling performance from compute.

**Why D is incorrect:**
Cloud Storage Standard is an object storage service, not block storage. It cannot be mounted as a high-performance root or data volume for a relational database.

### Question 9
Correct Answer: B

**Why B is correct:**
An instance template is a global resource that defines the machine type, boot disk image, labels, and other instance properties. A Managed Instance Group (MIG) requires an instance template to know how to construct identical virtual machines when autoscaling.

**Why A is incorrect:**
A target pool is an older networking resource used with classic network load balancers to route traffic to instances, not a blueprint for creating the instances themselves.

**Why C is incorrect:**
A regional persistent disk provides multi-zone storage redundancy; it is not a blueprint for creating identical virtual machines.

**Why D is incorrect:**
A backend service defines how a load balancer distributes traffic to a group of instances (like a MIG), but it does not define the configuration of the instances themselves.

### Question 10
Correct Answer: B

**Why B is correct:**
GKE Autopilot is a mode of operation in Google Kubernetes Engine where Google manages the entire cluster infrastructure, including nodes and capacity. Developers deploy their Pods, and they are billed only for the CPU, memory, and ephemeral storage requested by the workloads, completely abstracting node management.

**Why A is incorrect:**
While Node Auto-Provisioning automates the creation of node pools in GKE Standard, the customer is still responsible for the underlying Compute Engine VMs, their utilization, and OS upgrades.

**Why C is incorrect:**
A GKE Standard cluster requires the user to manage node pools, scale them, and pay for the underlying Compute Engine instances regardless of pod utilization.

**Why D is incorrect:**
A Managed Instance Group runs virtual machines, not containerized Kubernetes Pods. The team wants to use Kubernetes.

### Question 11
Correct Answer: A

**Why A is correct:**
Eventarc is the modern, serverless event-routing service in Google Cloud. It can natively listen to Cloud Storage events (via Audit Logs or direct integration) and route those events directly to a Cloud Run service, triggering the containerized application seamlessly without maintaining any polling infrastructure. Furthermore, Cloud Run allows executions of up to 60 minutes, accommodating the 30-minute processing time.

**Why B is incorrect:**
Running a custom bash script on a VM introduces polling inefficiency, operational overhead (managing the VM), and is not a serverless, event-driven approach.

**Why C is incorrect:**
Using Cloud Scheduler to poll a bucket defeats the purpose of event-driven architecture. Polling wastes compute resources when there are no files and introduces delays in processing.

**Why D is incorrect:**
Cloud Storage cannot natively export logs directly to an application endpoint to trigger processing. You must use an event router like Eventarc or Pub/Sub.

### Question 12
Correct Answer: D

**Why D is correct:**
Cloud Storage Archive is designed for data archiving, online backup, and disaster recovery. It offers the lowest storage cost and is intended for data that is accessed less than once a year and has a minimum storage duration of 365 days, making it perfect for long-term legal compliance records.

**Why A is incorrect:**
Standard Storage is for hot data that is accessed frequently (multiple times a month). It has the highest storage cost.

**Why B is incorrect:**
Nearline Storage is for data accessed roughly once a month. While cheaper than Standard, it is more expensive than Archive.

**Why C is incorrect:**
Coldline Storage is for data accessed roughly once a quarter. It is cheaper than Nearline but still more expensive than Archive storage.

### Question 13
Correct Answer: B

**Why B is correct:**
Cloud Spanner is a fully managed, mission-critical, relational database service that offers transactional consistency at a global scale, schemas, SQL querying, and automatic synchronous replication for high availability. It is uniquely capable of horizontal scalability across regions while maintaining strong relational consistency.

**Why A is incorrect:**
Cloud SQL is a regional service. While you can create cross-region read replicas, it does not natively scale writes horizontally across multiple global regions with strong consistency like Spanner does.

**Why C is incorrect:**
BigQuery is an enterprise data warehouse designed for analytics and OLAP workloads, not a transactional (OLTP) database for an e-commerce backend.

**Why D is incorrect:**
Firestore is a NoSQL document database. It provides high availability and global scale, but it is not a relational database and does not support traditional SQL schemas and complex relational joins out-of-the-box in the same way.

### Question 14
Correct Answer: B

**Why B is correct:**
Cloud Next Generation Firewall (Cloud NGFW) offers enterprise-grade firewall capabilities. It allows you to use IAM-governed Secure Tags (managed centrally in Resource Manager) to build precise, identity-based firewall policies across your entire VPC and organization, unlike legacy VPC firewall rules which rely heavily on network-based parameters.

**Why A is incorrect:**
Standard VPC firewall rules rely on IP addresses, service accounts, and local network tags. They do not support the centrally managed, IAM-governed Secure Tags required by the security team.

**Why C is incorrect:**
VPC Service Controls protect Google Cloud APIs (like Cloud Storage or BigQuery) from data exfiltration by creating security perimeters. It does not replace network firewalls for VPC traffic.

**Why D is incorrect:**
Google Cloud Armor is a Web Application Firewall (WAF) and DDoS mitigation service that protects external HTTP(S) load balancers. It is not used for internal VPC network traffic segmentation using Secure Tags.

### Question 15
Correct Answer: B

**Why B is correct:**
Config Connector is a Kubernetes add-on that allows you to manage Google Cloud resources (like Spanner, Cloud Storage, and IAM) through Kubernetes Custom Resource Definitions (CRDs). It enables teams to use Kubernetes native tools (YAML, `kubectl`) to provision and manage cloud infrastructure alongside their applications.

**Why A is incorrect:**
While Terraform is a leading Infrastructure as Code (IaC) tool, it uses its own declarative language (HCL) and state management. It does not natively use Kubernetes YAML manifests or `kubectl`.

**Why C is incorrect:**
Deployment Manager is Google Cloud's older IaC service using Jinja/Python and YAML, but it operates independently of the Kubernetes API and `kubectl` workflows.

**Why D is incorrect:**
Application Design Center is a conceptual/architectural design tool, not an Infrastructure as Code engine that applies Kubernetes YAML manifests.

### Question 16
Correct Answer: A

**Why A is correct:**
Compute Engine standard snapshots provide a reliable, point-in-time backup of a persistent disk. Taking a snapshot of the boot disk before a major upgrade allows you to instantly recreate the disk and restore the VM to its exact prior state if the upgrade causes a system failure.

**Why B is incorrect:**
Exporting a boot disk to an Archive bucket is a slow process meant for long-term retention, not for immediate rollback during a maintenance window.

**Why C is incorrect:**
Manually copying files via SSH does not capture the system state, OS configurations, registry/boot records, or exact disk structure, making a full rollback practically impossible.

**Why D is incorrect:**
OS Login is an IAM-based mechanism for managing SSH access to VMs. It has nothing to do with backing up or restoring the state of a virtual machine.

### Question 17
Correct Answer: C

**Why C is correct:**
The Horizontal Pod Autoscaler (HPA) automatically updates a workload resource (such as a Deployment or StatefulSet), with the aim of automatically scaling the number of Pods up or down to match demand based on observed metrics like CPU utilization.

**Why A is incorrect:**
The Cluster Autoscaler adds or removes Compute Engine nodes to the cluster when Pods cannot be scheduled due to lack of resources. It scales the infrastructure, not the Pod replicas themselves.

**Why B is incorrect:**
The Vertical Pod Autoscaler (VPA) adjusts the CPU and memory requests and limits *for individual Pods* based on historical usage. It does not change the *number* of Pods running.

**Why D is incorrect:**
Node Auto-Provisioning (NAP) dynamically creates new node pools that match the specific requirements of pending Pods. Like Cluster Autoscaler, it manages nodes, not Pods.

### Question 18
Correct Answer: B

**Why B is correct:**
Cloud Run has native traffic splitting capabilities. You can deploy a new revision (Revision 2) without routing any traffic to it, and then use the Console or `gcloud` CLI to specifically allocate a percentage of traffic (e.g., 90% to Revision 1, 10% to Revision 2) to perform safe canary rollouts.

**Why A is incorrect:**
Using an External Load Balancer based on geography splits traffic by user location, which is not a true percentage-based canary deployment. Furthermore, Cloud Run handles traffic splitting natively without requiring an external load balancer.

**Why C is incorrect:**
Creating a completely separate Cloud Run service and using DNS routing is an overly complex workaround. DNS caching makes percentage-based rollouts highly inaccurate and difficult to roll back quickly.

**Why D is incorrect:**
Handling traffic routing inside the application code (the `Dockerfile`) is an anti-pattern. Infrastructure routing should be handled by the platform layer, not hardcoded into the application logic.

### Question 19
Correct Answer: C

**Why C is correct:**
Object Lifecycle Management (OLM) in Cloud Storage allows you to define rules that trigger actions on objects when certain conditions are met. Setting a rule to change the storage class to Archive after 30 days, and another rule to delete the object after 365 days, automates the requirement natively with zero compute cost or maintenance overhead.

**Why A is incorrect:**
Creating an Eventarc trigger and a custom Cloud Run function requires writing code, managing compute infrastructure, and paying for invocations, which is completely unnecessary when OLM does this natively.

**Why B is incorrect:**
Running bash scripts via cron on a Compute Engine VM introduces a single point of failure, requires maintaining VM uptime, and is less reliable than native Cloud Storage OLM.

**Why D is incorrect:**
BigQuery is a data warehouse, not a backup storage repository. Moving unstructured backup files into BigQuery just to use table partitioning is technically inappropriate and highly expensive.

### Question 20
Correct Answer: C

**Why C is correct:**
Point-in-time recovery (PITR) allows you to recover a Cloud SQL instance to a specific fraction of a second in the past. It uses the automated backups combined with the write-ahead logs (WAL) to restore the database exactly to 1:55 PM, recovering the dropped table without losing transactions from earlier in the day.

**Why A is incorrect:**
Restoring from the automated daily backup taken the previous night would result in the loss of all data and transactions that occurred between the backup time and 1:55 PM.

**Why B is incorrect:**
You cannot use `pg_dump` to export data *retroactively*. You would only be dumping the current state (which is missing the dropped table). 

**Why D is incorrect:**
A read replica mirrors the state of the primary instance. Because the table was dropped on the primary, the deletion was immediately replicated to the read replica. Promoting it does not recover the lost data.

### Question 21
Correct Answer: B

**Why B is correct:**
Cloud DNS is a scalable, reliable, and managed authoritative Domain Name System (DNS) service running on Google's infrastructure. It allows you to create managed zones and add A records or CNAME records to map your custom domain to your load balancer's IP address.

**Why A is incorrect:**
Cloud Domains is a domain registrar service used to purchase and register domain names. While it integrates with Cloud DNS, Cloud DNS is the actual service that manages the authoritative zone and records.

**Why C is incorrect:**
Cloud NAT (Network Address Translation) allows internal Google Cloud resources without external IP addresses to access the internet. It does not manage domain names or DNS resolution.

**Why D is incorrect:**
Identity-Aware Proxy (IAP) controls access to cloud applications based on identity and context; it is not a DNS management service.

### Question 22
Correct Answer: A

**Why A is correct:**
To alert on specific strings in logs, you must first create a log-based metric in Cloud Logging that counts the occurrences of the string (`"CRITICAL: DB_CONNECTION_FAILED"`). Once the metric is created, you can create a Cloud Monitoring alert policy based on that custom metric, setting a threshold (e.g., > 5 occurrences in 10 minutes) to send an email notification.

**Why B is incorrect:**
An Uptime Check verifies if an HTTP endpoint is reachable. The application might still respond to health checks with a 200 OK while internally failing to process database transactions and logging errors. 

**Why C is incorrect:**
Exporting to BigQuery and writing scheduled Apps Script queries is an overly complex, non-native anti-pattern for a task that Cloud Logging and Monitoring handle natively.

**Why D is incorrect:**
The Personalized Service Health dashboard displays outages for underlying Google Cloud services (like Spanner or Compute Engine), not custom application-level error logs.

### Question 23
Correct Answer: A

**Why A is correct:**
A Log Router sink allows you to stream logs from Cloud Logging to various destinations. Routing logs to BigQuery is the standard architecture for long-term retention combined with the need to perform complex SQL-based analytics and security audits on historical log data. 

**Why B is incorrect:**
While routing to Cloud Storage provides long-term retention, Cloud Storage is an object store. It does not natively support running complex SQL queries on the data without setting up additional tools like BigQuery Omni or Dataproc. 

**Why C is incorrect:**
Manually downloading and uploading logs is unscalable, insecure, and prone to human error, completely violating automated compliance requirements.

**Why D is incorrect:**
The `_Default` bucket in Cloud Logging supports extending retention, but its built-in interface is designed for basic querying and troubleshooting. BigQuery is specifically required when "complex SQL analysis" is mandated.

### Question 24
Correct Answer: B

**Why B is correct:**
The Google Cloud Ops Agent is the primary, unified telemetry agent for Compute Engine instances. It combines logging and metric collection into a single binary, capable of gathering standard system metrics (CPU, RAM) as well as parsing and forwarding third-party application logs (like Apache) to Google Cloud Observability.

**Why A is incorrect:**
Managed Service for Prometheus is designed specifically for Kubernetes (GKE) environments and Prometheus-compatible metrics. It is not the standard agent for collecting application logs on standalone VMs.

**Why C is incorrect:**
The standalone `google-fluentd` agent only collects logs, not system metrics. Google has deprecated standalone agents in favor of the unified Ops Agent.

**Why D is incorrect:**
The standalone `collectd` agent only collects metrics, not logs. It has also been deprecated in favor of the Ops Agent.

### Question 25
Correct Answer: B

**Why B is correct:**
In Google Cloud IAM, policies are inherited hierarchically from top to bottom (Organization -> Folder -> Project -> Resource). When conflicting roles are assigned at different levels, IAM evaluates the union (inclusive combination) of all permissions. Thus, the user retains the `Viewer` permissions from the org level and adds the `Editor` permissions on that specific project.

**Why A is incorrect:**
Organization-level policies do not restrict lower-level grants unless specifically using Organization Policies (which are different from IAM allow policies). IAM is an "allow-only" system; a higher-level grant cannot block a lower-level allow.

**Why C is incorrect:**
There are no "deny states" caused by granting multiple roles in standard IAM (unless specifically using IAM Deny policies, which is not mentioned here). Roles simply stack.

**Why D is incorrect:**
IAM permissions apply to all resources within the scope, regardless of when those resources were created. 

### Question 26
Correct Answer: A

**Why A is correct:**
The principle of least privilege dictates that an identity should only have the exact permissions necessary to perform its task. Creating a custom, dedicated service account, granting it the `storage.objectAdmin` (or `objectCreator`) role specifically on the target bucket, and attaching it to the VM ensures the VM can only upload to that bucket and nothing else.

**Why B is incorrect:**
The default Compute Engine service account has the overly broad `Editor` role on the entire project by default. Granting it more permissions, or using it at all for a specific task, violates the principle of least privilege.

**Why C is incorrect:**
Generating and storing long-lived service account JSON keys locally on a VM introduces severe security risks (key exfiltration). VMs should always use attached service accounts to securely request short-lived credentials from the metadata server.

**Why D is incorrect:**
Granting `allUsers` access makes the bucket publicly writable by anyone on the internet, which is a massive security violation.

### Question 27
Correct Answer: B

**Why B is correct:**
Service Account impersonation allows a user to temporarily act as a service account without ever downloading a service account key. By granting the developer the `roles/iam.serviceAccountTokenCreator` role, they can use the `gcloud` CLI to generate short-lived, temporary credentials in memory to run the Terraform script securely.

**Why A is incorrect:**
Using a Super Admin account for routine infrastructure provisioning violates the principle of least privilege and eliminates auditability of the individual developer's actions.

**Why C is incorrect:**
Creating shared accounts and sharing passwords violates compliance, destroys individual auditability, and is a major security risk.

**Why D is incorrect:**
Downloading JSON keys—even with a policy to delete them—introduces the risk of the key being compromised, intercepted, or left behind on the local machine. Impersonation eliminates the key file entirely.

### Question 28
Correct Answer: C

**Why C is correct:**
Workload Identity Federation allows external identities (such as on-premises Active Directory, AWS, Azure, or on-premises Kubernetes clusters) to authenticate to Google Cloud resources natively without using long-lived service account keys. It exchanges the external identity provider's token for a short-lived Google Cloud access token.

**Why A is incorrect:**
A Cloud VPN establishes network connectivity, but it does not provide IAM authentication. The application still needs an identity to access the Cloud Storage bucket API.

**Why B is incorrect:**
While encrypting a JSON key is better than leaving it plaintext, relying on long-lived, exported JSON keys off Google Cloud is an anti-pattern that creates key rotation and security burdens. Workload Identity Federation is the modern, keyless best practice.

**Why D is incorrect:**
Google Cloud Directory Sync synchronizes human users and groups, not machine identities or workload authentications between on-premises clusters and Google Cloud.

### Question 29
Correct Answer: B

**Why B is correct:**
When a service requires authentication to prove *who* is invoking it (such as a private Cloud Run or Cloud Run function service), the caller must present an OpenID Connect (OIDC) Identity Token. The Compute Engine VM can dynamically request this token from its local metadata server.

**Why A is incorrect:**
OAuth 2.0 Access Tokens are used for authorization to call Google Cloud APIs (like creating a Compute Engine instance or reading a Cloud Storage bucket). They are not used for identity verification when invoking custom Cloud Run endpoints.

**Why C is incorrect:**
SAML assertions are used for enterprise SSO (Single Sign-On) federations, primarily for human users accessing web applications, not for machine-to-machine authentication with Cloud Run.

**Why D is incorrect:**
A refresh token is a long-lived credential used to obtain new access or identity tokens. The VM does not send a refresh token to the Cloud Run service.

### Question 30
Correct Answer: C

**Why C is correct:**
GKE Workload Identity is the recommended way for GKE workloads to access Google Cloud services. It allows you to bind a specific Kubernetes Service Account (KSA) to a specific Google Cloud Service Account (GSA). Only the Pod running with that KSA can act as the GSA, providing granular, Pod-level isolation.

**Why A is incorrect:**
Attaching the service account to the GKE nodes (Compute Engine VMs) violates least privilege, as every single Pod running on that node would inherit the node's permissions to access Cloud SQL.

**Why B is incorrect:**
Managing long-lived service account JSON keys in Kubernetes Secrets is an anti-pattern. Keys can be easily leaked, require manual rotation, and do not provide the native integration that Workload Identity offers.

**Why D is incorrect:**
VPC firewall rules control network traffic but do not handle identity or authentication. Furthermore, multiple Pods on the same node share the node's IP address (unless using advanced Pod IP setups), making IP-based filtering inside a cluster complex and ineffective for IAM access.