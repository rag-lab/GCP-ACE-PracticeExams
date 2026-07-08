# Google Cloud Associate Cloud Engineer
# Practice Exam 02

**Total Questions:** 20
**Time Allowed:** 2 Hours (recommended)
**Format:** Single-answer multiple choice

***

### Domain Coverage

| Domain | Weight | Questions |
|--------|--------|-----------|
| 1. Setting up a cloud solution environment | ~23% | 5 |
| 2. Planning and configuring a cloud solution | ~17% | 3 |
| 3. Deploying and implementing a cloud solution | ~25% | 5 |
| 4. Ensuring successful operation of a cloud solution | ~20% | 4 |
| 5. Configuring access and security | ~15% | 3 |

***

## Questions

***

### Question 1
*(Domain 1 — Easy)*

Your team needs a temporary browser-based shell environment that already has the Google Cloud SDK installed and authenticated to the active Google account. Which Google Cloud tool should you use?

A. Cloud Shell  
B. Cloud Code  
C. Cloud Workstations  
D. Cloud Build  

***

### Question 2
*(Domain 1 — Easy)*

A project owner wants to understand monthly charges for a specific Google Cloud project and receive notifications if spending exceeds a predefined threshold. Which Google Cloud feature should they configure?

A. Cloud Monitoring uptime checks  
B. Billing budget and alerts  
C. Cloud Trace alerting  
D. Quotas and limits  

***

### Question 3
*(Domain 1 — Medium)*

You are onboarding a new team to Google Cloud. They need their own isolated project, but the security team wants to inherit IAM and Organization Policy settings already applied at the department folder level. Where should you create the new project?

A. Directly under the billing account  
B. Inside the department folder  
C. Under another project as a subproject  
D. In a standalone organization without a folder  

***

### Question 4
*(Domain 1 — Medium)*

You need to set the default project for subsequent `gcloud` CLI commands in your local environment. Which command should you run?

A. `gcloud project use my-project`  
B. `gcloud config set project my-project`  
C. `gcloud auth set-project my-project`  
D. `gcloud services set project my-project`  

***

### Question 5
*(Domain 1 — Hard)*

An enterprise wants to prevent developers from creating resources in regions outside `us-central1` and `us-east1`. The restriction must apply to all current and future projects in a folder used by the application platform team. What is the best solution?

A. Use IAM deny policies on the Compute Engine API for disallowed regions  
B. Apply an Organization Policy with the `constraints/gcp.resourceLocations` constraint at the folder level  
C. Configure VPC firewall rules to block traffic from disallowed regions  
D. Create separate billing accounts for approved and unapproved regions  

***

### Question 6
*(Domain 2 — Easy)*

A media company needs highly durable object storage for images and videos that are accessed frequently from around the world. The storage service must be simple to manage and support lifecycle rules. Which service should they choose?

A. Filestore  
B. Persistent Disk  
C. Cloud Storage  
D. Cloud SQL  

***

### Question 7
*(Domain 2 — Medium)*

Your application requires a shared file system mounted across multiple Compute Engine instances using the NFS protocol. You want a fully managed service. Which option best fits?

A. Cloud Storage FUSE  
B. Filestore  
C. Persistent Disk in read-only mode  
D. Local SSD  

***

### Question 8
*(Domain 2 — Hard)*

A retail company needs a global HTTP(S) load-balanced architecture for a web app running on Compute Engine managed instance groups in multiple regions. The solution must direct users to the closest healthy backend and terminate TLS at Google's edge. Which design should you implement?

A. Regional external TCP load balancer in each region with a Cloud DNS failover policy  
B. Global external Application Load Balancer with backend services pointing to the regional managed instance groups  
C. Internal HTTP(S) load balancer with Cloud NAT and private service connect  
D. A VPN tunnel to each region and a regional network load balancer  

***

### Question 9
*(Domain 3 — Easy)*

You need to store a new container image so that it can be deployed to Cloud Run and GKE. Which Google Cloud service is designed to store and manage container images?

A. Cloud Storage  
B. Artifact Registry  
C. Secret Manager  
D. Cloud Build  

***

### Question 10
*(Domain 3 — Easy)*

A startup wants to deploy a VM from a reusable baseline configuration that includes machine type, boot disk image, startup script, and network tags. Which Compute Engine resource should be created first?

A. A managed instance group  
B. An instance template  
C. A snapshot schedule  
D. A custom image family  

***

### Question 11
*(Domain 3 — Medium)*

You need to deploy a new version of a Compute Engine web application with zero downtime by gradually replacing VMs in a managed instance group while keeping a fixed number of healthy instances available. Which feature should you use?

A. Rolling update on the managed instance group  
B. Live migration  
C. Preemptible VM replacement  
D. Sole-tenant nodes  

***

### Question 12
*(Domain 3 — Medium)*

A Cloud Build pipeline should automatically start whenever code is pushed to the `main` branch of a Git repository. What should you configure?

A. A manual build invocation with substitutions  
B. A Cloud Build trigger connected to the repository and filtered to the `main` branch  
C. A Pub/Sub subscription on the repository webhook and a Cloud Function  
D. A Cloud Scheduler job that polls the repository every minute  

***

### Question 13
*(Domain 3 — Hard)*

You need to perform a blue/green deployment of a stateful application on GKE. The application uses a Kubernetes Service named `orders-service` to expose pods internally. You want to switch traffic from the blue Deployment to the green Deployment instantly after validation, with the ability to roll back quickly. What is the best approach?

A. Delete the blue Deployment and create the green Deployment with the same labels  
B. Update the selector on `orders-service` to point from the blue pod labels to the green pod labels after validation  
C. Expose both Deployments with separate LoadBalancer Services and change DNS records manually  
D. Use `kubectl scale` to set blue replicas to 0 and green replicas to the original count before testing  

***

### Question 14
*(Domain 4 — Easy)*

You need to review a history of administrative actions such as who deleted a firewall rule and when the action occurred. Which logging source should you inspect?

A. VPC Flow Logs  
B. Cloud Audit Logs  
C. Cloud Monitoring metrics  
D. Cloud Trace spans  

***

### Question 15
*(Domain 4 — Medium)*

A Compute Engine VM is no longer reachable over SSH. The instance is running, and you suspect a recently changed firewall rule is blocking access. Which Google Cloud feature can help you evaluate why the connectivity path is failing?

A. Cloud Profiler  
B. Connectivity Tests in Network Intelligence Center  
C. Cloud Shell Editor  
D. Recommender  

***

### Question 16
*(Domain 4 — Medium)*

Your team wants to centralize logs from multiple projects and create logs-based metrics to monitor the frequency of application errors. Which service should you use?

A. Cloud Logging  
B. Secret Manager  
C. Cloud Scheduler  
D. Cloud Deploy  

***

### Question 17
*(Domain 4 — Hard)*

A production application on Compute Engine uses a managed instance group behind a load balancer. One VM becomes unhealthy due to a failed application process, but the VM itself is still running. You want the group to automatically recreate the instance only when the application health endpoint fails, not merely when the VM is powered off. What should you configure?

A. A startup script that restarts the process every hour  
B. An autoscaling policy based on CPU utilization  
C. An application-based health check attached to the managed instance group's autohealing policy  
D. A snapshot schedule on the boot disk  

***

### Question 18
*(Domain 5 — Easy)*

You want to store a database password used by an application and grant access only to the runtime service account, with auditability and versioning. Which service should you use?

A. Cloud Storage  
B. Secret Manager  
C. Firestore  
D. Cloud Source Repositories  

***

### Question 19
*(Domain 5 — Medium)*

A security engineer needs to grant a contractor temporary permission to restart Compute Engine instances in a single project, but not create or delete any instances. Which is the best approach?

A. Grant `roles/compute.admin` permanently at the organization level  
B. Grant `roles/compute.instanceAdmin.v1` on the project and set an IAM condition with an expiration time  
C. Grant `roles/editor` on the folder and remove it manually later  
D. Create a new project for the contractor and migrate the instances temporarily  

***

### Question 20
*(Domain 5 — Hard)*

Your company wants to reduce the risk of data exfiltration from a project that stores sensitive data in BigQuery and Cloud Storage. Access should be allowed only from identities and networks inside a controlled security perimeter, while still using Google-managed services. Which Google Cloud security feature is most appropriate?

A. Cloud Armor  
B. VPC Service Controls  
C. Identity-Aware Proxy  
D. Shielded VM  

***

# Answer Key — Practice Exam 02

***

### Question 1

**Correct Answer: A**

**Why A is correct:**
Cloud Shell provides a browser-based command-line environment with the Google Cloud SDK preinstalled and automatically authenticated to the current user. It is designed for quick administration without local setup.

**Why B is incorrect:**
Cloud Code is an IDE extension for developing and deploying applications, primarily inside tools like VS Code and IntelliJ. It is not a browser shell environment.

**Why C is incorrect:**
Cloud Workstations provides managed developer workstations, which are more persistent and full-featured than the lightweight, temporary shell requested here.

**Why D is incorrect:**
Cloud Build is a CI/CD service for running builds and pipelines. It does not provide an interactive shell for administrative work.

***

### Question 2

**Correct Answer: B**

**Why B is correct:**
Billing budgets and alerts let project owners define spending thresholds and send notifications when forecasted or actual costs exceed those thresholds. This is the standard way to monitor project spending proactively.

**Why A is incorrect:**
Uptime checks verify that a service endpoint is reachable. They do not track billing costs.

**Why C is incorrect:**
Cloud Trace analyzes request latency. It does not provide budget management or spending alerts.

**Why D is incorrect:**
Quotas and limits can restrict API usage, but they do not directly notify owners about project spending thresholds or monthly billing trends.

***

### Question 3

**Correct Answer: B**

**Why B is correct:**
Projects created inside a folder inherit IAM bindings and Organization Policies applied at that folder level, which is exactly what the security team wants. This also preserves the enterprise resource hierarchy for centralized governance.

**Why A is incorrect:**
Billing accounts are associated with projects for invoicing, but projects are not created under billing accounts in the resource hierarchy.

**Why C is incorrect:**
Google Cloud projects cannot contain subprojects. The hierarchy is organization → folder → project.

**Why D is incorrect:**
Creating a standalone organization would bypass the existing department-level inheritance model and fragment governance.

***

### Question 4

**Correct Answer: B**

**Why B is correct:**
`gcloud config set project my-project` sets the active project in the current `gcloud` configuration. Subsequent commands use that project by default unless another project is specified explicitly.

**Why A is incorrect:**
`gcloud project use` is not a valid `gcloud` command.

**Why C is incorrect:**
`gcloud auth set-project` is not a valid command. Authentication and configuration are separate command groups.

**Why D is incorrect:**
`gcloud services set project` is not a valid command. The `services` group is used to enable or disable APIs.

***

### Question 5

**Correct Answer: B**

**Why B is correct:**
The `constraints/gcp.resourceLocations` Organization Policy restricts where resources can be created. Applying it at the folder level ensures that all existing and future projects in that folder inherit the allowed region list, which is the exact requirement.

**Why A is incorrect:**
IAM deny policies govern permissions, not location-based resource creation constraints. They are not the right mechanism for approved-region enforcement.

**Why C is incorrect:**
Firewall rules control network traffic, not where Google Cloud resources may be provisioned.

**Why D is incorrect:**
Billing accounts do not enforce deployment geography. A developer could still create resources in an unapproved region if permissions allowed it.

***

### Question 6

**Correct Answer: C**

**Why C is correct:**
Cloud Storage is Google Cloud's durable, globally available object storage service. It supports lifecycle management, object versioning, and multiple storage classes, making it ideal for frequently accessed media files.

**Why A is incorrect:**
Filestore is a managed NFS file service for file-based workloads, not object storage for globally distributed media access.

**Why B is incorrect:**
Persistent Disk is block storage attached to Compute Engine VMs. It is not intended for globally accessed object storage.

**Why D is incorrect:**
Cloud SQL is a managed relational database, not a storage service for media objects.

***

### Question 7

**Correct Answer: B**

**Why B is correct:**
Filestore is the fully managed NFS service on Google Cloud. It provides shared file storage that multiple Compute Engine instances can mount simultaneously using the NFS protocol.

**Why A is incorrect:**
Cloud Storage FUSE can present object storage as a file system, but it is not a managed NFS service and does not behave like a traditional shared POSIX file system for many workloads.

**Why C is incorrect:**
Persistent Disk can be attached read-only to multiple VMs in some scenarios, but it is block storage, not a managed NFS file share with standard shared write semantics.

**Why D is incorrect:**
Local SSD is ephemeral storage physically attached to the host and cannot be shared across multiple instances.

***

### Question 8

**Correct Answer: B**

**Why B is correct:**
A global external Application Load Balancer is designed for HTTP(S) workloads and operates at Google's global edge. It supports TLS termination at the edge, health checks, and intelligent routing to the closest healthy backend across multiple regions.

**Why A is incorrect:**
Regional TCP load balancers are Layer 4 and do not provide global HTTP(S) routing or edge TLS termination for application traffic in the same way.

**Why C is incorrect:**
An internal HTTP(S) load balancer is for private internal traffic inside a VPC, not for serving global internet users.

**Why D is incorrect:**
VPN tunnels and network load balancers do not address the need for global HTTP(S) application delivery with edge TLS termination.

***

### Question 9

**Correct Answer: B**

**Why B is correct:**
Artifact Registry is Google's managed service for storing container images and other build artifacts. It integrates with Cloud Run, GKE, and Cloud Build for secure image storage and deployment.

**Why A is incorrect:**
Cloud Storage can store arbitrary files, but it is not the purpose-built registry for container images with image metadata, vulnerability scanning integrations, and deployment tooling.

**Why C is incorrect:**
Secret Manager stores secrets such as API keys and passwords, not container images.

**Why D is incorrect:**
Cloud Build builds images and artifacts, but it does not serve as the long-term image registry itself.

***

### Question 10

**Correct Answer: B**

**Why B is correct:**
An instance template defines the reusable configuration for Compute Engine instances, including machine type, boot disk image, metadata, startup scripts, and network settings. Managed instance groups and repeated VM creation commonly start from an instance template.

**Why A is incorrect:**
A managed instance group uses an instance template, so the template must exist first.

**Why C is incorrect:**
A snapshot schedule automates disk snapshots. It does not define how new VMs should be provisioned.

**Why D is incorrect:**
A custom image family can help standardize boot disk images, but it does not capture the full instance configuration such as startup scripts and tags. The more complete reusable resource is the instance template.

***

### Question 11

**Correct Answer: A**

**Why A is correct:**
Rolling updates in a managed instance group replace instances gradually according to update policy settings such as maximum surge and maximum unavailable. This enables zero-downtime or low-downtime deployments while maintaining healthy capacity.

**Why B is incorrect:**
Live migration moves running VMs during host maintenance events, not during application deployment rollouts.

**Why C is incorrect:**
Preemptible VM replacement concerns short-lived cost-optimized VMs that can be terminated by Google. It is unrelated to controlled web application updates.

**Why D is incorrect:**
Sole-tenant nodes provide hardware isolation, not deployment rollout control.

***

### Question 12

**Correct Answer: B**

**Why B is correct:**
A Cloud Build trigger watches a connected source repository and starts a build automatically when changes match configured criteria such as a push to the `main` branch. This is the standard event-driven CI pattern in Google Cloud.

**Why A is incorrect:**
A manual build invocation requires someone or something to start the build explicitly, so it does not satisfy the automatic-on-push requirement.

**Why C is incorrect:**
A custom Pub/Sub and Cloud Function workflow is unnecessarily complex when Cloud Build already provides native repository triggers.

**Why D is incorrect:**
Polling the repository with Cloud Scheduler is inefficient and less reliable than native webhook-based triggers.

***

### Question 13

**Correct Answer: B**

**Why B is correct:**
In Kubernetes, a Service routes traffic to pods based on label selectors. For a blue/green deployment, validating the green Deployment first and then changing the Service selector to match the green pods provides an instant traffic cutover with fast rollback by switching the selector back.

**Why A is incorrect:**
Deleting the blue Deployment before cutover removes the rollback path and risks downtime if the green version has problems.

**Why C is incorrect:**
Separate LoadBalancer Services and manual DNS changes introduce slower propagation and more operational complexity than an internal Service selector change.

**Why D is incorrect:**
Scaling blue to zero before testing green eliminates safe validation and can cause outage risk if green is not fully ready.

***

### Question 14

**Correct Answer: B**

**Why B is correct:**
Cloud Audit Logs record administrative activity such as creating, updating, and deleting resources, including the acting identity and timestamp. This is the correct source for investigating who changed a firewall rule.

**Why A is incorrect:**
VPC Flow Logs capture network traffic metadata, not administrative actions taken in the control plane.

**Why C is incorrect:**
Cloud Monitoring metrics show operational measurements like CPU and latency, not an audit trail of user actions.

**Why D is incorrect:**
Cloud Trace captures distributed request timing inside applications, not administrator actions in Google Cloud.

***

### Question 15

**Correct Answer: B**

**Why B is correct:**
Connectivity Tests in Network Intelligence Center analyzes the end-to-end path between a source and destination and identifies issues such as blocked firewall rules, missing routes, or load balancer configuration problems. It is specifically designed for troubleshooting network reachability.

**Why A is incorrect:**
Cloud Profiler analyzes application CPU and memory usage. It does not diagnose SSH path connectivity.

**Why C is incorrect:**
Cloud Shell Editor is a code editing environment, not a network troubleshooting analysis tool.

**Why D is incorrect:**
Recommender suggests optimizations and best practices, but it does not perform path simulation for a failed SSH connection.

***

### Question 16

**Correct Answer: A**

**Why A is correct:**
Cloud Logging centralizes logs from Google Cloud resources and applications, supports log sinks and log buckets, and allows creation of logs-based metrics such as counting error events over time.

**Why B is incorrect:**
Secret Manager stores secrets, not logs.

**Why C is incorrect:**
Cloud Scheduler runs time-based jobs and has no log aggregation or metrics capability.

**Why D is incorrect:**
Cloud Deploy orchestrates software releases and rollouts. It does not centralize operational logs.

***

### Question 17

**Correct Answer: C**

**Why C is correct:**
Managed instance groups support autohealing based on application health checks. By attaching an HTTP or HTTPS health check that verifies the application's endpoint, the group can recreate an instance when the application is unhealthy even if the VM is still technically running.

**Why A is incorrect:**
A periodic startup-script-style restart is crude and does not detect actual application health. It also risks unnecessary restarts.

**Why B is incorrect:**
Autoscaling adjusts the number of instances based on load but does not heal a broken application process on a specific instance.

**Why D is incorrect:**
A snapshot schedule backs up disk data and has nothing to do with runtime health detection or autohealing.

***

### Question 18

**Correct Answer: B**

**Why B is correct:**
Secret Manager is the managed Google Cloud service for storing sensitive values such as passwords, API keys, and tokens. It supports IAM-based access control, secret versioning, and audit logging.

**Why A is incorrect:**
Cloud Storage is not optimized for secret handling and lacks the purpose-built access patterns, version semantics, and secret-specific tooling of Secret Manager.

**Why C is incorrect:**
Firestore is a NoSQL database, not a secret store.

**Why D is incorrect:**
Cloud Source Repositories stores source code and should never be used for passwords or other secrets.

***

### Question 19

**Correct Answer: B**

**Why B is correct:**
This option limits permissions to the required scope and timeframe. `roles/compute.instanceAdmin.v1` allows instance lifecycle operations such as start, stop, and restart, and an IAM Condition with an expiration time enforces temporary access automatically.

**Why A is incorrect:**
Granting `roles/compute.admin` at the organization level is far too broad in both scope and privilege. It violates least privilege.

**Why C is incorrect:**
`roles/editor` on the folder grants many unrelated permissions and depends on manual removal later, increasing security risk.

**Why D is incorrect:**
Creating a new project and migrating instances is unnecessary, disruptive, and unrelated to temporary restart permissions.

***

### Question 20

**Correct Answer: B**

**Why B is correct:**
VPC Service Controls create a security perimeter around supported Google-managed services such as BigQuery and Cloud Storage. They are designed to reduce data exfiltration risk by restricting access to protected services from outside trusted networks and identities.

**Why A is incorrect:**
Cloud Armor protects web applications against attacks such as DDoS and layer 7 threats, but it does not create a service perimeter around managed data services like BigQuery.

**Why C is incorrect:**
Identity-Aware Proxy controls access to web applications and some administrative interfaces, not to all supported managed data APIs for exfiltration control.

**Why D is incorrect:**
Shielded VM hardens virtual machines against boot-level and kernel-level compromise, but it does not address data exfiltration from managed services like BigQuery and Cloud Storage.

***

*End of Practice Exam 02*