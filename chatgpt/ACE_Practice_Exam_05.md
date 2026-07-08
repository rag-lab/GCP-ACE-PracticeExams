# ACE_Practice_Exam_05.md

# Google Cloud Associate Cloud Engineer Practice Exam 05

## Questions

### Question 1

Your organization wants all projects to use only approved Google Cloud regions for compliance reasons.

What is the most effective way to enforce this requirement?

A. Create firewall rules in every project
    B. Use an Organization Policy constraint for resource locations
C. Use labels to identify approved regions
D. Configure Cloud Monitoring alerts

---

### Question 2

A newly created project cannot create Compute Engine instances.

What should you verify first?

    A. Whether the Compute Engine API is enabled
B. Whether Cloud Logging is enabled
C. Whether VPC Flow Logs are enabled
D. Whether Cloud CDN is configured

---

### Question 3

A security administrator wants to review which users have access to a project and what permissions they possess.

Which tool or capability should they use?

    A. IAM Policy Viewer in the Google Cloud Console
B. Cloud Build History
C. Cloud Scheduler Jobs
D. Cloud Storage Browser

---

### Question 4

You need to deploy an application to VMs and ensure that new instances are automatically created when CPU utilization exceeds 70%.

Which solution should you implement?

    A. Managed Instance Group with Autoscaling
B. Cloud Storage Lifecycle Management
C. Cloud Scheduler Cron Job
D. Manual VM Deployment

---

### Question 5

A team wants to deploy application updates with minimal downtime across a Managed Instance Group.

Which feature should be used?

    A. Rolling Updates
B. VPC Flow Logs
C. Cloud NAT
D. Cloud DNS

---

### Question 6

A company needs object storage for backups that are typically restored once every quarter.

Which Cloud Storage class is most appropriate?

A. Standard
B. Nearline
    C. Coldline
D. Local SSD

---

### Question 7

A Compute Engine VM stores temporary processing data that can be recreated if lost. The workload requires maximum disk performance.

Which storage option should be selected?

A. Archive Storage
B. Persistent Disk Balanced
    C. Local SSD
D. Cloud Storage

---

### Question 8

A security analyst needs to determine who deleted a VM last week.

Which logging source should be investigated?

    A. Audit Logs
B. VPC Flow Logs
C. Cloud Monitoring Metrics
D. Cloud Build Logs

---

### Question 9

A development team needs a NoSQL document database that automatically scales and requires minimal operational management.

Which service should be selected?

A. Cloud SQL
    B. Firestore
C. Filestore
D. Compute Engine

---

### Question 10

Your organization requires all infrastructure deployments to be reproducible and auditable.

What is the recommended deployment approach?

    A. Infrastructure as Code managed through source control
B. Manual Console Configuration
C. Email-Based Change Tracking
D. Shared Administrative Accounts

---

### Question 11

A VM workload must access a BigQuery dataset securely without storing credentials locally.

What is the recommended approach?

A. Download a service account key to the VM
    B. Use the VM's attached service account
C. Use a personal user account
D. Store credentials in a Cloud Storage bucket

---

### Question 12

A company wants private communication between two VPC networks in Google Cloud without traversing the public internet.

Which service should be used?

A. Cloud CDN
    B. VPC Peering
C. Cloud Scheduler
D. Artifact Registry

---

### Question 13

An operations team wants to be alerted when application latency exceeds a defined threshold.

Which Google Cloud service should be configured?

    A. Cloud Monitoring Alerting Policies
B. Cloud Storage Lifecycle Rules
C. Cloud VPN
D. Cloud Build Triggers

---

### Question 14

A company wants to protect internet-facing applications from common web attacks such as SQL injection and cross-site scripting.

Which service should be implemented?

A. Cloud NAT
    B. Cloud Armor
C. Cloud DNS
D. Cloud Scheduler

---

### Question 15

A web server running on Compute Engine is reachable internally but not from the internet.

What should be checked first?

    A. Firewall rules and external IP configuration
B. BigQuery permissions
C. Cloud Build logs
D. Cloud Storage retention policies

---

### Question 16

Your organization wants a centrally managed network that can be used by application projects owned by different teams.

Which architecture is recommended?

A. Separate VPC per project with no connectivity
    B. Shared VPC
C. Local SSD Storage
D. Dedicated Cloud Shell instances

---

### Question 17

A company wants detailed visibility into traffic entering and leaving VM network interfaces.

Which feature provides this information?

A. Audit Logs
B. Cloud Build Logs
    C. VPC Flow Logs
D. Cloud Deploy Logs

---

### Question 18

A critical application requires deployment across multiple regions to improve disaster recovery capabilities.

Which design best meets this goal?

A. Single VM in one zone
B. Single Regional Managed Instance Group
    C. Multi-region architecture with load balancing
D. Local SSD replication

---

### Question 19

A contractor needs temporary read access to Cloud Storage objects within a specific bucket.

Which role is most appropriate?

    A. Storage Object Viewer on the bucket
B. Owner on the project
C. Editor on the organization
D. Storage Admin on all projects

---

### Question 20

Users report intermittent application failures. You need to investigate application logs generated by containers running on Cloud Run.

Which service should you use?

    A. Cloud Logging
B. Cloud DNS
C. Cloud Scheduler
D. Cloud Storage

---

# Answer Key and Explanations

## Question 1

**Correct Answer: B**

**Why B is correct:**
Organization Policy constraints can restrict resource deployment to approved regions across the organization.

**Why A is incorrect:**
Firewall rules do not control resource locations.

**Why C is incorrect:**
Labels identify resources but do not enforce compliance.

**Why D is incorrect:**
Monitoring alerts detect issues but do not prevent violations.

---

## Question 2

**Correct Answer: A**

**Why A is correct:**
Compute Engine resources cannot be created until the Compute Engine API is enabled in the project.

**Why B is incorrect:**
Logging is not required for VM creation.

**Why C is incorrect:**
Flow Logs are optional monitoring features.

**Why D is incorrect:**
Cloud CDN is unrelated.

---

## Question 3

**Correct Answer: A**

**Why A is correct:**
IAM policies provide visibility into members, roles, and permissions assigned within a project.

**Why B is incorrect:**
Cloud Build tracks builds.

**Why C is incorrect:**
Scheduler manages jobs.

**Why D is incorrect:**
Storage Browser only manages storage resources.

---

## Question 4

**Correct Answer: A**

**Why A is correct:**
Managed Instance Groups support autoscaling based on metrics such as CPU utilization.

**Why B is incorrect:**
Lifecycle Management handles storage objects.

**Why C is incorrect:**
Scheduler cannot automatically scale VMs.

**Why D is incorrect:**
Manual deployment does not provide automatic scaling.

---

## Question 5

**Correct Answer: A**

**Why A is correct:**
Rolling updates gradually replace instances while maintaining service availability.

**Why B is incorrect:**
Flow Logs provide network visibility.

**Why C is incorrect:**
Cloud NAT provides outbound internet access.

**Why D is incorrect:**
DNS is unrelated to update strategies.

---

## Question 6

**Correct Answer: C**

**Why C is correct:**
Coldline Storage is designed for data accessed infrequently, such as quarterly backups.

**Why A is incorrect:**
Standard is optimized for frequent access.

**Why B is incorrect:**
Nearline is typically used for monthly access patterns.

**Why D is incorrect:**
Local SSD is temporary VM-attached storage.

---

## Question 7

**Correct Answer: C**

**Why C is correct:**
Local SSD provides extremely high throughput and low latency for temporary data.

**Why A is incorrect:**
Archive is long-term storage.

**Why B is incorrect:**
Persistent Disk offers durability but lower performance.

**Why D is incorrect:**
Cloud Storage is object storage.

---

## Question 8

**Correct Answer: A**

**Why A is correct:**
Audit Logs record administrative actions such as VM creation and deletion.

**Why B is incorrect:**
Flow Logs capture network traffic metadata.

**Why C is incorrect:**
Monitoring metrics do not identify users.

**Why D is incorrect:**
Build logs record CI/CD activity.

---

## Question 9

**Correct Answer: B**

**Why B is correct:**
Firestore is a fully managed NoSQL document database with automatic scaling.

**Why A is incorrect:**
Cloud SQL is relational.

**Why C is incorrect:**
Filestore is shared file storage.

**Why D is incorrect:**
Compute Engine would require database administration.

---

## Question 10

**Correct Answer: A**

**Why A is correct:**
Infrastructure as Code ensures deployments are repeatable, versioned, and auditable.

**Why B is incorrect:**
Manual changes are difficult to track.

**Why C is incorrect:**
Email is not deployment automation.

**Why D is incorrect:**
Shared accounts violate security best practices.

---

## Question 11

**Correct Answer: B**

**Why B is correct:**
Attached service accounts provide secure, automatically managed credentials to workloads.

**Why A is incorrect:**
Downloaded keys increase security risk.

**Why C is incorrect:**
Personal accounts should not be used by workloads.

**Why D is incorrect:**
Credentials should not be stored in buckets.

---

## Question 12

**Correct Answer: B**

**Why B is correct:**
VPC Peering provides private communication between VPC networks using internal IP addresses.

**Why A is incorrect:**
Cloud CDN accelerates content delivery.

**Why C is incorrect:**
Scheduler is unrelated.

**Why D is incorrect:**
Artifact Registry stores software artifacts.

---

## Question 13

**Correct Answer: A**

**Why A is correct:**
Alerting Policies in Cloud Monitoring generate notifications based on metric thresholds.

**Why B is incorrect:**
Lifecycle rules manage storage.

**Why C is incorrect:**
VPN provides connectivity.

**Why D is incorrect:**
Build triggers start CI/CD workflows.

---

## Question 14

**Correct Answer: B**

**Why B is correct:**
Cloud Armor provides web application firewall (WAF) capabilities and DDoS protection.

**Why A is incorrect:**
Cloud NAT handles outbound connectivity.

**Why C is incorrect:**
Cloud DNS resolves names.

**Why D is incorrect:**
Scheduler executes jobs.

---

## Question 15

**Correct Answer: A**

**Why A is correct:**
Internet accessibility depends primarily on firewall rules and proper external IP assignment.

**Why B is incorrect:**
BigQuery permissions do not affect web traffic.

**Why C is incorrect:**
Build logs are unrelated.

**Why D is incorrect:**
Retention policies affect storage objects.

---

## Question 16

**Correct Answer: B**

**Why B is correct:**
Shared VPC centralizes network administration while allowing separate application projects.

**Why A is incorrect:**
Separate isolated networks increase operational complexity.

**Why C is incorrect:**
Storage is unrelated.

**Why D is incorrect:**
Cloud Shell is a development environment.

---

## Question 17

**Correct Answer: C**

**Why C is correct:**
VPC Flow Logs provide network traffic metadata for troubleshooting and analysis.

**Why A is incorrect:**
Audit Logs track API activity.

**Why B is incorrect:**
Build logs are unrelated.

**Why D is incorrect:**
Deploy logs relate to deployments.

---

## Question 18

**Correct Answer: C**

**Why C is correct:**
Multi-region architectures improve resilience against regional failures and support disaster recovery objectives.

**Why A is incorrect:**
Single-zone deployments are vulnerable to outages.

**Why B is incorrect:**
A regional deployment protects against zone failures but not regional failures.

**Why D is incorrect:**
Local SSD does not provide cross-region resiliency.

---

## Question 19

**Correct Answer: A**

**Why A is correct:**
Storage Object Viewer grants read-only access to bucket objects while following least-privilege principles.

**Why B is incorrect:**
Owner grants excessive permissions.

**Why C is incorrect:**
Organization-wide Editor is far too broad.

**Why D is incorrect:**
Storage Admin exceeds the stated requirement.

---

## Question 20

**Correct Answer: A**

**Why A is correct:**
Cloud Logging collects and stores Cloud Run container logs for troubleshooting.

**Why B is incorrect:**
Cloud DNS manages DNS records.

**Why C is incorrect:**
Scheduler executes scheduled jobs.

**Why D is incorrect:**
Cloud Storage is not the primary log analysis platform.

---

## Domain Coverage Validation

* Setup Cloud Solution Environment: Q1, Q2, Q3, Q10
* Plan & Configure Cloud Solution: Q6, Q7, Q9, Q12, Q16, Q18
* Deploy & Implement Cloud Solution: Q4, Q5, Q11, Q15
* Ensure Successful Operation: Q8, Q13, Q17, Q20
* Configure Access & Security: Q14, Q19

Total Questions: 20
Questions with 4 options: 20/20
Domains represented: 5/5
Duplicate questions from Exams 1–4: None
