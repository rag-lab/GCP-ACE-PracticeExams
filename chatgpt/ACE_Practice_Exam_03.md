# ACE_Practice_Exam_03.md

# Google Cloud Associate Cloud Engineer Practice Exam 03

## Questions

### Question 1

Your organization wants to enforce a policy preventing project owners from creating external IP addresses on VMs.

What should you use?

A. VPC firewall rules
    B. Organization Policy constraints
C. Cloud NAT
D. IAM Conditions only

---

### Question 2

A team needs a temporary Linux administration environment with preconfigured Google Cloud tools and browser-based access.

Which service should they use?

A. Compute Engine
B. Cloud Shell
    C. Cloud Run
D. Cloud Storage

---

### Question 3

A developer needs permission to create Cloud Storage buckets but should not be able to modify IAM policies.

Which role is the best fit?

    A. Storage Admin
B. Owner
C. Project IAM Admin
D. Organization Administrator

---

### Question 4

You need to deploy a stateless application that automatically scales based on HTTP request volume and can scale to zero when idle.

Which service is the best choice?

A. Compute Engine
B. Google Kubernetes Engine Standard
    C. Cloud Run
D. Filestore

---

### Question 5

A VM in a managed instance group becomes unhealthy.

What is the expected behavior?

A. The instance continues running indefinitely
    B. The instance is automatically repaired or recreated
C. The project is automatically restarted
D. The VM is moved to another organization

---

### Question 6

Your company wants to transfer 50 TB of archival data to Google Cloud over the network. Cost is important, but the transfer can take several days.

Which approach is most appropriate?

A. Upload through Cloud Console manually
    B. Use Storage Transfer Service or gsutil
C. Burn DVDs and ship them to Google
D. Use Cloud SQL import

---

### Question 7

A web application stores user-uploaded images that must be highly durable and accessible from anywhere.

Which service should store the images?

A. Persistent Disk
B. Local SSD
    C. Cloud Storage
D. Cloud SQL

---

### Question 8

You need to view detailed information about API requests made against project resources for security auditing.

Which logs should you review?

A. VPC Flow Logs only
    B. Audit Logs
C. Application logs only
D. Build logs

---

### Question 9

A company wants to deploy a database requiring automatic backups, patching, and high availability with minimal operational overhead.

Which service should be selected?

A. Compute Engine self-managed database
    B. Cloud SQL High Availability configuration
C. Local SSD storage cluster
D. Cloud Storage bucket

---

### Question 10

Your application requires communication between VMs using private IP addresses only.

What should you configure?

A. External IP addresses on every VM
    B. VMs within the same VPC network and appropriate firewall rules
C. Public load balancers only
D. Cloud CDN

---

### Question 11

A team wants infrastructure deployments to be repeatable and version controlled.

What is the recommended approach?

A. Manual console deployments
    B. Infrastructure as Code using Terraform
C. Spreadsheet-based resource tracking
D. Shared screenshots of configurations

---

### Question 12

You need to grant a user access to a single Cloud Storage bucket without granting project-wide access.

What should you do?

A. Grant Owner at the organization level
    B. Apply IAM permissions directly on the bucket
C. Grant Editor at the project level
D. Make the bucket public

---

### Question 13

A production application experiences occasional spikes in latency. You need visibility into CPU, memory, and request metrics over time.

Which service should you use?

    A. Cloud Monitoring
B. Cloud Deploy
C. Artifact Registry
D. Cloud Scheduler

---

### Question 14

A VM needs to access Google APIs privately without using a public IP address.

Which feature should be considered?

A. Cloud CDN
    B. Private Google Access
C. External Load Balancer
D. Cloud Armor

---

### Question 15

A security review finds several users have Editor permissions but only require read access.

What action should you take?

    A. Replace Editor with Viewer-level roles where appropriate
B. Grant Owner instead
C. Disable audit logging
D. Create additional service accounts

---

### Question 16

Your organization needs Kubernetes clusters shared by multiple teams while minimizing management effort.

Which service is most appropriate?

    A. GKE Autopilot
B. Local Kubernetes on Compute Engine VMs
C. Bare Metal Solution
D. Local SSD

---

### Question 17

A company wants to identify network traffic allowed or denied by firewall rules.

Which logging feature should be enabled?

A. Cloud Build Logs
    B. Firewall Rules Logging
C. Cloud Storage Access Logs only
D. Cloud Deploy Logs

---

### Question 18

A workload requires very high IOPS and low-latency temporary storage attached directly to a VM.

Which storage option is best?

A. Archive Storage
B. Nearline Storage
    C. Local SSD
D. Filestore

---

### Question 19

Your team wants to automate VM creation based on changing demand.

Which combination is most appropriate?

    A. Managed Instance Group with Autoscaling
B. Single VM with monitoring alerts
C. Manual deployment from Cloud Shell
D. Cloud Storage lifecycle rules

---

### Question 20

A user reports receiving "permission denied" errors when accessing a Google Cloud resource.

What should you investigate first?

    A. IAM roles and permissions assigned to the user
B. Billing reports
C. Machine type configuration
D. Cloud Storage lifecycle policies

---

# Answer Key and Explanations

## Question 1

**Correct Answer: B**

**Why B is correct:**
Organization Policy constraints can enforce restrictions across folders and projects, including preventing external IP creation.

**Why A is incorrect:**
Firewall rules do not prevent external IP assignment.

**Why C is incorrect:**
Cloud NAT provides outbound connectivity.

**Why D is incorrect:**
IAM Conditions alone do not provide this organization-wide control.

---

## Question 2

**Correct Answer: B**

**Why B is correct:**
Cloud Shell provides browser-based access with Google Cloud CLI tools preinstalled.

**Why A is incorrect:**
Compute Engine requires provisioning and management.

**Why C is incorrect:**
Cloud Run runs containers.

**Why D is incorrect:**
Cloud Storage is object storage.

---

## Question 3

**Correct Answer: A**

**Why A is correct:**
Storage Admin manages storage resources without broader project administration.

**Why B is incorrect:**
Owner grants excessive access.

**Why C is incorrect:**
IAM administration is unrelated.

**Why D is incorrect:**
Organization administration is far broader than required.

---

## Question 4

**Correct Answer: C**

**Why C is correct:**
Cloud Run automatically scales based on traffic and can scale to zero.

**Why A is incorrect:**
Compute Engine requires capacity management.

**Why B is incorrect:**
GKE provides orchestration but typically requires more operational effort.

**Why D is incorrect:**
Filestore is a storage service.

---

## Question 5

**Correct Answer: B**

**Why B is correct:**
Managed Instance Groups provide self-healing by automatically recreating unhealthy instances.

**Why A is incorrect:**
This defeats self-healing functionality.

**Why C is incorrect:**
Projects are not restarted.

**Why D is incorrect:**
Organizations are unrelated.

---

## Question 6

**Correct Answer: B**

**Why B is correct:**
Storage Transfer Service and gsutil are common methods for large-scale network-based data migrations.

**Why A is incorrect:**
Manual uploads do not scale well.

**Why C is incorrect:**
Physical shipment is not appropriate here.

**Why D is incorrect:**
Cloud SQL imports database data, not general files.

---

## Question 7

**Correct Answer: C**

**Why C is correct:**
Cloud Storage provides durable, scalable object storage suitable for user-uploaded content.

**Why A is incorrect:**
Persistent Disk is designed for VM-attached storage.

**Why B is incorrect:**
Local SSD is temporary.

**Why D is incorrect:**
Cloud SQL is a relational database.

---

## Question 8

**Correct Answer: B**

**Why B is correct:**
Audit Logs record administrative and data-access activities for compliance and investigations.

**Why A is incorrect:**
Flow Logs focus on network traffic.

**Why C is incorrect:**
Application logs may not capture administrative actions.

**Why D is incorrect:**
Build logs relate to CI/CD.

---

## Question 9

**Correct Answer: B**

**Why B is correct:**
Cloud SQL provides managed operations, backups, patching, and HA options.

**Why A is incorrect:**
Self-managed databases require operational maintenance.

**Why C is incorrect:**
Storage alone does not provide database services.

**Why D is incorrect:**
Cloud Storage is not a database platform.

---

## Question 10

**Correct Answer: B**

**Why B is correct:**
Private communication occurs through VPC networking and properly configured firewall rules.

**Why A is incorrect:**
External IPs are unnecessary.

**Why C is incorrect:**
Load balancers are not required for basic VM-to-VM communication.

**Why D is incorrect:**
Cloud CDN accelerates content delivery.

---

## Question 11

**Correct Answer: B**

**Why B is correct:**
Terraform provides version-controlled, repeatable infrastructure deployments.

**Why A is incorrect:**
Manual deployments introduce inconsistency.

**Why C is incorrect:**
Spreadsheets cannot provision infrastructure.

**Why D is incorrect:**
Screenshots are not automation.

---

## Question 12

**Correct Answer: B**

**Why B is correct:**
IAM can be applied directly to buckets for fine-grained access control.

**Why A is incorrect:**
Organization-level Owner is excessive.

**Why C is incorrect:**
Project-level Editor grants unnecessary access.

**Why D is incorrect:**
Public access violates least privilege.

---

## Question 13

**Correct Answer: A**

**Why A is correct:**
Cloud Monitoring provides dashboards, metrics, and alerting capabilities.

**Why B is incorrect:**
Cloud Deploy manages releases.

**Why C is incorrect:**
Artifact Registry stores artifacts.

**Why D is incorrect:**
Cloud Scheduler runs jobs.

---

## Question 14

**Correct Answer: B**

**Why B is correct:**
Private Google Access allows VMs without public IPs to reach Google APIs.

**Why A is incorrect:**
Cloud CDN accelerates content.

**Why C is incorrect:**
Load balancers are unrelated.

**Why D is incorrect:**
Cloud Armor provides protection.

---

## Question 15

**Correct Answer: A**

**Why A is correct:**
Reducing permissions to the minimum required follows least-privilege principles.

**Why B is incorrect:**
Owner increases privileges.

**Why C is incorrect:**
Audit logging should remain enabled.

**Why D is incorrect:**
Additional service accounts do not solve excessive user permissions.

---

## Question 16

**Correct Answer: A**

**Why A is correct:**
GKE Autopilot reduces cluster management overhead while providing Kubernetes functionality.

**Why B is incorrect:**
Self-managed Kubernetes requires significant effort.

**Why C is incorrect:**
Bare Metal Solution is not optimized for this requirement.

**Why D is incorrect:**
Local SSD is storage only.

---

## Question 17

**Correct Answer: B**

**Why B is correct:**
Firewall Rules Logging records traffic evaluated by firewall rules.

**Why A is incorrect:**
Build logs are unrelated.

**Why C is incorrect:**
Storage logs do not capture firewall decisions.

**Why D is incorrect:**
Deployment logs are unrelated.

---

## Question 18

**Correct Answer: C**

**Why C is correct:**
Local SSD provides extremely high IOPS and low latency for temporary data.

**Why A is incorrect:**
Archive Storage is optimized for long-term retention.

**Why B is incorrect:**
Nearline targets infrequent access.

**Why D is incorrect:**
Filestore is network-attached storage.

---

## Question 19

**Correct Answer: A**

**Why A is correct:**
Managed Instance Groups support autoscaling based on metrics and demand.

**Why B is incorrect:**
A single VM cannot scale horizontally.

**Why C is incorrect:**
Manual deployment is not automatic.

**Why D is incorrect:**
Lifecycle rules manage storage objects.

---

## Question 20

**Correct Answer: A**

**Why A is correct:**
Permission errors are most commonly caused by missing IAM roles or permissions.

**Why B is incorrect:**
Billing does not generally create permission-denied errors.

**Why C is incorrect:**
Machine types do not affect authorization.

**Why D is incorrect:**
Lifecycle policies affect storage objects, not IAM.

---

## Domain Coverage Validation

* Setup Cloud Solution Environment: Q1, Q2, Q11
* Plan & Configure Cloud Solution: Q6, Q7, Q10, Q18
* Deploy & Implement Cloud Solution: Q4, Q9, Q14, Q16, Q19
* Ensure Successful Operation: Q5, Q8, Q13, Q17
* Configure Access & Security: Q3, Q12, Q15, Q20

Total Questions: 20
Questions with 4 options: 20/20
Domains represented: 5/5
Duplicate questions from Exams 1–2: None
