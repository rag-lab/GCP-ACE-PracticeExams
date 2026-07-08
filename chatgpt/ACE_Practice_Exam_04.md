# ACE_Practice_Exam_04.md

# Google Cloud Associate Cloud Engineer Practice Exam 04

## Questions

### Question 1

Your company wants to ensure that all newly created projects automatically inherit security and compliance policies.

Where should these policies be configured?

A. Individual VM instances
B. Cloud Storage buckets
    C. Organization resource and folders
D. Cloud Monitoring dashboards

---

### Question 2

A developer needs to interact with Google Cloud resources from a browser without installing local tools.

Which service should they use?

    A. Cloud Shell
B. Cloud Storage
C. Cloud Run
D. Artifact Registry

---

### Question 3

A team needs permission to view IAM policies across a project but must not modify them.

Which predefined role is most appropriate?

    A. Viewer
B. IAM Security Reviewer
C. Owner
D. Editor

---

### Question 4

An application requires a VM that can automatically restart if the host system experiences a maintenance event.

Which Compute Engine feature should be enabled?

    A. Live Migration and Automatic Restart
B. Sole-Tenant Nodes only
C. Local SSD only
D. Shielded VM only

---

### Question 5

Your company wants to deploy a web application across several VM instances and distribute traffic evenly among them.

Which solution should you use?

    A. Managed Instance Group with Load Balancer
B. Cloud Scheduler
C. Cloud Storage bucket
D. Cloud Build trigger

---

### Question 6

A team needs object storage that is frequently accessed throughout the day.

Which Cloud Storage class is the best fit?

A. Archive
B. Coldline
C. Nearline
    D. Standard

---

### Question 7

You need to create a custom machine type for a Compute Engine VM.

Why would you choose a custom machine type?

    A. To define specific CPU and memory requirements
B. To create firewall rules automatically
C. To enable Cloud Armor
D. To replace IAM roles

---

### Question 8

A security team wants visibility into all administrative actions performed in a project.

Which logging capability should they review?

    A. Audit Logs
B. Cloud Build Logs
C. VPC Peering Logs
D. Cloud Deploy Logs

---

### Question 9

An application requires a globally scalable analytics platform for running SQL queries against large datasets.

Which service should you choose?

A. Cloud SQL
    B. BigQuery
C. Filestore
D. Compute Engine

---

### Question 10

Your organization wants all infrastructure changes tracked in source control and reviewed before deployment.

Which approach is recommended?

A. Manual console changes only
    B. Infrastructure as Code with Terraform and version control
C. Email approval requests only
D. Screenshots of cloud resources

---

### Question 11

A VM should use a dedicated identity when accessing Google Cloud services.

Which Google Cloud resource provides this functionality?

A. Network Tag
    B. Service Account
C. Label
D. Folder

---

### Question 12

You need to connect a VPC network in Google Cloud to an on-premises datacenter through an encrypted connection over the public internet.

Which service should you use?

A. Cloud CDN
    B. Cloud VPN
C. Artifact Registry
D. Cloud DNS

---

### Question 13

A support engineer wants to be notified when disk utilization exceeds 90%.

What should be configured?

    A. Cloud Monitoring Alert Policy
B. Cloud Storage Lifecycle Rule
C. Cloud Build Trigger
D. Cloud Armor Policy

---

### Question 14

Your organization wants to prevent accidental deletion of Cloud Storage objects for one year.

Which feature should be enabled?

A. Lifecycle Management
    B. Retention Policy
C. Cloud NAT
D. VPC Flow Logs

---

### Question 15

You need to allow HTTP traffic to a Compute Engine instance hosting a web application.

What should you configure?

A. Cloud NAT
    B. Firewall Rule allowing TCP port 80
C. Service Account Key
D. Cloud Scheduler

---

### Question 16

A development team wants a serverless event-driven platform to execute code in response to events.

Which service is most appropriate?

A. Compute Engine
    B. Cloud Functions
C. Filestore
D. Cloud Interconnect

---

### Question 17

A network administrator needs visibility into network traffic metadata flowing through a VPC network.

Which feature should be enabled?

A. Cloud Build Logs
B. Audit Logs Only
    C. VPC Flow Logs
D. Artifact Registry Logs

---

### Question 18

A workload must continue running even if a zone becomes unavailable.

What architecture should be used?

A. Single VM in one zone
    B. Regional Managed Instance Group across multiple zones
C. Local SSD only
D. One large VM with more memory

---

### Question 19

You need to grant a temporary contractor read-only access to project resources.

Which role is most appropriate?

A. Owner
B. Editor
    C. Viewer
D. Project Creator

---

### Question 20

Users report that a service deployed behind a load balancer is unavailable.

What should you investigate first?

    A. Backend health checks and instance health status
B. Cloud Storage lifecycle rules
C. Billing export configuration
D. Artifact Registry cleanup policies

---

# Answer Key and Explanations

## Question 1

**Correct Answer: C**

**Why C is correct:**
Organization resources and folders allow centralized governance through inherited IAM and Organization Policies.

**Why A is incorrect:**
VM-level settings do not provide organization-wide enforcement.

**Why B is incorrect:**
Bucket settings apply only to storage resources.

**Why D is incorrect:**
Monitoring dashboards do not enforce policy.

---

## Question 2

**Correct Answer: A**

**Why A is correct:**
Cloud Shell provides browser-based access with preinstalled Google Cloud tools.

**Why B is incorrect:**
Cloud Storage is a storage service.

**Why C is incorrect:**
Cloud Run hosts containers.

**Why D is incorrect:**
Artifact Registry stores artifacts.

---

## Question 3

**Correct Answer: B**

**Why B is correct:**
IAM Security Reviewer provides read-only access to IAM policies and permissions.

**Why A is incorrect:**
Viewer may not provide sufficient IAM visibility.

**Why C is incorrect:**
Owner grants excessive permissions.

**Why D is incorrect:**
Editor can modify resources.

---

## Question 4

**Correct Answer: A**

**Why A is correct:**
Automatic restart and live migration improve VM availability during maintenance events.

**Why B is incorrect:**
Sole-tenant nodes provide hardware isolation.

**Why C is incorrect:**
Local SSD is storage-related.

**Why D is incorrect:**
Shielded VM enhances security.

---

## Question 5

**Correct Answer: A**

**Why A is correct:**
Managed Instance Groups combined with load balancing provide scalability and traffic distribution.

**Why B is incorrect:**
Cloud Scheduler runs scheduled tasks.

**Why C is incorrect:**
Storage buckets do not serve this role.

**Why D is incorrect:**
Build triggers automate CI/CD.

---

## Question 6

**Correct Answer: D**

**Why D is correct:**
Standard Storage is optimized for frequently accessed data.

**Why A is incorrect:**
Archive is intended for long-term storage.

**Why B is incorrect:**
Coldline is for infrequently accessed data.

**Why C is incorrect:**
Nearline is for occasional access.

---

## Question 7

**Correct Answer: A**

**Why A is correct:**
Custom machine types allow precise CPU and memory sizing.

**Why B is incorrect:**
Machine types do not configure networking.

**Why C is incorrect:**
Cloud Armor is independent.

**Why D is incorrect:**
IAM is unrelated.

---

## Question 8

**Correct Answer: A**

**Why A is correct:**
Audit Logs capture administrative actions and API activity.

**Why B is incorrect:**
Build logs cover CI/CD.

**Why C is incorrect:**
VPC Peering logs are not a primary audit source.

**Why D is incorrect:**
Deployment logs do not provide comprehensive administrative auditing.

---

## Question 9

**Correct Answer: B**

**Why B is correct:**
BigQuery is designed for large-scale analytics using SQL.

**Why A is incorrect:**
Cloud SQL is a transactional database.

**Why C is incorrect:**
Filestore is shared file storage.

**Why D is incorrect:**
Compute Engine would require self-managed analytics infrastructure.

---

## Question 10

**Correct Answer: B**

**Why B is correct:**
Infrastructure as Code enables repeatable, auditable deployments.

**Why A is incorrect:**
Manual changes are difficult to track.

**Why C is incorrect:**
Email is not deployment automation.

**Why D is incorrect:**
Screenshots are not source control.

---

## Question 11

**Correct Answer: B**

**Why B is correct:**
Service accounts provide identities for workloads.

**Why A is incorrect:**
Network tags are used for networking rules.

**Why C is incorrect:**
Labels organize resources.

**Why D is incorrect:**
Folders organize projects.

---

## Question 12

**Correct Answer: B**

**Why B is correct:**
Cloud VPN provides encrypted connectivity between Google Cloud and on-premises environments.

**Why A is incorrect:**
Cloud CDN accelerates content delivery.

**Why C is incorrect:**
Artifact Registry stores artifacts.

**Why D is incorrect:**
Cloud DNS manages name resolution.

---

## Question 13

**Correct Answer: A**

**Why A is correct:**
Monitoring alert policies notify administrators when metrics exceed thresholds.

**Why B is incorrect:**
Lifecycle rules manage storage objects.

**Why C is incorrect:**
Build triggers are unrelated.

**Why D is incorrect:**
Cloud Armor provides security controls.

---

## Question 14

**Correct Answer: B**

**Why B is correct:**
Retention Policies prevent deletion of objects during a specified retention period.

**Why A is incorrect:**
Lifecycle rules manage transitions and deletion schedules.

**Why C is incorrect:**
Cloud NAT is networking.

**Why D is incorrect:**
Flow Logs collect traffic metadata.

---

## Question 15

**Correct Answer: B**

**Why B is correct:**
Ingress traffic requires a firewall rule allowing TCP port 80.

**Why A is incorrect:**
Cloud NAT provides outbound connectivity.

**Why C is incorrect:**
Service account keys are unrelated.

**Why D is incorrect:**
Cloud Scheduler does not manage network access.

---

## Question 16

**Correct Answer: B**

**Why B is correct:**
Cloud Functions is designed for event-driven serverless execution.

**Why A is incorrect:**
Compute Engine requires VM management.

**Why C is incorrect:**
Filestore is storage.

**Why D is incorrect:**
Interconnect provides networking.

---

## Question 17

**Correct Answer: C**

**Why C is correct:**
VPC Flow Logs provide metadata about network traffic.

**Why A is incorrect:**
Build logs are unrelated.

**Why B is incorrect:**
Audit Logs focus on API activity.

**Why D is incorrect:**
Artifact Registry logs are unrelated.

---

## Question 18

**Correct Answer: B**

**Why B is correct:**
A regional managed instance group distributes instances across zones for resilience.

**Why A is incorrect:**
Single-zone deployments create a failure risk.

**Why C is incorrect:**
Local SSD does not provide availability.

**Why D is incorrect:**
Larger VMs remain single points of failure.

---

## Question 19

**Correct Answer: C**

**Why C is correct:**
Viewer provides read-only access consistent with least privilege.

**Why A is incorrect:**
Owner grants excessive permissions.

**Why B is incorrect:**
Editor allows modifications.

**Why D is incorrect:**
Project Creator is unrelated.

---

## Question 20

**Correct Answer: A**

**Why A is correct:**
Health check failures commonly cause load balancers to stop routing traffic to backends.

**Why B is incorrect:**
Storage lifecycle rules are unrelated.

**Why C is incorrect:**
Billing exports do not affect availability.

**Why D is incorrect:**
Artifact cleanup policies do not affect running services.

---

## Domain Coverage Validation

* Setup Cloud Solution Environment: Q1, Q2, Q10
* Plan & Configure Cloud Solution: Q6, Q7, Q9, Q12, Q18
* Deploy & Implement Cloud Solution: Q4, Q5, Q11, Q15, Q16
* Ensure Successful Operation: Q8, Q13, Q17, Q20
* Configure Access & Security: Q3, Q14, Q19

Total Questions: 20
Questions with 4 options: 20/20
Domains represented: 5/5
Duplicate questions from Exams 1–3: None
