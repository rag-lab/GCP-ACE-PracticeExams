# Google Cloud Associate Cloud Engineer - Practice Exam 2

## Question 1
You are tasked with ensuring a newly created project is billed to the company's central account. What must you do?
A. Add the project to a shared VPC.
B. Enable the Compute Engine API in the project.
C. Link the project to the central Cloud Billing account.
D. Assign the Project Owner role to the finance team.

## Question 2
You are on a public computer without administrative rights and need to immediately run a `kubectl` command against your GKE cluster. What is the easiest way to do this?
A. Download and install the Google Cloud CLI executable.
B. Use Google Cloud Shell from the web console.
C. Download the Kubernetes binary and configure kubeconfig manually.
D. SSH into a Compute Engine VM and run the command.

## Question 3
A team member needs to view billing reports and set up budget alerts, but should not be able to modify project resources or link/unlink projects to the billing account. Which role should you grant them?
A. roles/billing.admin
B. roles/billing.user
C. roles/billing.viewer
D. roles/billing.costsManager

## Question 4
Your company is migrating a large on-premises data warehouse to BigQuery. You need to estimate the monthly querying and storage costs before the migration. Which tool is most appropriate?
A. Google Cloud Pricing Calculator
B. Cloud Billing Reports
C. BigQuery Data Transfer Service
D. Cost Table Report

## Question 5
Your on-premises data center needs a dedicated, highly available, low-latency private connection to Google Cloud. The required bandwidth is 10 Gbps. Which connectivity option should you choose?
A. Cloud VPN
B. Dedicated Interconnect
C. Partner Interconnect
D. VPC Peering

## Question 6
You are designing a global e-commerce application. You need a highly available, horizontally scalable relational database that supports strong consistency across multiple regions. Which service should you choose?
A. Cloud SQL
B. Cloud Spanner
C. Cloud Bigtable
D. Firestore

## Question 7
You are planning a GKE cluster deployment. Some of your pods require high-performance GPUs, while others are standard web frontends. How should you structure your cluster to optimize costs?
A. Create a single cluster with GPU nodes and deploy all pods to it.
B. Create two separate GKE clusters, one for GPUs and one for frontends.
C. Create a single cluster with multiple node pools (one standard, one with GPUs) and use node taints/tolerations.
D. Deploy the web frontends to Cloud Run and the GPU workloads to GKE.

## Question 8
You need to deploy a Python application that uses a custom system-level binary dependency (C++ library). The application handles variable web traffic. Which App Engine environment should you use?
A. App Engine Standard
B. App Engine Flexible
C. App Engine Serverless
D. Cloud Functions

## Question 9
You are creating a Cloud Storage bucket that will store confidential HR documents. You want to ensure that no one can accidentally make a single object within the bucket public via object-level ACLs. What should you do?
A. Set the bucket's default storage class to Private.
B. Enable Uniform Bucket-Level Access.
C. Create an IAM condition that blocks the 'allUsers' identity.
D. Encrypt the bucket using a Customer-Supplied Encryption Key (CSEK).

## Question 10
You want a Compute Engine instance to automatically install the Apache web server software every time it boots up. Where should you place the installation script?
A. In the metadata under the 'startup-script' key.
B. In a Cloud Storage bucket linked to the VM.
C. In the VM's custom image payload.
D. In a Cloud Function triggered by VM creation.

## Question 11
You have deployed a web server on a Compute Engine VM. The VM has an external IP address, but you cannot reach the website from your browser. What is the most likely cause?
A. The VM is in the wrong region.
B. There is no VPC firewall rule allowing ingress traffic on port 80/443.
C. The external IP address is ephemeral instead of static.
D. You need to configure Cloud NAT.

## Question 12
You want to automatically trigger a data processing script whenever a new image file is uploaded to a specific Cloud Storage bucket. Which compute service is best suited for this event-driven task?
A. App Engine
B. Compute Engine
C. Cloud Functions
D. Google Kubernetes Engine (GKE)

## Question 13
You need to ensure your external-facing application is responding to user requests globally. If the application goes down, you want to be alerted immediately. What should you configure?
A. A Cloud Logging sink
B. An Uptime Check in Cloud Monitoring
C. A VPC Flow Log
D. A Compute Engine health check

## Question 14
Your Compute Engine Linux instance has become unresponsive and you cannot SSH into it. You need to view the boot logs to diagnose a potential kernel panic. What feature should you use?
A. VPC Flow Logs
B. Identity-Aware Proxy (IAP)
C. The VM's Serial Port Console
D. Cloud Trace

## Question 15
A Managed Instance Group (MIG) is continually creating and deleting the same instance. What is the most likely cause of this 'flapping' behavior?
A. The MIG's target size is set to zero.
B. The instance is failing the autohealing health check continuously.
C. The underlying subnet has run out of IP addresses.
D. The billing account is depleted.

## Question 16
You are troubleshooting an application and need to view only the 'Error' and 'Critical' messages generated by it in Cloud Logging. How do you achieve this?
A. Export the logs to BigQuery and write a SQL query.
B. Use the Logs Explorer and set the Severity filter to 'Error' or higher.
C. Change the application code to only write error logs.
D. Disable Admin Activity logs.

## Question 17
You need to grant a service account the ability to read objects in a Cloud Storage bucket, but it must not be able to view the bucket's IAM policies or list other buckets in the project. Which role provides the principle of least privilege?
A. roles/storage.admin
B. roles/storage.objectAdmin
C. roles/storage.objectViewer
D. roles/viewer

## Question 18
Your company requires that financial documents stored in Cloud Storage cannot be deleted or modified by anyone, including administrators, for exactly 5 years. What should you configure?
A. A Bucket Lock with a retention policy
B. An IAM deny policy on the delete permission
C. Object Versioning
D. A Cloud Function that restores deleted files

## Question 19
You have an on-premises application that needs to authenticate to Google Cloud APIs using a Service Account. How should you securely manage the authentication credential?
A. Hardcode the Service Account JSON key directly in the application's source code.
B. Upload the JSON key to a public GitHub repository.
C. Generate a Service Account JSON key, store it securely using a secrets manager, and rotate it regularly.
D. Create an external user account and use a password.

## Question 20
You created a new VPC network and launched a Compute Engine instance within it. Without creating any firewall rules, what traffic is allowed by default?
A. All ingress and all egress traffic.
B. No ingress traffic and all egress traffic.
C. All ingress traffic and no egress traffic.
D. No ingress traffic and no egress traffic.

---
# Answer Key

### Question 1
**Correct Answer: C**

**Why C is correct:**
A project must be explicitly linked to a valid Cloud Billing account for resources to be provisioned and billed correctly.

**Why A is incorrect:**
A Shared VPC connects networks, it does not handle financial billing routing.

**Why B is incorrect:**
Enabling APIs incurs costs but does not define who pays for them.

**Why D is incorrect:**
Assigning IAM roles grants access but does not link the actual financial instrument to the project.

### Question 2
**Correct Answer: B**

**Why B is correct:**
Cloud Shell provides a temporary, browser-based Linux environment with gcloud and kubectl pre-installed and pre-authenticated.

**Why A is incorrect:**
Installing the CLI requires administrative privileges on the machine, which you do not have.

**Why C is incorrect:**
Downloading binaries manually still requires administrative rights and complex configuration.

**Why D is incorrect:**
SSHing into a VM requires setting up the VM first, which is slower than just opening Cloud Shell.

### Question 3
**Correct Answer: D**

**Why D is correct:**
Wait, Cost Manager is roles/billing.costsManager. Viewer cannot create budgets. So Costs Manager is correct.

**Why A is incorrect:**
Billing Admin can link/unlink projects and manage the account entirely, which violates the restriction.

**Why B is incorrect:**
Billing User only allows a user to link projects to the billing account, not view overall account reports.

**Why C is incorrect:**
Billing Viewer allows viewing costs but not setting up budgets. Wait, the costsManager allows budgets. Actually, the standard roles are Billing Account Administrator, Viewer, Costs Manager. Let's correct: roles/billing.costsManager is the exact role for viewing costs and managing budgets without linking projects.

### Question 4
**Correct Answer: A**

**Why A is correct:**
The Google Cloud Pricing Calculator allows you to input expected storage amounts and query volumes to generate a reliable pre-deployment estimate.

**Why B is incorrect:**
Cloud Billing Reports only show historical data for resources already deployed.

**Why C is incorrect:**
Data Transfer Service moves data; it does not calculate financial estimates.

**Why D is incorrect:**
The Cost Table Report is a detailed invoice of past usage.

### Question 5
**Correct Answer: B**

**Why B is correct:**
Dedicated Interconnect provides a direct, physical 10 Gbps or 100 Gbps connection to Google's edge, bypassing the public internet.

**Why A is incorrect:**
Cloud VPN routes over the public internet and maxes out at ~3 Gbps per tunnel, which is insufficient.

**Why C is incorrect:**
Partner Interconnect is used when you cannot physically reach a Google edge facility and usually offers lower sub-rate bandwidths.

**Why D is incorrect:**
VPC Peering connects two Google Cloud VPCs together, not an on-premises network to Google Cloud.

### Question 6
**Correct Answer: B**

**Why B is correct:**
Cloud Spanner is a globally distributed, horizontally scalable relational database with strong consistency, fitting the requirements exactly.

**Why A is incorrect:**
Cloud SQL is a regional relational database and does not scale horizontally for global write consistency.

**Why C is incorrect:**
Cloud Bigtable is a NoSQL wide-column store, not a relational database.

**Why D is incorrect:**
Firestore is a NoSQL document database, not a relational database.

### Question 7
**Correct Answer: C**

**Why C is correct:**
Using multiple node pools within one cluster allows you to provision specific hardware (GPUs) only where needed, using Kubernetes scheduling features to isolate workloads optimally.

**Why A is incorrect:**
Running standard web pods on expensive GPU nodes wastes money and resources.

**Why B is incorrect:**
Creating two separate clusters increases management overhead and control plane complexity.

**Why D is incorrect:**
Splitting the app across platforms (GKE and Cloud Run) complicates architecture unnecessarily when GKE can handle both natively.

### Question 8
**Correct Answer: B**

**Why B is correct:**
App Engine Flexible runs applications within Docker containers on Compute Engine VMs, allowing you to install custom system-level binaries and libraries.

**Why A is incorrect:**
App Engine Standard runs in heavily sandboxed environments and does not allow arbitrary system-level OS binary installations.

**Why C is incorrect:**
'App Engine Serverless' is not a specific product name.

**Why D is incorrect:**
Cloud Functions are for single-purpose functions, not complex web applications with custom OS binaries.

### Question 9
**Correct Answer: B**

**Why B is correct:**
Uniform Bucket-Level Access disables all individual object ACLs and forces all access control to be managed exclusively by bucket-level IAM policies, preventing accidental public objects.

**Why A is incorrect:**
Storage classes (Standard, Nearline, etc.) dictate pricing and availability, not security or ACLs.

**Why C is incorrect:**
IAM conditions can restrict access but do not prevent someone from using legacy ACLs if they are left enabled.

**Why D is incorrect:**
Encryption protects data at rest; it does not prevent someone with permissions from accidentally changing an object's ACL to public.

### Question 10
**Correct Answer: A**

**Why A is correct:**
Compute Engine natively supports running scripts during the boot process by placing the script in the VM's metadata under the 'startup-script' key.

**Why B is incorrect:**
While a script could be stored in a bucket, the VM still needs a 'startup-script' metadata entry to know to fetch and execute it on boot.

**Why C is incorrect:**
A custom image is static; if the Apache installation steps change, you'd have to rebuild the image, whereas a script is dynamic.

**Why D is incorrect:**
Cloud Functions cannot natively SSH into a booting VM to run local installation commands easily.

### Question 11
**Correct Answer: B**

**Why B is correct:**
Google Cloud VPCs have an implicit 'deny all' ingress rule. You must explicitly create a firewall rule allowing traffic on port 80 (HTTP) or 443 (HTTPS) to reach the VM.

**Why A is incorrect:**
Region placement does not block global internet traffic by default if routing and firewalls are correct.

**Why C is incorrect:**
Ephemeral IP addresses are fully routable from the internet; they just change upon VM recreation.

**Why D is incorrect:**
Cloud NAT is used to give VMs without external IPs access to the internet, but this VM already has an external IP.

### Question 12
**Correct Answer: C**

**Why C is correct:**
Cloud Functions are explicitly designed for event-driven architectures and integrate natively with Cloud Storage triggers to run code instantly upon file upload.

**Why A is incorrect:**
App Engine is designed for HTTP-driven web applications, not native background event processing from Storage buckets.

**Why B is incorrect:**
Compute Engine requires a persistent VM polling the bucket or running a heavy Pub/Sub listener, which is inefficient and costly.

**Why D is incorrect:**
GKE requires managing a cluster and configuring complex Eventarc/Pub-Sub adapters to achieve what Cloud Functions do natively.

### Question 13
**Correct Answer: B**

**Why B is correct:**
An Uptime Check actively sends requests to your application from multiple global locations at regular intervals and triggers alerts if it fails to respond.

**Why A is incorrect:**
Cloud Logging sinks route log data; they do not actively probe endpoints for availability.

**Why C is incorrect:**
VPC Flow Logs record network packet metadata; they do not check application-layer health.

**Why D is incorrect:**
Compute Engine health checks are used by Load Balancers and MIGs to route traffic, but they do not natively send global uptime alerts directly to administrators.

### Question 14
**Correct Answer: C**

**Why C is correct:**
The Serial Port Console allows you to interact with the VM's basic I/O and view raw boot loader and kernel messages even when the network or SSH daemon is broken.

**Why A is incorrect:**
VPC Flow Logs show network traffic, not internal OS boot logs or kernel errors.

**Why B is incorrect:**
IAP provides secure SSH access, but if the OS is unresponsive, SSH via IAP will also fail.

**Why D is incorrect:**
Cloud Trace monitors application latency, not OS-level boot issues.

### Question 15
**Correct Answer: B**

**Why B is correct:**
If the application inside the VM is crashing or failing to respond to the health check ping, the autohealer will mistakenly think the VM is dead and recreate it, causing a continuous loop.

**Why A is incorrect:**
If the target size was zero, the MIG would delete the instance and stop; it would not recreate it.

**Why C is incorrect:**
If the subnet was out of IPs, the creation would fail immediately and log an error, rather than successfully creating and deleting.

**Why D is incorrect:**
If billing was depleted, resource creation would be blocked entirely.

### Question 16
**Correct Answer: B**

**Why B is correct:**
The Logs Explorer natively includes a Severity filter dropdown, allowing you to instantly isolate Error, Critical, Alert, and Emergency logs.

**Why A is incorrect:**
While BigQuery works, it is unnecessary overhead when you just want to view the logs immediately in the console.

**Why C is incorrect:**
Changing application code removes valuable Info/Debug logs that might be needed later.

**Why D is incorrect:**
Admin Activity logs are unrelated to application-level severity logs.

### Question 17
**Correct Answer: C**

**Why C is correct:**
Object Viewer grants read-only access to objects inside a bucket without granting bucket-level configuration or listing permissions, perfectly matching the requirement.

**Why A is incorrect:**
Storage Admin grants full control over buckets and objects, including IAM policies.

**Why B is incorrect:**
Object Admin allows creation, deletion, and modification of objects, which exceeds the requirement to only 'read' objects.

**Why D is incorrect:**
The basic Viewer role grants read access to almost all resources across the entire project, vastly violating least privilege.

### Question 18
**Correct Answer: A**

**Why A is correct:**
A Bucket Lock with a retention policy strictly enforces WORM (Write Once, Read Many) compliance. Once locked, no one can delete or modify the objects until the time expires.

**Why B is incorrect:**
IAM deny policies can be removed by users with IAM admin rights, breaking compliance.

**Why C is incorrect:**
Object Versioning keeps old versions but does not prevent users from permanently deleting all versions.

**Why D is incorrect:**
A Cloud Function restoring files is a reactive, fragile workaround, not a guaranteed compliance mechanism.

### Question 19
**Correct Answer: C**

**Why C is correct:**
Generating a key, storing it in a vault/secret manager, and rotating it is the standard best practice for external authenticating applications.

**Why A is incorrect:**
Hardcoding keys in source code is a major security risk as code is often shared or compromised.

**Why B is incorrect:**
Uploading to a public repo exposes the key to the internet, leading to immediate account compromise.

**Why D is incorrect:**
Service Accounts use keys, not passwords; you should not create fake user accounts for automated applications.

### Question 20
**Correct Answer: B**

**Why B is correct:**
Every VPC network has two implied firewall rules: an implied deny-all ingress rule (blocking incoming traffic) and an implied allow-all egress rule (allowing outgoing traffic to the internet or other resources).

**Why A is incorrect:**
VPCs do not allow all ingress by default for security reasons.

**Why C is incorrect:**
Allowing all ingress is factually incorrect.

**Why D is incorrect:**
Blocking all egress is factually incorrect; outbound internet access is allowed by default.

