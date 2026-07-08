# Google Cloud Associate Cloud Engineer - Practice Exam 5

## Question 1
You are setting up a new Google Cloud environment for a large enterprise. You want to group projects by department (e.g., HR, Finance, Engineering) to apply policies at the department level. What resource hierarchy node should you use?
A. Organizations
B. Folders
C. Workspaces
D. Billing Accounts

## Question 2
You created a dataset in BigQuery specifically to hold your exported Cloud Billing data. Who must have the 'BigQuery Data Editor' role on that dataset for the export to work?
A. Your personal user account
B. The Compute Engine default service account
C. The Google-managed billing service account
D. The Project Owner

## Question 3
Your local Google Cloud CLI is failing to recognize a newly released beta command. You suspect your installation is out of date. Which command should you run to fix this?
A. gcloud update all
B. gcloud components update
C. gcloud config refresh
D. gcloud upgrade CLI

## Question 4
You are tasked with storing heavily structured transactional data for a banking application. It requires ACID compliance and handles about 500 GB of data. Which service is best?
A. Cloud SQL
B. BigQuery
C. Cloud Storage
D. Dataproc

## Question 5
You are deploying a custom UDP-based video streaming server on Compute Engine. You need to load balance traffic across multiple regions. Which load balancer can handle UDP traffic?
A. Global External HTTP(S) Load Balancer
B. External Network Load Balancer
C. Internal HTTP(S) Load Balancer
D. TCP Proxy Load Balancer

## Question 6
Your company wants to lift-and-shift VMware virtual machines from their on-premises datacenter directly into Compute Engine with minimal configuration changes. Which tool should you use?
A. Migrate to Virtual Machines (formerly Migrate for Compute Engine)
B. Storage Transfer Service
C. BigQuery Data Transfer Service
D. Cloud Build

## Question 7
You need to execute a lightweight Python script that resizes images. It should run automatically every time a user uploads an image to a Cloud Storage bucket. Which compute service minimizes operational overhead?
A. Compute Engine VM with a cron job
B. Cloud Run
C. Cloud Functions
D. Google Kubernetes Engine (GKE)

## Question 8
Which `gcloud` command creates a new Cloud Storage bucket named 'my-app-assets' in the 'us-central1' region?
A. gcloud storage buckets create gs://my-app-assets --location=us-central1
B. gcloud compute buckets make gs://my-app-assets --region=us-central1
C. gcloud create bucket my-app-assets in us-central1
D. gcloud s3 create gs://my-app-assets

## Question 9
You have an application running on your local laptop that needs to connect to a private Cloud SQL instance in Google Cloud. You do not want to manage SSL certificates manually. What is the easiest way to connect securely?
A. Configure a Site-to-Site VPN to your house.
B. Use the Cloud SQL Auth Proxy.
C. Open port 3306 to the public internet.
D. Deploy a NAT Gateway.

## Question 10
You are launching a Compute Engine VM for a specialized workload that requires exactly 5 vCPUs and 12 GB of RAM. None of the predefined machine types match this. What should you do?
A. Launch an e2-standard-4 (4 vCPUs) and overcommit the memory.
B. Launch an e2-standard-8 (8 vCPUs) to ensure you have enough resources.
C. Create a custom machine type during VM creation specifying 5 vCPUs and 12 GB RAM.
D. Deploy the workload to App Engine.

## Question 11
You have a Managed Instance Group (MIG) pulling messages from a Cloud Pub/Sub topic. Sometimes there is a massive spike in messages, and the current VMs cannot process them fast enough. How should you scale the MIG?
A. Configure autoscaling based on CPU utilization.
B. Configure autoscaling based on a Cloud Monitoring custom metric representing the Pub/Sub queue length.
C. Manually increase the MIG size every morning.
D. Change the machine type to a larger instance.

## Question 12
You want to deploy an identical infrastructure stack (VPCs, VMs, Databases) across three different Google Cloud projects. You want to manage this configuration as code. Which tool should you use?
A. Cloud Build
B. Google Cloud Console
C. Terraform
D. Cloud Source Repositories

## Question 13
Your industry regulations require you to retain all Cloud Logging data for 7 years. Cloud Logging's default retention is only 30 to 400 days depending on the log type. What should you do?
A. Manually screenshot the logs every month.
B. Create a Log Sink to export logs to a Cloud Storage bucket with a 7-year lifecycle policy.
C. Submit a support ticket to Google to increase Logging retention to 7 years.
D. Export the logs to a Compute Engine persistent disk.

## Question 14
You attempt to create a new Compute Engine instance, but you receive an error: 'Quota exceeded for quota metric In-use IP addresses'. How do you resolve this?
A. Delete unused instances or static IPs in the region, or request a quota increase in the IAM & Admin console.
B. Change the zone of the deployment.
C. Switch to a different Google account.
D. Enable the Compute Engine API.

## Question 15
Your Compute Engine Linux VM is running out of disk space on its boot persistent disk. You need to increase the disk size without deleting the VM. What is the correct procedure?
A. You cannot resize a boot disk; you must delete the VM and recreate it.
B. Resize the disk in the Google Cloud Console, then restart the VM to apply changes.
C. Resize the disk in the Google Cloud Console, then run OS-level commands (e.g., resize2fs) to expand the file system.
D. Create a second disk and merge them using LVM.

## Question 16
You need to perform maintenance on a specific worker node in your GKE cluster. You want to gracefully evict all running pods from that node and prevent new ones from being scheduled there. Which command do you use?
A. gcloud compute instances stop [NODE_NAME]
B. kubectl delete node [NODE_NAME]
C. kubectl drain [NODE_NAME]
D. kubectl cordon [NODE_NAME]

## Question 17
When assigning IAM roles to users, why does Google recommend avoiding Primitive Roles (Owner, Editor, Viewer)?
A. Primitive roles cost more money.
B. Primitive roles do not apply to custom projects.
C. Primitive roles violate the principle of least privilege by granting overly broad access across almost all Google Cloud services.
D. Primitive roles cannot be assigned to service accounts.

## Question 18
Your public-facing application is experiencing a Distributed Denial of Service (DDoS) attack. Which Google Cloud service provides native protection and allows you to create Web Application Firewall (WAF) rules?
A. Cloud NAT
B. Cloud Armor
C. VPC Service Controls
D. Identity-Aware Proxy (IAP)

## Question 19
You created a Service Account for an external application. You need to provide the application with the credentials. What is the correct action?
A. Assign a password to the service account in the console.
B. Generate a JSON key for the Service Account and download it.
C. Provide the application with your personal Google username and password.
D. Service Accounts do not require authentication.

## Question 20
You have two VPC networks in your organization: 'vpc-frontend' and 'vpc-backend'. You need VMs in the frontend VPC to communicate with VMs in the backend VPC using internal IP addresses. What should you do?
A. Create a VPC Network Peering connection between the two VPCs.
B. Assign public IPs to all VMs.
C. Place all VMs in the same subnet.
D. Configure a Cloud VPN tunnel between the two VPCs.

---
# Answer Key

### Question 1
**Correct Answer: B**

**Why B is correct:**
Folders are designed precisely for this: they sit below the Organization and above Projects, allowing you to group projects logically (by department) and apply IAM/Org policies inherited by all projects within.

**Why A is incorrect:**
The Organization node is the top-level root for the entire company, not for individual departments.

**Why C is incorrect:**
'Workspaces' is not a Google Cloud resource hierarchy node.

**Why D is incorrect:**
Billing Accounts handle money, not policy inheritance and structural grouping of projects.

### Question 2
**Correct Answer: C**

**Why C is correct:**
When you configure billing export, a specific Google-managed service account (e.g., billing-export-bigquery@...) is used in the background to write the data. This account must be granted permission to edit the dataset.

**Why A is incorrect:**
Your personal account does not write the automated daily logs; Google's system does.

**Why B is incorrect:**
The Compute Engine service account runs VM workloads, it has nothing to do with billing exports.

**Why D is incorrect:**
While the Project Owner can edit the dataset, it does not give the billing system itself the permission to write.

### Question 3
**Correct Answer: B**

**Why B is correct:**
The correct command to update the installed SDK tools to the latest version is 'gcloud components update'.

**Why A is incorrect:**
There is no 'gcloud update all' command.

**Why C is incorrect:**
'gcloud config' manages local properties, not the binary versions.

**Why D is incorrect:**
'gcloud upgrade' is an invalid syntax.

### Question 4
**Correct Answer: A**

**Why A is correct:**
Cloud SQL is a fully managed relational database optimized for ACID-compliant, OLTP (Online Transaction Processing) workloads up to several terabytes, perfect for a 500GB banking app.

**Why B is incorrect:**
BigQuery is an OLAP (analytics) data warehouse, not designed for high-frequency transactional updates.

**Why C is incorrect:**
Cloud Storage is for unstructured files, not structured transactional rows.

**Why D is incorrect:**
Dataproc is for Hadoop/Spark big data processing, not serving transactional database reads/writes.

### Question 5
**Correct Answer: B**

**Why B is correct:**
The External Network Load Balancer operates at Layer 4 and supports balancing TCP, UDP, and ESP traffic.

**Why A is incorrect:**
HTTP(S) load balancers operate strictly at Layer 7 and only support HTTP/HTTPS/HTTP2 protocols.

**Why C is incorrect:**
Internal HTTP(S) load balancers only support internal HTTP/HTTPS.

**Why D is incorrect:**
The TCP proxy only handles TCP traffic, not UDP.

### Question 6
**Correct Answer: A**

**Why A is correct:**
Migrate to Virtual Machines is specifically designed to stream and convert on-premises VMs (VMware, AWS, Azure) directly into native Compute Engine instances.

**Why B is incorrect:**
Storage Transfer Service moves files/objects between buckets, not block storage VMs.

**Why C is incorrect:**
BigQuery DTS moves data into a data warehouse, not VMs.

**Why D is incorrect:**
Cloud Build is a CI/CD pipeline tool, not a migration appliance.

### Question 7
**Correct Answer: C**

**Why C is correct:**
Cloud Functions is a Functions-as-a-Service (FaaS) product that lets you deploy raw Python code directly and natively attaches to Cloud Storage event triggers with zero infrastructure management.

**Why A is incorrect:**
A VM with a cron job requires OS patching, continuous cost, and manual polling scripts.

**Why B is incorrect:**
While Cloud Run is serverless, it requires packaging the code into a Docker container and configuring Eventarc.

**Why D is incorrect:**
GKE requires managing a cluster, which is immense operational overhead for a simple script.

### Question 8
**Correct Answer: A**

**Why A is correct:**
The modern, correct CLI command to create a bucket is 'gcloud storage buckets create gs://[BUCKET_NAME] --location=[LOCATION]'. (Alternatively, 'gsutil mb -l us-central1 gs://my-app-assets').

**Why B is incorrect:**
Buckets are not under the 'compute' API group.

**Why C is incorrect:**
The syntax 'gcloud create bucket' is invalid.

**Why D is incorrect:**
'gcloud s3' is not a valid command (S3 is AWS).

### Question 9
**Correct Answer: B**

**Why B is correct:**
The Cloud SQL Auth Proxy is a local tool you run that automatically handles secure, encrypted authentication with the Cloud SQL instance using your gcloud credentials, bypassing the need for manual SSL certs or IP allowlisting.

**Why A is incorrect:**
A VPN to a personal laptop is overkill and operationally complex.

**Why C is incorrect:**
Opening port 3306 to the internet is a catastrophic security risk.

**Why D is incorrect:**
A NAT gateway handles outbound traffic from GCP, not inbound connections to databases.

### Question 10
**Correct Answer: C**

**Why C is correct:**
Google Cloud allows you to define Custom Machine Types, meaning you can specify the exact number of vCPUs and amount of memory your workload needs, optimizing cost.

**Why A is incorrect:**
Overcommitting on a smaller instance will degrade performance and throttle the workload.

**Why B is incorrect:**
Launching an oversized predefined machine type wastes money on unused vCPUs and RAM.

**Why D is incorrect:**
App Engine doesn't allow granular vCPU/RAM hardware specifications like Compute Engine.

### Question 11
**Correct Answer: B**

**Why B is correct:**
Google Cloud allows MIGs to autoscale based on custom metrics. Scaling based on the exact number of undelivered messages in Pub/Sub ensures the MIG scales up exactly when the backlog grows, and down when it clears.

**Why A is incorrect:**
CPU utilization might not accurately reflect the backlog of messages waiting in the queue; VMs might be waiting on I/O, not maxing CPU.

**Why C is incorrect:**
Manual scaling defeats the purpose of cloud automation and cannot react to unpredictable spikes.

**Why D is incorrect:**
Vertical scaling (larger instances) requires downtime and doesn't solve dynamic, unpredictable load spikes as well as horizontal autoscaling.

### Question 12
**Correct Answer: C**

**Why C is correct:**
Terraform (and Google Cloud Deployment Manager) is an Infrastructure as Code (IaC) tool that allows you to write declarative configuration files to predictably provision and manage infrastructure across environments.

**Why A is incorrect:**
Cloud Build executes tasks, it does not natively track infrastructure state.

**Why B is incorrect:**
The Console is a manual GUI, which is the exact opposite of Infrastructure as Code.

**Why D is incorrect:**
Cloud Source Repositories just stores the code text; it does not deploy or manage infrastructure.

### Question 13
**Correct Answer: B**

**Why B is correct:**
Creating a sink to Cloud Storage is the standard best practice for long-term audit log retention. Cloud Storage is extremely cheap and supports automated lifecycle and retention policies.

**Why A is incorrect:**
Manual screenshots are unsearchable, insecure, and operationally absurd.

**Why C is incorrect:**
Google does not offer 7-year retention natively inside the Cloud Logging backend; you must export them.

**Why D is incorrect:**
Compute Engine disks are block storage and much more expensive and difficult to manage than object storage for archive logs.

### Question 14
**Correct Answer: A**

**Why A is correct:**
Quotas protect your account from runaway usage. If you hit the regional IP limit, you must free up IPs by deleting idle resources, or request a higher limit via the Quotas page.

**Why B is incorrect:**
Changing the zone within the same region will not help, as IP quotas are generally regional.

**Why C is incorrect:**
Switching accounts fragments your infrastructure and billing.

**Why D is incorrect:**
If you are creating instances, the API is already enabled.

### Question 15
**Correct Answer: C**

**Why C is correct:**
The correct procedure is two steps: 1) Increase the block storage size in the GCP Console/CLI, then 2) SSH into the VM and run file system commands (like growpart and resize2fs) so the OS recognizes the new space.

**Why A is incorrect:**
Compute Engine fully supports live-resizing of persistent disks.

**Why B is incorrect:**
Restarting the VM is not required. Cloud provides the block storage dynamically, but the OS doesn't know about it yet.

**Why D is incorrect:**
Merging disks is complex and unnecessary when native dynamic resizing exists.

### Question 16
**Correct Answer: C**

**Why C is correct:**
'kubectl drain' gracefully cordons the node (prevents new pods) and safely evicts existing pods so they can be rescheduled onto other nodes before you do maintenance.

**Why A is incorrect:**
Stopping the instance forcefully kills pods without warning, causing application errors.

**Why B is incorrect:**
Deleting the node from Kubernetes abruptly terminates it.

**Why D is incorrect:**
'kubectl cordon' only prevents new pods from scheduling; it does not evict the currently running ones.

### Question 17
**Correct Answer: C**

**Why C is correct:**
Primitive roles (especially Editor and Owner) grant sweeping, dangerous permissions across every service (Compute, Storage, Network, etc.). Using Predefined roles (e.g., Compute Instance Admin) restricts access strictly to what the user needs, adhering to least privilege.

**Why A is incorrect:**
IAM roles are free; they do not incur costs.

**Why B is incorrect:**
Primitive roles do apply to all projects.

**Why D is incorrect:**
Primitive roles can easily be assigned to service accounts, though it is dangerous.

### Question 18
**Correct Answer: B**

**Why B is correct:**
Cloud Armor is Google's enterprise DDoS protection and WAF service. It attaches to Global Load Balancers to filter malicious traffic, block specific IPs, and mitigate DDoS floods.

**Why A is incorrect:**
Cloud NAT allows outbound internet access for private VMs, it does not block inbound attacks.

**Why C is incorrect:**
VPC Service Controls protect managed APIs from data exfiltration, not applications from DDoS.

**Why D is incorrect:**
IAP is for user identity verification, not raw volumetric DDoS mitigation.

### Question 19
**Correct Answer: B**

**Why B is correct:**
For external applications running outside Google Cloud, you generate a Service Account Key (typically a JSON file). The application uses this file to sign JWTs and authenticate to Google APIs.

**Why A is incorrect:**
Service accounts do not use human passwords.

**Why C is incorrect:**
Using personal credentials for an application is a critical security violation.

**Why D is incorrect:**
All access to Google APIs requires authentication; Service Accounts are identities and must prove who they are using keys.

### Question 20
**Correct Answer: A**

**Why A is correct:**
VPC Network Peering natively connects two VPC networks, allowing traffic to route between their private internal IP spaces securely over Google's backbone.

**Why B is incorrect:**
Assigning public IPs exposes traffic to the internet and incurs higher egress costs.

**Why C is incorrect:**
You cannot place VMs from two different VPCs into the same subnet.

**Why D is incorrect:**
While Cloud VPN works, it is unnecessary overhead and limits bandwidth compared to native VPC Peering.

