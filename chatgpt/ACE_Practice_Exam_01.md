# ACE_Practice_Exam_01.md

# Google Cloud Associate Cloud Engineer Practice Exam 01

## Questions

### Question 1

A company wants to organize resources for separate development, testing, and production environments. They need centralized billing while allowing each environment to have independent IAM policies.

What should you do?

A. Create three VPC networks in a single project
B. Create three folders under one project
C. Create separate projects under a single billing account
D. Create separate organizations for each environment

---

### Question 2

Your team needs to deploy Compute Engine instances that must always use the latest approved startup configuration.

What should you use?

A. Custom machine types
B. Instance templates
C. Labels
D. Sole-tenant nodes

---

### Question 3

You need to grant a developer permission to view Compute Engine instances but prevent modification.

Which IAM role should you assign?

A. Compute Admin
B. Owner
C. Compute Viewer
D. Editor

---

### Question 4

A startup wants to deploy a containerized web application without managing Kubernetes clusters or virtual machines.

Which service should they use?

A. Compute Engine
B. Google Kubernetes Engine
C. Cloud Run
D. Bare Metal Solution

---

### Question 5

A virtual machine is experiencing increased CPU utilization. You want to investigate historical metrics.

Which service should you use?

A. Cloud Logging
B. Cloud Monitoring
C. Cloud Build
D. Cloud Scheduler

---

### Question 6

You need to store infrequently accessed backup files at the lowest storage cost. Retrieval time is not critical.

Which Cloud Storage class should you choose?

A. Standard
B. Nearline
C. Coldline
D. Archive

---

### Question 7

You want to connect securely to a Linux VM without opening port 22 to the internet.

What should you use?

A. Cloud NAT
B. Identity-Aware Proxy TCP forwarding
C. External IP and SSH
D. VPN Gateway

---

### Question 8

A company wants all audit logs retained and searchable for security investigations.

Which service should be configured?

A. Cloud Build
B. Cloud Logging
C. Cloud Deploy
D. Artifact Registry

---

### Question 9

Your application requires a managed relational database for PostgreSQL.

Which service should you use?

A. BigQuery
B. Firestore
C. Cloud SQL for PostgreSQL
D. Cloud Storage

---

### Question 10

You need to automatically create infrastructure from source-controlled configuration files.

What should you use?

A. Cloud Shell Editor only
B. Deployment Manager or Infrastructure as Code tools such as Terraform
C. SSH scripts executed manually
D. Google Docs templates

---

### Question 11

A VM must access Cloud Storage buckets. You want to avoid storing service account keys on disk.

What is the recommended approach?

A. Create and download a JSON key
B. Use the VM's attached service account
C. Use a personal Gmail account
D. Store credentials in Cloud Storage

---

### Question 12

You need to distribute traffic across multiple VM instances in different zones.

What should you deploy?

A. Managed instance group with load balancing
B. Single large VM
C. Cloud Scheduler
D. Cloud Functions trigger

---

### Question 13

A team accidentally deleted an important VM. Management wants to reduce the risk of future accidental deletions.

What should you enable?

A. Secure Boot
B. VM deletion protection
C. Confidential VM
D. Cloud Armor

---

### Question 14

An application needs private outbound internet access from VMs that do not have external IP addresses.

Which service should you configure?

A. Cloud NAT
B. Cloud CDN
C. Cloud Armor
D. Cloud DNS

---

### Question 15

You need to identify all resources belonging to the Finance department across multiple projects.

What should you use?

A. Machine types
B. Labels
C. Regions
D. Service accounts

---

### Question 16

A company requires notifications whenever CPU utilization exceeds 80% for five minutes.

What should you configure?

A. Logging sink
B. Monitoring alert policy
C. VPC firewall rule
D. Cloud Build trigger

---

### Question 17

You need to give a contractor temporary access to manage a specific Cloud Storage bucket and nothing else.

Which principle should guide your configuration?

A. Maximum availability
B. Shared responsibility
C. Least privilege
D. Fault tolerance

---

### Question 18

Your application receives unpredictable traffic spikes. You want automatic horizontal scaling with minimal operational effort.

Which solution is best?

A. Single large Compute Engine VM
B. Manual VM scaling
C. Cloud Run
D. Dedicated physical servers

---

### Question 19

A project requires a custom VPC network with manually defined IP ranges.

Which VPC mode should you select?

A. Auto mode VPC
B. Legacy network
C. Custom mode VPC
D. Shared VPC only

---

### Question 20

You need to troubleshoot why a VM cannot communicate with another VM within the same VPC.

What should you check first?

A. Billing account status only
B. Firewall rules and network tags
C. Cloud Build logs
D. Artifact Registry permissions

---

# Answer Key and Explanations

## Question 1

**Correct Answer: C**

**Why C is correct:**
Projects are the primary isolation boundary in Google Cloud. Separate projects provide independent IAM, quotas, APIs, and resources while allowing centralized billing through a single billing account.

**Why A is incorrect:**
Separate VPCs do not provide project-level isolation.

**Why B is incorrect:**
Folders cannot exist under projects. Projects exist under folders.

**Why D is incorrect:**
Organizations represent enterprise boundaries and would be unnecessary.

---

## Question 2

**Correct Answer: B**

**Why B is correct:**
Instance templates provide standardized VM configurations and are commonly used with managed instance groups.

**Why A is incorrect:**
Custom machine types define resource sizing only.

**Why C is incorrect:**
Labels are metadata tags.

**Why D is incorrect:**
Sole-tenant nodes address hardware isolation requirements.

---

## Question 3

**Correct Answer: C**

**Why C is correct:**
Compute Viewer grants read-only access to Compute Engine resources.

**Why A is incorrect:**
Compute Admin allows modifications.

**Why B is incorrect:**
Owner grants excessive permissions.

**Why D is incorrect:**
Editor permits resource changes.

---

## Question 4

**Correct Answer: C**

**Why C is correct:**
Cloud Run provides fully managed serverless container execution without cluster management.

**Why A is incorrect:**
Compute Engine requires VM management.

**Why B is incorrect:**
GKE requires Kubernetes cluster administration.

**Why D is incorrect:**
Bare Metal Solution is designed for specialized workloads.

---

## Question 5

**Correct Answer: B**

**Why B is correct:**
Cloud Monitoring stores metrics, dashboards, and performance history.

**Why A is incorrect:**
Cloud Logging focuses on logs rather than metrics.

**Why C is incorrect:**
Cloud Build handles CI/CD.

**Why D is incorrect:**
Cloud Scheduler runs scheduled jobs.

---

## Question 6

**Correct Answer: D**

**Why D is correct:**
Archive Storage offers the lowest storage cost for rarely accessed data.

**Why A is incorrect:**
Standard is optimized for frequent access.

**Why B is incorrect:**
Nearline targets monthly access.

**Why C is incorrect:**
Coldline is cheaper than Nearline but more expensive than Archive.

---

## Question 7

**Correct Answer: B**

**Why B is correct:**
IAP TCP forwarding enables secure administrative access without exposing SSH ports publicly.

**Why A is incorrect:**
Cloud NAT provides outbound connectivity.

**Why C is incorrect:**
This exposes SSH to the internet.

**Why D is incorrect:**
VPN solves network connectivity, not secure administrative access.

---

## Question 8

**Correct Answer: B**

**Why B is correct:**
Cloud Logging centralizes audit logs and operational logs for analysis and retention.

**Why A is incorrect:**
Cloud Build is CI/CD.

**Why C is incorrect:**
Cloud Deploy handles release management.

**Why D is incorrect:**
Artifact Registry stores software artifacts.

---

## Question 9

**Correct Answer: C**

**Why C is correct:**
Cloud SQL provides managed PostgreSQL, MySQL, and SQL Server databases.

**Why A is incorrect:**
BigQuery is an analytics warehouse.

**Why B is incorrect:**
Firestore is a NoSQL database.

**Why D is incorrect:**
Cloud Storage is object storage.

---

## Question 10

**Correct Answer: B**

**Why B is correct:**
Infrastructure as Code ensures repeatable, version-controlled deployments.

**Why A is incorrect:**
Cloud Shell Editor alone is not IaC.

**Why C is incorrect:**
Manual scripting lacks governance and consistency.

**Why D is incorrect:**
Google Docs cannot provision infrastructure.

---

## Question 11

**Correct Answer: B**

**Why B is correct:**
Attached service accounts use short-lived credentials automatically managed by Google.

**Why A is incorrect:**
Long-lived keys increase security risk.

**Why C is incorrect:**
Personal accounts should not be used by workloads.

**Why D is incorrect:**
Storing credentials in Cloud Storage is insecure.

---

## Question 12

**Correct Answer: A**

**Why A is correct:**
Managed instance groups combined with load balancers provide scalability and high availability.

**Why B is incorrect:**
A single VM is a single point of failure.

**Why C is incorrect:**
Cloud Scheduler does not distribute traffic.

**Why D is incorrect:**
Triggers are unrelated to load balancing.

---

## Question 13

**Correct Answer: B**

**Why B is correct:**
Deletion protection prevents accidental VM deletion.

**Why A is incorrect:**
Secure Boot protects startup integrity.

**Why C is incorrect:**
Confidential VM protects memory.

**Why D is incorrect:**
Cloud Armor protects applications from attacks.

---

## Question 14

**Correct Answer: A**

**Why A is correct:**
Cloud NAT provides internet egress for private VMs without public IPs.

**Why B is incorrect:**
Cloud CDN caches content.

**Why C is incorrect:**
Cloud Armor provides security controls.

**Why D is incorrect:**
Cloud DNS manages DNS records.

---

## Question 15

**Correct Answer: B**

**Why B is correct:**
Labels enable organization, filtering, billing analysis, and reporting.

**Why A is incorrect:**
Machine types do not identify ownership.

**Why C is incorrect:**
Regions indicate geography.

**Why D is incorrect:**
Service accounts identify identities.

---

## Question 16

**Correct Answer: B**

**Why B is correct:**
Alerting policies in Cloud Monitoring trigger notifications when metric thresholds are crossed.

**Why A is incorrect:**
Logging sinks export logs.

**Why C is incorrect:**
Firewall rules manage traffic.

**Why D is incorrect:**
Build triggers start CI/CD pipelines.

---

## Question 17

**Correct Answer: C**

**Why C is correct:**
Least privilege grants only the permissions necessary for a task.

**Why A is incorrect:**
Availability concerns uptime, not access scope.

**Why B is incorrect:**
Shared responsibility defines security ownership.

**Why D is incorrect:**
Fault tolerance addresses resilience.

---

## Question 18

**Correct Answer: C**

**Why C is correct:**
Cloud Run automatically scales based on incoming requests and requires minimal operational management.

**Why A is incorrect:**
A single VM cannot scale automatically.

**Why B is incorrect:**
Manual scaling is operationally expensive.

**Why D is incorrect:**
Dedicated hardware increases management burden.

---

## Question 19

**Correct Answer: C**

**Why C is correct:**
Custom mode VPC allows manual subnet and IP-range definition.

**Why A is incorrect:**
Auto mode automatically creates subnets.

**Why B is incorrect:**
Legacy networks are deprecated.

**Why D is incorrect:**
Shared VPC is a resource-sharing model, not a VPC mode.

---

## Question 20

**Correct Answer: B**

**Why B is correct:**
Firewall rules and network tags are among the most common causes of VM communication issues and should be checked first.

**Why A is incorrect:**
Billing rarely affects internal connectivity.

**Why C is incorrect:**
Cloud Build is unrelated.

**Why D is incorrect:**
Artifact Registry permissions do not affect VM networking.

---

## Domain Coverage Validation

* Setup Cloud Solution Environment: Q1, Q2, Q10, Q15
* Plan & Configure Cloud Solution: Q6, Q9, Q12, Q19
* Deploy & Implement Cloud Solution: Q4, Q11, Q14, Q18
* Ensure Successful Operation: Q5, Q8, Q13, Q16, Q20
* Configure Access & Security: Q3, Q7, Q17

Total Questions: 20
Questions with 4 options: 20/20
Domains represented: 5/5
Duplicate questions: None within exam
