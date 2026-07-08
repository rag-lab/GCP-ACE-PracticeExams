# Google Cloud Associate Cloud Engineer - Practice Exam 4

## Question 1
You have multiple Google Cloud accounts (personal and work) configured in your local `gcloud` CLI. How do you switch the active account to your work email?
A. gcloud auth login
B. gcloud config set account [WORK_EMAIL]
C. gcloud init
D. gcloud auth application-default login

## Question 2
Your development team keeps forgetting to turn off expensive VMs on weekends. You want to automatically stop all VMs in the 'dev' project when the monthly budget exceeds $500. How should you architect this?
A. Set a budget limit to 'Stop Resources' in the Billing Console.
B. Connect the budget to a Pub/Sub topic that triggers a Cloud Function to stop the VMs.
C. Use Cloud Scheduler to delete the billing account every Friday.
D. Create an IAM deny policy when costs are high.

## Question 3
You are tired of specifying `--region=us-east1` and `--zone=us-east1-b` every time you create a VM via the CLI. How can you set these as defaults?
A. Set the 'compute/region' and 'compute/zone' properties using 'gcloud config set'.
B. Modify the VPC network's default region.
C. Create a bash alias for 'gcloud'.
D. Add a startup script to all VMs.

## Question 4
You need to store petabytes of backup data for a disaster recovery scenario. The data must be retained for compliance but is practically never accessed. You need the absolute cheapest storage possible. Which class is best?
A. Standard
B. Nearline
C. Coldline
D. Archive

## Question 5
Your team wants to adopt CI/CD. You need a Google Cloud-native service that can execute builds in Docker containers, run tests, and push images to Artifact Registry. What service should you use?
A. Compute Engine
B. App Engine
C. Cloud Build
D. Cloud Deploy

## Question 6
You are designing a global network topology. Your VMs in Europe need to communicate via private IPs with your VMs in Asia. How should you design the VPC?
A. Create two separate VPCs and connect them with Cloud VPN.
B. Create one VPC network, place one subnet in a Europe region, and another subnet in an Asia region.
C. Create a Shared VPC in Europe and peer it with a VPC in Asia.
D. Purchase a Dedicated Interconnect between Europe and Asia.

## Question 7
You have a tightly coupled High Performance Computing (HPC) workload that takes 5 days to complete. If any single node fails, the entire calculation must restart. Should you use Preemptible/Spot VMs?
A. Yes, because they provide up to 80% discount.
B. Yes, because HPC workloads require fast CPUs.
C. No, because Preemptible VMs can be terminated at any time, ruining the 5-day calculation.
D. No, because Preemptible VMs do not support custom machine types.

## Question 8
You want to create a Managed Instance Group (MIG). What resource must you create first to define the machine type, boot disk, and network interfaces for the instances?
A. A Snapshot
B. An Instance Template
C. A Custom Image
D. A Target Pool

## Question 9
Multiple Compute Engine VMs need concurrent, POSIX-compliant read and write access to a shared file system. Which storage solution should you use?
A. Persistent Disk (Standard)
B. Cloud Storage
C. Filestore
D. Local SSD

## Question 10
You have built a Docker image and want to deploy it to Cloud Run. Where must the container image be stored so Cloud Run can access and deploy it?
A. Cloud Storage
B. Google Drive
C. Artifact Registry (or Container Registry)
D. Compute Engine metadata

## Question 11
You provisioned a Compute Engine VM with an ephemeral external IP. You configured DNS to point to this IP. After a restart, the DNS record is broken because the VM's IP changed. How do you prevent this permanently?
A. Reserve a static external IP address and assign it to the VM.
B. Update the DNS record programmatically every time the VM boots.
C. Create a load balancer.
D. Use a private IP address instead.

## Question 12
You have an internal App Engine application used by your HR team. You want to restrict access so that only employees with a valid company Google Workspace account can reach the app, without writing custom authentication code. What should you use?
A. Cloud VPN
B. Identity-Aware Proxy (IAP)
C. VPC Service Controls
D. Cloud Armor

## Question 13
Your application occasionally throws unhandled exceptions that crash the process. You want a centralized dashboard that aggregates these crash stack traces and alerts developers. Which service is designed for this?
A. Cloud Trace
B. Cloud Logging
C. Error Reporting
D. Cloud Profiler

## Question 14
You need to find out exactly which user deleted a critical Cloud Storage bucket yesterday. Which Google Cloud console page should you check?
A. IAM & Admin
B. Billing Export
C. Logs Explorer (Cloud Logging)
D. Security Command Center

## Question 15
A new critical security vulnerability was discovered in the Kubernetes node OS. You need to update your GKE standard cluster nodes to the latest patched version. How do you do this?
A. SSH into each node and run 'apt-get update'.
B. Upgrade the node pool version in the GKE console or CLI.
C. Delete the cluster and recreate it.
D. Wait for Google to patch it automatically during the next billing cycle.

## Question 16
Your microservices architecture is experiencing high latency, but you do not know which specific service is the bottleneck. Which tool helps visualize the lifecycle of a single request as it hops between services?
A. Cloud Trace
B. Cloud Monitoring
C. VPC Flow Logs
D. Cloud Debugger

## Question 17
You grant a user the 'roles/viewer' role at the Project level. You also grant them the 'roles/storage.objectAdmin' role on a specific Cloud Storage bucket within that project. What can the user do?
A. They can view everything in the project and modify objects ONLY in that specific bucket.
B. They can modify objects in all buckets in the project.
C. The conflicting policies cancel out, and they have no access.
D. They can only view objects in the bucket, because Project level is higher.

## Question 18
You need to prevent data exfiltration. You want to ensure that even if an employee downloads a valid service account key, they cannot use it to access a BigQuery dataset from outside the corporate office network. What should you configure?
A. IAM Conditions
B. VPC Service Controls
C. Cloud Armor
D. VPC Firewall rules

## Question 19
Your compliance team dictates that you must generate and manage the encryption keys used to encrypt data at rest in Cloud Storage, rather than letting Google generate them. What feature must you use?
A. Default Google-managed encryption keys
B. Customer-managed encryption keys (CMEK) via Cloud KMS
C. TLS/SSL certificates
D. VPC IPsec VPN

## Question 20
You need to allow external developers to securely RDP into a Windows VM on Google Cloud. The VM has no public IP. You want to manage access using Google Identities. What is the solution?
A. Configure a NAT Gateway.
B. Use IAP for TCP forwarding and grant them 'IAP-secured Tunnel User'.
C. Create a public IP and use a complex password.
D. Configure a Global Load Balancer.

---
# Answer Key

### Question 1
**Correct Answer: B**

**Why B is correct:**
'gcloud config set account [EMAIL]' simply switches the active property in your current configuration to the specified, already-authenticated account.

**Why A is incorrect:**
Running 'auth login' opens a browser to authenticate, but if the account is already authenticated, it's unnecessary.

**Why C is incorrect:**
'gcloud init' is a heavy wizard that resets multiple configurations.

**Why D is incorrect:**
'application-default login' is for setting up Application Default Credentials for client libraries, not switching the active CLI user.

### Question 2
**Correct Answer: B**

**Why B is correct:**
By linking a budget alert to a Pub/Sub topic, you can write a Cloud Function that listens to the topic, parses the cost data, and uses the Compute API to programmatically stop the VMs.

**Why A is incorrect:**
The Billing Console does not have a native 'Stop Resources' button; budgets only alert by default.

**Why C is incorrect:**
Deleting a billing account is a catastrophic action that destroys resources across all linked projects.

**Why D is incorrect:**
IAM deny policies evaluate identity, not current billing data.

### Question 3
**Correct Answer: A**

**Why A is correct:**
The 'gcloud config set' command allows you to define default values for properties like region and zone, which the CLI will automatically append to future commands.

**Why B is incorrect:**
VPC networks span globally; they do not have a default region setting for VM placement.

**Why C is incorrect:**
While a bash alias works, it is a localized hack compared to the native gcloud configuration properties.

**Why D is incorrect:**
Startup scripts run after the VM is created, so they cannot influence the zone the VM is created in.

### Question 4
**Correct Answer: D**

**Why D is correct:**
Archive offers the absolute lowest cost per GB for data stored at rest and is intended for data accessed less than once a year, making it perfect for DR compliance backups.

**Why A is incorrect:**
Standard is for highly active data and is the most expensive.

**Why B is incorrect:**
Nearline is for data accessed once a month.

**Why C is incorrect:**
Coldline is for data accessed once a quarter.

### Question 5
**Correct Answer: C**

**Why C is correct:**
Cloud Build is Google Cloud's native, serverless CI/CD platform that executes custom build steps inside Docker containers.

**Why A is incorrect:**
Compute Engine requires you to build and maintain your own Jenkins/GitLab server.

**Why B is incorrect:**
App Engine runs applications, it does not natively orchestrate CI/CD pipelines.

**Why D is incorrect:**
Cloud Deploy is specifically for continuous delivery (deploying to GKE/Cloud Run), whereas Cloud Build handles the continuous integration (building/testing).

### Question 6
**Correct Answer: B**

**Why B is correct:**
A single Google Cloud VPC is inherently global. You simply create a single VPC and add subnets in whichever regions you need. VMs across regions can then communicate using private IPs over Google's backbone.

**Why A is incorrect:**
Creating VPNs between regions is unnecessary overhead in Google Cloud.

**Why C is incorrect:**
Shared VPC is for cross-project communication, not cross-region routing.

**Why D is incorrect:**
Dedicated Interconnect connects on-premises datacenters to GCP, not GCP regions to each other.

### Question 7
**Correct Answer: C**

**Why C is correct:**
Spot/Preemptible VMs live for a maximum of 24 hours (Preemptible) or can be terminated dynamically (Spot). Since the job cannot handle interruptions, standard VMs must be used.

**Why A is incorrect:**
While they are cheap, the workload is not fault-tolerant. A restart ruins 5 days of work.

**Why B is incorrect:**
Spot VMs use the exact same CPUs as standard VMs, they are not faster.

**Why D is incorrect:**
Spot/Preemptible VMs do support custom machine types.

### Question 8
**Correct Answer: B**

**Why B is correct:**
An Instance Template is a blueprint that defines the VM configuration (machine type, image, subnets) and is a strict prerequisite for creating a MIG.

**Why A is incorrect:**
A snapshot is a disk backup, it does not define networking or machine types.

**Why C is incorrect:**
A custom image only defines the disk contents, not the hardware or network config of the VM.

**Why D is incorrect:**
A Target Pool is an old load balancing concept, not a VM configuration template.

### Question 9
**Correct Answer: C**

**Why C is correct:**
Filestore is Google Cloud's managed Network Attached Storage (NAS) service, providing an NFS file system that multiple VMs can mount concurrently.

**Why A is incorrect:**
Standard Persistent Disks can only be attached in read-write mode to a single VM at a time.

**Why B is incorrect:**
Cloud Storage is an object store, not a POSIX-compliant file system. It cannot be natively mounted like a standard NAS.

**Why D is incorrect:**
Local SSDs are physically attached to a single host machine and cannot be shared across VMs.

### Question 10
**Correct Answer: C**

**Why C is correct:**
Artifact Registry is Google Cloud's native container image repository. Cloud Run pulls images directly from here to deploy them.

**Why A is incorrect:**
While Cloud Storage stores blobs, Cloud Run does not natively pull raw Docker images from buckets.

**Why B is incorrect:**
Google Drive is a consumer product, completely detached from Cloud Run deployments.

**Why D is incorrect:**
Metadata holds text strings, not gigabyte-sized Docker images.

### Question 11
**Correct Answer: A**

**Why A is correct:**
Reserving a static external IP guarantees the IP address belongs to your project permanently and will not change when the attached VM restarts.

**Why B is incorrect:**
Updating DNS on boot means there will always be propagation downtime, which is bad practice.

**Why C is incorrect:**
A load balancer is overkill and expensive if you just need a single VM to have a stable IP.

**Why D is incorrect:**
A private IP cannot be reached from the public internet, breaking the DNS requirement completely.

### Question 12
**Correct Answer: B**

**Why B is correct:**
Identity-Aware Proxy (IAP) wraps your application in a zero-trust access layer, forcing users to authenticate with their Google Identity before a single request reaches the App Engine code.

**Why A is incorrect:**
Cloud VPN requires installing agents on employee laptops, which is heavy friction.

**Why C is incorrect:**
VPC Service Controls protect APIs from data exfiltration, they do not provide end-user application authentication.

**Why D is incorrect:**
Cloud Armor is a WAF to block malicious traffic (like DDoS), not an identity verification proxy.

### Question 13
**Correct Answer: C**

**Why C is correct:**
Error Reporting actively monitors logs for exception stack traces, groups them by root cause, and provides a dashboard to track resolution.

**Why A is incorrect:**
Cloud Trace tracks latency and request flow across microservices, not stack traces.

**Why B is incorrect:**
While crashes appear in Logging, logs are just raw text. Logging does not aggregate similar crashes into a bug-tracking dashboard automatically.

**Why D is incorrect:**
Cloud Profiler analyzes CPU and memory consumption over time, not discrete application crashes.

### Question 14
**Correct Answer: C**

**Why C is correct:**
Admin Activity audit logs, which record all destructive actions like bucket deletions, are viewed using the Logs Explorer in Cloud Logging.

**Why A is incorrect:**
The IAM page shows current permissions, not a historical log of who took what action.

**Why B is incorrect:**
Billing exports show cost, not the identity of the user who deleted a resource.

**Why D is incorrect:**
Security Command Center shows vulnerabilities and threats, but routine audit trails are natively found in Logging.

### Question 15
**Correct Answer: B**

**Why B is correct:**
GKE manages node upgrades via the Node Pool configuration. Initiating an upgrade rolling-updates the instances gracefully using the latest patched image.

**Why A is incorrect:**
Nodes are ephemeral and managed by GKE. Manual SSH patches will be overwritten if the node scales or auto-heals.

**Why C is incorrect:**
Deleting the cluster causes a massive outage and destroys all configurations.

**Why D is incorrect:**
If you don't have auto-upgrades enabled, or need it patched immediately outside of the maintenance window, you must manually trigger the node pool upgrade.

### Question 16
**Correct Answer: A**

**Why A is correct:**
Cloud Trace provides distributed tracing. It tracks a single request as it moves through multiple microservices, showing exactly how much time was spent in each service.

**Why B is incorrect:**
Cloud Monitoring shows aggregate metrics (e.g., CPU is 90%), but not individual request flows.

**Why C is incorrect:**
VPC Flow Logs show network connection data, not application-layer request latency.

**Why D is incorrect:**
Cloud Debugger (deprecated) was used to capture local variables at a specific line of code, not trace network requests.

### Question 17
**Correct Answer: A**

**Why A is correct:**
IAM policies are a union. The user gets read-only access project-wide from the Project binding, plus the elevated modify access strictly isolated to the specific bucket from the bucket binding.

**Why B is incorrect:**
They only have Viewer at the project level, so they cannot modify objects in other buckets.

**Why C is incorrect:**
Policies do not conflict; they are additive.

**Why D is incorrect:**
Parent policies do not override child policies; permissions expand.

### Question 18
**Correct Answer: B**

**Why B is correct:**
VPC Service Controls allow you to define perimeters around managed services (like BigQuery and Cloud Storage). You can block any API call originating from outside a defined IP range, neutralizing stolen credentials.

**Why A is incorrect:**
IAM Conditions can restrict access by IP, but VPC Service Controls are the enterprise-grade solution explicitly designed to create a security perimeter around Google Cloud APIs.

**Why C is incorrect:**
Cloud Armor protects HTTP load balancers, not the BigQuery API directly.

**Why D is incorrect:**
VPC Firewall rules protect Compute Engine VMs, not managed APIs like BigQuery.

### Question 19
**Correct Answer: B**

**Why B is correct:**
CMEK integrates Cloud Storage with Cloud Key Management Service (KMS), allowing the customer to generate, control, and rotate the cryptographic keys used for data at rest.

**Why A is incorrect:**
Google-managed keys are the default, where Google completely handles generation and rotation, violating the compliance rule.

**Why C is incorrect:**
TLS/SSL encrypts data in transit, not at rest.

**Why D is incorrect:**
A VPN secures network traffic, it does not encrypt storage disks.

### Question 20
**Correct Answer: B**

**Why B is correct:**
Identity-Aware Proxy (IAP) for TCP forwarding acts as a secure bastion managed by Google. Granting the IAM role allows external developers to tunnel RDP traffic to the private VM using their Google credentials.

**Why A is incorrect:**
Cloud NAT allows private VMs to reach out to the internet, it does not allow inbound connections like RDP.

**Why C is incorrect:**
Giving the VM a public IP exposes it to internet scanners and brute-force attacks.

**Why D is incorrect:**
A Load Balancer is for distributing application traffic, not managing administrative RDP sessions.

