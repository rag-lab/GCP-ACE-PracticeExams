# Google Cloud Associate Cloud Engineer - Practice Exam 3

## Question 1
You need to manage a Google Kubernetes Engine (GKE) cluster from your local terminal. Which gcloud command installs the necessary command-line tool?
A. gcloud components install kubectl
B. gcloud install kubernetes
C. gcloud services enable container.googleapis.com
D. gcloud config set container/cluster

## Question 2
You want to see a high-level visual overview of your monthly spending by service (e.g., Compute Engine vs Cloud Storage). Where is the most direct place to view this in the Google Cloud Console?
A. Cloud Monitoring Dashboards
B. Billing Reports page
C. Pricing Calculator
D. IAM & Admin portal

## Question 3
Which command creates a new Google Cloud project named 'my-new-project' via the CLI?
A. gcloud projects create my-new-project
B. gcloud create project my-new-project
C. gcloud init my-new-project
D. gcloud resource-manager projects add my-new-project

## Question 4
You have thousands of images in a Cloud Storage bucket. You want to automatically transition them to the Nearline storage class 30 days after they are created to save money. What should you configure?
A. A Cloud Function triggered on object creation with a 30-day sleep timer.
B. A bucket lifecycle management rule.
C. A Cloud Scheduler cron job that runs gsutil commands.
D. A Pub/Sub topic linked to the bucket.

## Question 5
You have a stateless Node.js application packaged in a Docker container. You want to deploy it to a fully managed environment that scales to zero and only charges you when requests are processing. What is the best choice?
A. Compute Engine
B. Google Kubernetes Engine (GKE)
C. App Engine Flexible
D. Cloud Run

## Question 6
Your IoT application ingests millions of time-series sensor readings per second. The data structure is flat and requires extremely low latency for writes. Which database is the best fit?
A. Cloud SQL
B. Cloud Spanner
C. Cloud Bigtable
D. Firestore

## Question 7
You want to load balance HTTP traffic across a group of Compute Engine instances. The traffic originates from other VMs within the same VPC network, NOT from the internet. Which load balancer should you use?
A. External HTTP(S) Load Balancer
B. Internal HTTP(S) Load Balancer
C. TCP Proxy Load Balancer
D. External Network Load Balancer

## Question 8
You need to distribute user traffic to the closest geographical region running your application to minimize latency. Which feature of the External Global HTTP(S) Load Balancer makes this possible?
A. Cross-region subnets
B. Premium Network Service Tier
C. Cloud Armor integration
D. VPC Peering

## Question 9
You took a snapshot of a persistent disk. You now want to use that snapshot to create a new disk in a different region. Is this possible?
A. No, snapshots are strictly tied to the zone of the original disk.
B. No, snapshots can only be restored to the exact same disk.
C. Yes, snapshots are global resources and can be used to create disks in any region.
D. Yes, but only if you use a regional persistent disk initially.

## Question 10
To increase security, you want to ensure your Cloud SQL database can only be accessed by a specific on-premises IP range. How do you configure this?
A. Create a VPC firewall rule blocking port 3306.
B. Configure Authorized Networks on the Cloud SQL instance.
C. Use Identity-Aware Proxy.
D. Place the database in an isolated project.

## Question 11
You are deploying a GKE cluster and want to ensure the worker nodes do not have public IP addresses to comply with security policies. What should you do?
A. Create a Private GKE cluster.
B. Use a Shared VPC.
C. Delete the default internet gateway.
D. Block all egress traffic in the firewall.

## Question 12
You want to decouple your frontend application from your backend processing service. The frontend should drop messages into a queue, and the backend should process them at its own pace. Which service should you use?
A. Cloud Pub/Sub
B. Cloud Storage
C. Cloud SQL
D. Cloud Dataflow

## Question 13
You want to be alerted if the RAM (memory) usage of a Compute Engine VM exceeds 90%. What must you do first?
A. Create an alert policy in Cloud Monitoring directly; no agent is needed.
B. Install the Ops Agent on the VM.
C. Enable VPC Flow Logs.
D. Install the Cloud Profiler agent.

## Question 14
A user accidentally overwrote a critical file in a Cloud Storage bucket. How could you have ensured the original file was easily recoverable?
A. Enable Object Versioning on the bucket.
B. Use a multi-region storage class.
C. Take daily snapshots of the bucket.
D. Enable Uniform Bucket-Level Access.

## Question 15
A pod in your GKE cluster is crashing continually. How can you view the standard output (stdout) logs of the specific container to diagnose the issue?
A. Use 'gcloud compute instances get-serial-port-output'.
B. Use the 'kubectl logs [POD_NAME]' command.
C. Use 'docker logs' on your local machine.
D. Check the App Engine dashboard.

## Question 16
Your application's traffic has increased 10x, and your Cloud Spanner database is experiencing high latency. How do you resolve this?
A. Change the schema to use fewer columns.
B. Increase the compute capacity (nodes/processing units) of the Spanner instance.
C. Migrate the data to Cloud SQL.
D. Configure read replicas in a different region.

## Question 17
You are creating a VPC firewall rule. Instead of using network tags, you want to apply the rule strictly based on the VM's identity. What should you use as the Target?
A. Target service account
B. Target IP address range
C. Target VPC network
D. Target region

## Question 18
You apply an IAM policy at the Folder level granting 'roles/viewer' to a user. At the Project level (inside the folder), you apply a policy granting 'roles/editor' to the same user. What access does the user have in the project?
A. Only Viewer access, because parent policies restrict child policies.
B. Only Editor access, because child policies override parent policies.
C. Both Viewer and Editor access, because permissions are a union of the hierarchy.
D. No access, because there is a conflict.

## Question 19
An employee has left the company, and you need to immediately revoke their access to Google Cloud. Where is the most effective place to do this?
A. Remove their IAM bindings from every single project manually.
B. Delete or suspend their account in Google Workspace / Cloud Identity.
C. Change their password in the Google Cloud Console.
D. Delete their user profile in the Compute Engine metadata.

## Question 20
Which audit log would tell you who created a new Compute Engine VM instance?
A. Data Access logs
B. System Event logs
C. Admin Activity logs
D. VPC Flow logs

---
# Answer Key

### Question 1
**Correct Answer: A**

**Why A is correct:**
The 'gcloud components install kubectl' command downloads and installs the Kubernetes CLI tool within the Google Cloud SDK environment.

**Why B is incorrect:**
'gcloud install kubernetes' is not a valid gcloud command.

**Why C is incorrect:**
Enabling the container API allows the project to use GKE, but does not install the local CLI tool.

**Why D is incorrect:**
Setting the config updates your local properties, but does not download the actual executable binary.

### Question 2
**Correct Answer: B**

**Why B is correct:**
The Billing Reports page provides built-in, interactive charts visually breaking down costs by service, project, and location.

**Why A is incorrect:**
Cloud Monitoring tracks performance and operational metrics, not financial billing data.

**Why C is incorrect:**
The Pricing Calculator generates future estimates, not charts of current spending.

**Why D is incorrect:**
The IAM portal manages access, not financial dashboards.

### Question 3
**Correct Answer: A**

**Why A is correct:**
The correct syntax in the gcloud CLI to create a project is 'gcloud projects create [PROJECT_ID]'.

**Why B is incorrect:**
'gcloud create project' is syntactically invalid.

**Why C is incorrect:**
'gcloud init' initializes your local configuration, it does not create a new backend project by itself.

**Why D is incorrect:**
'gcloud resource-manager' is not the standard command group for basic project creation.

### Question 4
**Correct Answer: B**

**Why B is correct:**
Object Lifecycle Management natively allows you to define rules to automatically downgrade storage classes or delete objects based on age, without running custom code.

**Why A is incorrect:**
A Cloud Function with a 30-day sleep timer would time out immediately and waste massive compute resources.

**Why C is incorrect:**
A cron job running gsutil is operationally heavy and requires maintaining a separate compute resource.

**Why D is incorrect:**
Pub/Sub only sends notifications; it does not automatically move data classes on a delay.

### Question 5
**Correct Answer: D**

**Why D is correct:**
Cloud Run is a fully managed serverless platform specifically for deploying containers that scales to zero and charges per 100-millisecond increment of request processing.

**Why A is incorrect:**
Compute Engine VMs run continuously and charge you regardless of request volume.

**Why B is incorrect:**
GKE requires running underlying node pools that incur continuous costs and do not scale to absolute zero.

**Why C is incorrect:**
App Engine Flexible uses persistent VMs that do not scale to zero.

### Question 6
**Correct Answer: C**

**Why C is correct:**
Cloud Bigtable is a wide-column NoSQL database specifically engineered for single-digit millisecond latency and massive write throughput, perfect for IoT time-series data.

**Why A is incorrect:**
Cloud SQL is a relational database and will bottleneck trying to write millions of rows per second.

**Why B is incorrect:**
While Cloud Spanner is highly scalable, it is designed for relational data and transactions, making it overkill and too expensive for flat time-series ingestion.

**Why D is incorrect:**
Firestore is designed for document data and mobile/web app state, not massive scale time-series ingestion.

### Question 7
**Correct Answer: B**

**Why B is correct:**
The Internal HTTP(S) Load Balancer routes Layer 7 traffic (HTTP/HTTPS) purely within the private IP space of your VPC, matching the requirement exactly.

**Why A is incorrect:**
External load balancers are designed to distribute traffic originating from the public internet.

**Why C is incorrect:**
A TCP Proxy is for non-HTTP traffic or SSL offloading, and usually external.

**Why D is incorrect:**
An External Network Load Balancer is for Layer 4 traffic from the internet.

### Question 8
**Correct Answer: B**

**Why B is correct:**
The Premium Network Service Tier uses Google's global Anycast IP infrastructure, allowing a single IP address to route traffic to the backend region closest to the user.

**Why A is incorrect:**
Subnets cannot span cross-region in Google Cloud.

**Why C is incorrect:**
Cloud Armor provides DDoS protection and WAF, not global routing.

**Why D is incorrect:**
VPC Peering connects internal networks, it does not route global internet traffic.

### Question 9
**Correct Answer: C**

**Why C is correct:**
Snapshots in Google Cloud are inherently global resources. You can take a snapshot of a disk in us-central1 and use it to instantiate a new disk in europe-west1.

**Why A is incorrect:**
Snapshots are not locked to a specific zone.

**Why B is incorrect:**
Snapshots are backups used to create new disks, not just overwrite the old one.

**Why D is incorrect:**
The original disk's scope (zonal or regional) does not affect the global availability of its snapshot.

### Question 10
**Correct Answer: B**

**Why B is correct:**
Authorized Networks is the native Cloud SQL feature that acts as a firewall, strictly allowing connections only from the IP ranges you specify.

**Why A is incorrect:**
Cloud SQL instances (with public IPs) are not protected by your VPC's firewall rules.

**Why C is incorrect:**
Identity-Aware Proxy is for HTTP/SSH/TCP proxying, not natively for direct Cloud SQL IP whitelisting.

**Why D is incorrect:**
An isolated project does not block network traffic if the instance still has a public IP without authorized networks configured.

### Question 11
**Correct Answer: A**

**Why A is correct:**
A Private GKE cluster provisions nodes with only internal IP addresses, isolating them from direct internet exposure while allowing the control plane to manage them via VPC peering.

**Why B is incorrect:**
A Shared VPC centralizes network management but does not inherently remove public IPs from nodes.

**Why C is incorrect:**
Deleting the internet gateway breaks all outbound internet access for the entire VPC, which might break other workloads.

**Why D is incorrect:**
Blocking all egress traffic does not remove the public IPs from the nodes, it just stops them from sending data out.

### Question 12
**Correct Answer: A**

**Why A is correct:**
Cloud Pub/Sub is a fully managed, scalable messaging queue and event ingestion service perfectly designed for decoupling microservices.

**Why B is incorrect:**
Cloud Storage is for large file storage, not low-latency message queuing.

**Why C is incorrect:**
Cloud SQL is a relational database, not an asynchronous message broker.

**Why D is incorrect:**
Dataflow is for complex data transformation pipelines, not simple message queuing and decoupling.

### Question 13
**Correct Answer: B**

**Why B is correct:**
You must install the Ops Agent (or legacy Monitoring agent) inside the guest OS to collect internal memory and process metrics before you can alert on them.

**Why A is incorrect:**
Google Cloud Monitoring natively collects CPU, network, and disk metrics from the hypervisor. It cannot see inside the OS to monitor RAM usage by default.

**Why C is incorrect:**
VPC Flow Logs only track network packet headers.

**Why D is incorrect:**
Cloud Profiler analyzes code execution efficiency, not basic system RAM utilization.

### Question 14
**Correct Answer: A**

**Why A is correct:**
Enabling Object Versioning forces Cloud Storage to keep a historical copy of an object every time it is overwritten or deleted, allowing instant recovery.

**Why B is incorrect:**
Multi-region storage protects against datacenter failures, not user application errors (overwrites replicate instantly).

**Why C is incorrect:**
Cloud Storage does not support 'snapshots' like block storage disks do.

**Why D is incorrect:**
Uniform Bucket-Level Access controls IAM permissions; it does not backup data.

### Question 15
**Correct Answer: B**

**Why B is correct:**
The native and most direct way to view container logs in a Kubernetes cluster is using the 'kubectl logs' command targeting the pod.

**Why A is incorrect:**
The serial port output is for the underlying VM OS, not the container running inside Kubernetes.

**Why C is incorrect:**
'docker logs' only works if you are SSH'd directly into the specific node running the pod, which is an anti-pattern in GKE.

**Why D is incorrect:**
App Engine dashboards do not display GKE pod logs.

### Question 16
**Correct Answer: B**

**Why B is correct:**
Cloud Spanner scales horizontally and transparently; you simply increase the compute capacity (nodes) in the console, and it distributes the load automatically to reduce latency.

**Why A is incorrect:**
Changing the schema requires heavy application rewrites and may not solve raw capacity issues.

**Why C is incorrect:**
Migrating to Cloud SQL is a downgrade in horizontal scalability and an extreme architectural change.

**Why D is incorrect:**
Read replicas help read latency, but adding Spanner compute capacity handles both read and write scale in the current region instantly.

### Question 17
**Correct Answer: A**

**Why A is correct:**
Targeting by Service Account ties the firewall rule to the IAM identity attached to the VM, offering a more secure, spoof-proof perimeter than simple text tags.

**Why B is incorrect:**
IP address ranges are used for Sources/Destinations, but 'Target' defines which VMs the rule applies to.

**Why C is incorrect:**
You cannot set a whole VPC as a target in the rule parameters; rules exist inside the VPC.

**Why D is incorrect:**
Rules are applied to instances, not to entire regions abstractly.

### Question 18
**Correct Answer: C**

**Why C is correct:**
IAM effective policy is the union of all policies applied directly and inherited from ancestors. The user inherits Viewer from the Folder and explicitly gets Editor at the Project, so they have both.

**Why A is incorrect:**
Google Cloud IAM does not allow parent policies to restrict child permissions (unless using Organization Policies/Deny rules).

**Why B is incorrect:**
Child policies do not override or revoke parent policies.

**Why D is incorrect:**
Conflicts do not occur; permissions strictly add up.

### Question 19
**Correct Answer: B**

**Why B is correct:**
Google Cloud identity is managed centrally by Google Workspace or Cloud Identity. Suspending the user there instantly invalidates their session and revokes access to all GCP resources globally.

**Why A is incorrect:**
Removing bindings manually across dozens of projects is slow and risks missing an assignment.

**Why C is incorrect:**
You cannot change user passwords directly in the Google Cloud IAM console; it redirects to Identity.

**Why D is incorrect:**
Compute Engine metadata manages SSH keys, not console or API IAM access.

### Question 20
**Correct Answer: C**

**Why C is correct:**
Admin Activity logs record all actions that modify the configuration or metadata of resources, such as creating, deleting, or updating a VM.

**Why A is incorrect:**
Data Access logs track who read data (e.g., querying a BigQuery table), not infrastructure creation.

**Why B is incorrect:**
System Event logs track actions taken by Google systems on your behalf (e.g., a live migration).

**Why D is incorrect:**
VPC Flow logs track network packets, not API calls.

