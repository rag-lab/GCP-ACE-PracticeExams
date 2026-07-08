# Google Cloud Associate Cloud Engineer
## Practice Exam 8

---

**Total Questions:** 20
**Time Allowed:** 45 minutes (suggested)
**Passing Score:** 70% (14/20)
**Format:** Multiple choice, single correct answer

**Domain Coverage:**
| Domain | Weight | Questions |
|--------|--------|-----------|
| Section 1: Setting up a cloud solution environment | ~20% | 4 |
| Section 2: Planning and implementing a cloud solution | ~30% | 6 |
| Section 3: Ensuring successful operation of a cloud solution | ~30% | 6 |
| Section 4: Configuring access and security | ~20% | 4 |

**Difficulty Distribution:**
- Easy (25%): Questions 1, 4, 7, 11, 17
- Medium (50%): Questions 2, 3, 6, 8, 9, 12, 13, 15, 18, 20
- Hard (25%): Questions 5, 10, 14, 16, 19

---

## EXAM QUESTIONS

---

### Question 1
*(Easy | Section 1: Setting up a cloud solution environment)*

Your organization is deploying its first Google Cloud environment. The security team requires that no project-level changes to IAM bindings be made unless they are also allowed at the organization level. Which Google Cloud feature should you configure to enforce this requirement?

A. VPC Service Controls  
B. Organization Policy constraints  
C. Cloud Armor security policies  
D. IAM Conditions  

---

### Question 2
*(Medium | Section 1: Setting up a cloud solution environment)*

You are setting up billing for a new division within your company. The division will run multiple projects, and the finance team wants to receive an email alert when the monthly spend reaches 90% of $5,000. What is the correct sequence of steps?

A. Create a billing account → Link projects to the billing account → Create a budget for $5,000 → Add an alert threshold at 90%  
B. Create a project → Assign an Owner role to the finance team → Set a quota limit of $5,000  
C. Create a billing account → Enable the Billing API → Set a firewall rule to block spending above $5,000  
D. Link the project to a billing account → Create an audit log sink → Export logs to BigQuery for cost analysis  

---

### Question 3
*(Medium | Section 1: Setting up a cloud solution environment)*

Your company uses Google Workspace and wants to federate its existing IdP (Okta) so that employees can use their corporate credentials to access Google Cloud resources. Which feature should you configure?

A. Cloud Identity domain with manual user provisioning  
B. Workforce Identity Federation  
C. Service account impersonation  
D. IAM Conditions with identity-based attributes  

---

### Question 4
*(Easy | Section 1: Setting up a cloud solution environment)*

A developer needs to interact with Cloud Storage and BigQuery from their local machine using the gcloud CLI. They have authenticated with `gcloud auth login` but the APIs are returning errors. What is the most likely cause?

A. The developer's IAM role does not include the `iam.serviceAccounts.actAs` permission  
B. The required Cloud Storage and BigQuery APIs have not been enabled in the project  
C. The developer needs to configure a VPC firewall rule to allow outbound HTTPS  
D. The gcloud CLI version is incompatible with the current project's organization policy  

---

### Question 5
*(Hard | Section 2: Planning and implementing a cloud solution)*

A financial services company is designing a globally distributed transaction ledger that must support strongly consistent reads, horizontally scale to millions of transactions per second, and survive a regional outage without data loss. Which Google Cloud database service best meets all of these requirements?

A. Cloud SQL with Multi-Regional read replicas  
B. Firestore in Native mode with a multi-region configuration  
C. Cloud Spanner with a multi-region instance configuration  
D. AlloyDB Omni with synchronous cross-region replication  

---

### Question 6
*(Medium | Section 2: Planning and implementing a cloud solution)*

You need to deploy a stateless HTTP microservice that receives sporadic traffic, must scale to zero when idle to minimize cost, and should not require you to manage any underlying infrastructure. The service processes requests that complete within 30 seconds. Which compute option is most appropriate?

A. Compute Engine managed instance group with autoscaling  
B. GKE Autopilot cluster  
C. Cloud Run  
D. Cloud Run functions (2nd gen) with a 60-second timeout  

---

### Question 7
*(Easy | Section 2: Planning and implementing a cloud solution)*

A team needs to store infrequently accessed compliance archive files in Cloud Storage. The files will be read at most once per year and must be retained for 7 years. Which Cloud Storage class minimizes cost for this use case?

A. Standard  
B. Nearline  
C. Coldline  
D. Archive  

---

### Question 8
*(Medium | Section 2: Planning and implementing a cloud solution)*

Your organization's on-premises data center connects to Google Cloud using Cloud Interconnect. You need to ensure that traffic from on-premises to Google Cloud APIs (such as Cloud Storage) does not traverse the public internet. Which solution should you implement?

A. Cloud VPN with policy-based routing  
B. Private Google Access for on-premises hosts  
C. Cloud NAT gateway with custom route advertisements  
D. VPC peering with the Google-managed service producer network  

---

### Question 9
*(Medium | Section 2: Planning and implementing a cloud solution)*

You need to deploy a containerized application to GKE. The application's pods must not be accessible from the internet, but the pods must be able to pull images from Artifact Registry. The GKE cluster nodes should not have external IP addresses. Which cluster configuration should you choose?

A. Public GKE cluster with a Network Policy restricting ingress  
B. Private GKE cluster with Private Google Access enabled on the subnet  
C. GKE Autopilot with a VPC-native cluster and Cloud Armor  
D. Private GKE cluster with Cloud NAT configured for egress  

---

### Question 10
*(Hard | Section 2: Planning and implementing a cloud solution)*

You are deploying an application using Terraform for a large enterprise. The infrastructure must follow your organization's pre-approved module patterns, support environment promotion (dev → staging → prod), and enable multiple teams to contribute without risk of state file conflicts. Which approach best satisfies all of these requirements?

A. Use a single Terraform root module with `terraform.workspace` to separate environments and a local backend  
B. Use Google Cloud Fabric FAST foundations with remote state in a Cloud Storage backend and separate state files per environment  
C. Use Terraform with a Helm chart for each environment deployed via `terraform apply -var-file=env.tfvars`  
D. Use Config Connector with a single GKE cluster managing all environments through Kubernetes namespaces  

---

### Question 11
*(Easy | Section 3: Ensuring successful operation of a cloud solution)*

A Compute Engine instance is running but you cannot SSH into it using the Cloud Console. The instance has no external IP address. What is the correct tool to use to connect to this instance without assigning a public IP?

A. Cloud Shell with SSH tunneling over port 22  
B. Identity-Aware Proxy (IAP) TCP forwarding via `gcloud compute ssh --tunnel-through-iap`  
C. VPC Network Peering to expose the instance's internal IP  
D. Cloud VPN to route traffic from your local machine  

---

### Question 12
*(Medium | Section 3: Ensuring successful operation of a cloud solution)*

Your team manages a GKE cluster running a critical web application. A new deployment pushed a faulty container image, causing pod crash loops in the `production` namespace. You need to roll back to the previous stable version as quickly as possible. Which command achieves this?

A. `kubectl delete deployment web-app -n production`  
B. `kubectl rollout undo deployment/web-app -n production`  
C. `kubectl set image deployment/web-app container=gcr.io/project/web-app:previous -n production`  
D. `kubectl scale deployment/web-app --replicas=0 -n production`  

---

### Question 13
*(Medium | Section 3: Ensuring successful operation of a cloud solution)*

You manage a Cloud Run service that currently sends 100% of traffic to revision `v3`. You have deployed a new revision `v4` and want to gradually shift traffic to it, starting with 10%, while keeping the ability to roll back instantly. Which Cloud Run feature should you use?

A. Deploy `v4` with `--no-traffic` flag, then create a load balancer with weighted backend services  
B. Use traffic splitting in Cloud Run by setting `v3` to 90% and `v4` to 10% via `gcloud run services update-traffic`  
C. Configure a GKE Ingress with canary weights pointing to separate Cloud Run services  
D. Use Cloud Endpoints with a traffic percentage header to route to different revisions  

---

### Question 14
*(Hard | Section 3: Ensuring successful operation of a cloud solution)*

Your application is writing logs to Cloud Logging, but the operations team reports that cost-critical audit logs are being mixed with high-volume application debug logs, making log analysis expensive in BigQuery. You need to route ONLY audit logs (cloudaudit.googleapis.com) to BigQuery and send all other logs to a cost-effective long-term storage, while ensuring no logs are lost. Which Cloud Logging architecture achieves this?

A. Create a single log sink with a BigQuery destination and apply a filter for all log types  
B. Create two log sinks: one with an inclusion filter for `logName:"cloudaudit.googleapis.com"` routed to BigQuery, and a second sink with an exclusion for audit logs routed to a Cloud Storage bucket with Archive class  
C. Enable VPC Flow Logs and route them via Pub/Sub to a Dataflow pipeline that splits logs to BigQuery and Cloud Storage  
D. Configure Log Analytics on the default `_Default` bucket and query BigQuery-linked datasets  

---

### Question 15
*(Medium | Section 3: Ensuring successful operation of a cloud solution)*

A production Cloud SQL (PostgreSQL) instance is experiencing high CPU utilization and slow query response times. You need to identify the specific queries causing the performance degradation without restarting the instance or disrupting active connections. Which tool should you use first?

A. Cloud Monitoring custom metrics dashboard for database CPU  
B. Cloud Trace to identify latency outliers in queries  
C. Query Insights in Cloud SQL to analyze top queries by CPU consumption  
D. Cloud Profiler to generate a flame graph of the database process  

---

### Question 16
*(Hard | Section 3: Ensuring successful operation of a cloud solution)*

Your organization requires that all Cloud Storage objects in a compliance bucket use customer-managed encryption keys (CMEK) managed through Cloud KMS, and that the KMS key cannot be used by any service other than Cloud Storage in a specific project. How should you configure this to enforce the constraint?

A. Apply a bucket default CMEK key and set an IAM condition on the KMS key allowing only the Cloud Storage service account  
B. Use a Cloud KMS key with a VPC Service Controls perimeter that restricts the KMS API to the specific project, and set the bucket's default encryption to the KMS key  
C. Enable CMEK on the bucket and configure an Organization Policy constraint `constraints/gcp.restrictCmekCryptoKeyProjects` to restrict key usage  
D. Create a Cloud KMS key ring in the same region as the bucket, assign the `roles/cloudkms.cryptoKeyEncrypterDecrypter` role only to the Cloud Storage service agent, and set the bucket's default encryption key  

---

### Question 17
*(Easy | Section 4: Configuring access and security)*

A developer requires read-only access to view all resources within a specific Google Cloud project but must not be able to modify any resources or IAM policies. Which predefined IAM role should you assign at the project level?

A. `roles/editor`  
B. `roles/viewer`  
C. `roles/browser`  
D. `roles/iam.securityReviewer`  

---

### Question 18
*(Medium | Section 4: Configuring access and security)*

A GKE application needs to read secrets from Secret Manager without using a service account key file. You want to follow the principle of least privilege and avoid managing long-lived credentials. Which approach should you implement?

A. Mount the service account JSON key as a Kubernetes Secret and reference it as an environment variable  
B. Use Workload Identity Federation to bind the Kubernetes service account to a Google service account that has `roles/secretmanager.secretAccessor`  
C. Assign `roles/secretmanager.secretAccessor` directly to the GKE node pool's default service account  
D. Use the Secret Manager API with an API key stored in a ConfigMap  

---

### Question 19
*(Hard | Section 4: Configuring access and security)*

Your security team has discovered that a service account used by a legacy application has accumulated excessive IAM roles over time, including `roles/editor` at the project level. You need to identify the minimum set of permissions actually used by this service account over the last 90 days and produce a least-privilege replacement role, without disrupting the running application. Which approach is correct?

A. Review Cloud Audit Logs manually, filter by the service account principal, and enumerate every API call made in the last 90 days  
B. Use IAM Policy Analyzer to identify what resources the service account can access, then remove `roles/editor` and test  
C. Use the IAM Recommender (Active Assist) to generate a least-privilege role recommendation based on actual usage data, review the recommendation, then create a custom role and replace `roles/editor`  
D. Use VPC Service Controls to restrict what APIs the service account can call, effectively scoping its permissions without changing its IAM bindings  

---

### Question 20
*(Medium | Section 4: Configuring access and security)*

You need to grant a third-party data analytics vendor temporary access to a Cloud Storage bucket to read processed data files. The vendor does not have a Google account. The access should expire after 48 hours and should not require creating a Google account or a service account key. Which mechanism should you use?

A. Create a service account, download a JSON key, share it with the vendor, and delete the key after 48 hours  
B. Add the vendor's email to a Google Group and grant the group `roles/storage.objectViewer` on the bucket  
C. Generate a signed URL for the specific objects using a service account with a 48-hour expiration  
D. Use IAM Conditions with a time-based expression granting the vendor's principal access until the expiration time  

---

---

# ANSWER KEY AND EXPLANATIONS

---

## Question 1
**Correct Answer: B**
**Domain:** Section 1 – Setting up a cloud solution environment
**Difficulty:** Easy

**Why B is correct:**
Organization Policy constraints let you define guardrails that apply hierarchically across your resource hierarchy (organization → folder → project). The constraint `constraints/iam.allowedPolicyMemberDomains` and others can restrict IAM membership changes so they must comply with policy set at the organization level. Organization Policies are inherited downward and can only be relaxed—not overridden—without explicit permission, making them the correct tool for enforcing IAM governance centrally.

**Why A is incorrect:**
VPC Service Controls defines a security perimeter around Google Cloud APIs to prevent data exfiltration. It does not govern IAM binding changes at the organization level.

**Why C is incorrect:**
Cloud Armor is a DDoS and web application firewall service that protects HTTP(S) load balancers. It has no role in enforcing IAM policy inheritance.

**Why D is incorrect:**
IAM Conditions attach attribute-based conditions (time, resource, etc.) to individual role bindings. They refine access for a specific binding but do not enforce organization-wide governance over how IAM policies can be modified.

---

## Question 2
**Correct Answer: A**
**Domain:** Section 1 – Setting up a cloud solution environment
**Difficulty:** Medium

**Why A is correct:**
The correct workflow is: (1) Create a billing account, (2) Link one or more projects to that billing account, (3) Create a billing budget scoped to that billing account or specific projects, and (4) Configure alert thresholds (e.g., 90% of $5,000) that trigger email notifications via Pub/Sub or directly to billing admins. This is the standard Google Cloud billing configuration flow documented in the exam guide under Section 1.2.

**Why B is incorrect:**
Setting quotas does not prevent spending or send billing alerts—quotas limit API usage rates, not monetary spend. There is no billing cap mechanism via IAM Owner roles.

**Why C is incorrect:**
There is no firewall rule for blocking spending. Firewall rules control network traffic. Billing APIs being enabled is a prerequisite but is not the mechanism for alerts.

**Why D is incorrect:**
Exporting logs to BigQuery is a cost analysis technique for historical spend data, not a real-time alerting mechanism. It does not produce email alerts at threshold levels.

---

## Question 3
**Correct Answer: B**
**Domain:** Section 1 – Setting up a cloud solution environment
**Difficulty:** Medium

**Why B is correct:**
Workforce Identity Federation allows organizations to use an external Identity Provider (such as Okta, Azure AD, or any OIDC/SAML 2.0 provider) to grant access to Google Cloud resources without requiring users to have Google accounts. It is explicitly listed in the ACE exam guide under Section 1.1 and is the correct solution for federating a corporate IdP with Google Cloud.

**Why A is incorrect:**
Cloud Identity with manual user provisioning would require creating duplicate Google accounts for every employee. It does not federate with the existing Okta IdP and is not scalable.

**Why C is incorrect:**
Service account impersonation allows a principal to temporarily act as a service account. It is for machine-to-machine scenarios, not for federating human user identities from a corporate IdP.

**Why D is incorrect:**
IAM Conditions with identity-based attributes add conditions to existing role bindings (e.g., restrict access to certain times or IP ranges). They do not solve the identity federation problem.

---

## Question 4
**Correct Answer: B**
**Domain:** Section 1 – Setting up a cloud solution environment
**Difficulty:** Easy

**Why B is correct:**
Google Cloud APIs must be explicitly enabled per project before they can be used. Even with valid credentials and correct IAM roles, calls to Cloud Storage or BigQuery will fail with a `403 SERVICE_DISABLED` or similar error if the respective APIs are not enabled in the project. This is a fundamental step in project setup covered in Section 1.1 of the exam guide.

**Why A is incorrect:**
`iam.serviceAccounts.actAs` is required when impersonating a service account, not when a user authenticates directly with `gcloud auth login` and uses their own identity to call APIs.

**Why C is incorrect:**
The gcloud CLI communicates with Google APIs over outbound HTTPS (port 443). Standard workstation environments allow this traffic by default, and VPC firewall rules govern VM-level traffic, not traffic from a developer's local machine.

**Why D is incorrect:**
gcloud CLI version compatibility issues could cause command-not-found errors for new features but would not cause API errors for standard, established services like Cloud Storage and BigQuery.

---

## Question 5
**Correct Answer: C**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Hard

**Why C is correct:**
Cloud Spanner is Google Cloud's globally distributed, externally consistent relational database. It uniquely supports: (1) strong consistency via TrueTime-based external consistency, (2) horizontal scaling to millions of QPS, (3) multi-region instance configurations that survive a full regional outage with zero data loss (RPO = 0) and automatic failover. No other Google Cloud database service satisfies all three requirements simultaneously.

**Why A is incorrect:**
Cloud SQL with read replicas does not offer horizontal write scalability to millions of TPS. Read replicas are asynchronously replicated, meaning a regional failure can result in data loss (non-zero RPO). Cloud SQL is designed for single-region primary instances.

**Why B is incorrect:**
Firestore in Native mode with multi-region offers strong consistency for document reads and multi-region durability. However, it is a NoSQL document database not suited for high-throughput transactional ledger workloads requiring relational semantics at millions of TPS.

**Why D is incorrect:**
AlloyDB is a PostgreSQL-compatible service offering high performance for OLTP and OLAP workloads. While AlloyDB Omni can be deployed across environments, it does not offer the same globally distributed multi-region horizontal scalability and automatic failover guarantees as Spanner. AlloyDB is a regional service.

---

## Question 6
**Correct Answer: C**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Medium

**Why C is correct:**
Cloud Run is a fully managed serverless compute platform ideal for stateless HTTP services. It scales to zero when idle (eliminating all costs between requests), scales up instantly on demand, and requires no infrastructure management. Requests that complete within 60 minutes (well under the scenario's 30 seconds) are fully supported. It is the canonical serverless HTTP microservice platform on Google Cloud.

**Why A is incorrect:**
A Compute Engine managed instance group (MIG) with autoscaling can scale down to a minimum of 1 instance (not to zero) unless a complex scale-to-zero pattern is implemented. It requires managing the underlying VM infrastructure, OS patching, etc.

**Why B is incorrect:**
GKE Autopilot eliminates node management but still requires running at least a minimum cluster footprint and does not natively scale to zero. It is better suited for containerized workloads with persistent traffic or multiple services that share a cluster.

**Why D is incorrect:**
Cloud Run functions (2nd gen) is also a valid serverless option, but Cloud Run is more appropriate for containerized HTTP services and is the more direct answer for a microservice. Functions are typically used for event-driven workloads triggered by Pub/Sub, Cloud Storage, or Eventarc. Both could work technically, but Cloud Run is the better fit for an HTTP microservice pattern.

---

## Question 7
**Correct Answer: D**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Easy

**Why D is correct:**
Cloud Storage Archive class has the lowest per-GB storage cost of all Cloud Storage classes and is designed specifically for data accessed less than once a year. For compliance archives retained for 7 years with expected annual (or less frequent) retrieval, Archive offers the best cost-to-access trade-off. The minimum storage duration is 365 days, which fits a 7-year retention scenario perfectly.

**Why A is incorrect:**
Standard storage has no minimum storage duration and the highest per-GB cost. It is designed for frequently accessed (hot) data, making it far more expensive than necessary for infrequently accessed archives.

**Why B is incorrect:**
Nearline is optimized for data accessed approximately once a month. The minimum storage duration is 30 days. It is significantly more expensive per-GB than Coldline or Archive for data accessed only once a year.

**Why C is incorrect:**
Coldline is designed for data accessed at most once per quarter. It has a minimum storage duration of 90 days and a lower storage cost than Nearline, but Archive is still cheaper for data accessed once a year or less.

---

## Question 8
**Correct Answer: B**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Medium

**Why B is correct:**
Private Google Access for on-premises hosts (also called "Private Google Access - Hybrid") allows on-premises resources connected via Cloud Interconnect or Cloud VPN to reach Google APIs and services (such as Cloud Storage, BigQuery, etc.) using internal IP addresses and Google's private network, without sending traffic over the public internet. This is the correct solution for the described scenario.

**Why A is incorrect:**
Cloud VPN with policy-based routing encrypts traffic between on-premises and the VPC, but it does not by itself ensure that Google API traffic stays off the public internet. Traffic to Google APIs would still egress to the public internet unless Private Google Access is also configured.

**Why C is incorrect:**
Cloud NAT provides outbound internet access for resources without external IP addresses within a VPC. It is not used for Google API access from on-premises over Interconnect, and traffic would still traverse the public internet.

**Why D is incorrect:**
VPC Network Peering connects two VPC networks. Peering with a Google-managed producer network is used for Shared VPC or services like Memorystore. It is not the mechanism for routing on-premises traffic to Google APIs privately via Interconnect.

---

## Question 9
**Correct Answer: B**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Medium

**Why B is correct:**
A private GKE cluster ensures nodes have no external IP addresses, so pods cannot be directly reached from the internet. Private Google Access enabled on the subnet allows nodes with only internal IPs to reach Google APIs and services—including Artifact Registry—through Google's internal network without requiring public IPs. This satisfies both requirements: no internet exposure for nodes/pods and ability to pull images from Artifact Registry.

**Why A is incorrect:**
A public cluster assigns external IPs to nodes, violating the requirement that nodes have no external IP addresses. Network Policies restrict pod-to-pod communication within the cluster but do not remove external IP addresses from nodes.

**Why C is incorrect:**
GKE Autopilot with VPC-native networking is a viable cluster type, but Cloud Armor is a DDoS/WAF product for load balancers, not a mechanism for ensuring nodes lack external IPs. Also, the question does not reference the need for Autopilot specifically.

**Why D is incorrect:**
Cloud NAT is used to allow nodes without external IPs to initiate outbound connections to the internet. It does not help with reaching Artifact Registry via Private Google Access, and it would route image pull traffic over the public internet, which is less secure and potentially more expensive than Private Google Access.

---

## Question 10
**Correct Answer: B**
**Domain:** Section 2 – Planning and implementing a cloud solution
**Difficulty:** Hard

**Why B is correct:**
Google Cloud Fabric FAST (Fabric Automation for Scalable Terraform) provides enterprise-grade, opinionated Terraform foundations that follow Google's best practices for large organizations. Using a Cloud Storage remote backend with separate state files per environment (dev, staging, prod) prevents state file conflicts between teams and environments. This approach supports environment promotion through variable files and module reuse, and is the pattern explicitly referenced in the ACE exam guide under Section 2.4 Infrastructure as Code tooling.

**Why A is incorrect:**
Using `terraform.workspace` with a local backend is not suitable for multi-team enterprise environments. Local state files cannot be shared or locked across teams, leading to corruption risks. Terraform workspaces also share the same root module, making environment isolation fragile.

**Why C is incorrect:**
While using `-var-file` per environment is a valid pattern, combining Terraform with Helm charts is architecturally inconsistent for infrastructure (as opposed to Kubernetes application) deployment. Helm is for Kubernetes package management, not for provisioning cloud infrastructure resources.

**Why D is incorrect:**
Config Connector is a Kubernetes-native tool for managing Google Cloud resources through Kubernetes manifests. Using a single GKE cluster with namespaces to manage all environments introduces blast radius risk (a cluster issue affects all environments) and does not address state file conflicts in the way a Terraform remote backend does.

---

## Question 11
**Correct Answer: B**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Easy

**Why B is correct:**
Identity-Aware Proxy (IAP) TCP forwarding allows you to establish SSH tunnels to Compute Engine instances that have no external IP addresses, using Google's infrastructure as a secure proxy. The command `gcloud compute ssh INSTANCE_NAME --tunnel-through-iap` authenticates the user via IAP (using their Google identity and IAM permissions) and creates an encrypted tunnel without requiring a public IP on the instance or a bastion host.

**Why A is incorrect:**
Cloud Shell is a browser-based terminal connected to Google's network, but you cannot SSH from Cloud Shell to a private instance without IAP or a bastion host, since the instance has no external IP to connect to directly.

**Why C is incorrect:**
VPC Network Peering connects two VPC networks and does not expose an instance's internal IP to the external network where the operator's browser or terminal is running. Peering is between VPCs, not between a user's workstation and a VPC.

**Why D is incorrect:**
Cloud VPN connects an on-premises network to a GCP VPC via an encrypted tunnel. While this would allow access to private IPs from on-premises, it requires significant configuration (VPN gateway, BGP, on-premises VPN appliance) and is not appropriate for a quick SSH connection to a single instance.

---

## Question 12
**Correct Answer: B**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Medium

**Why B is correct:**
`kubectl rollout undo deployment/web-app -n production` immediately rolls back the deployment to the previous ReplicaSet revision. Kubernetes deployments maintain a revision history, and this command reverses the most recent update without requiring you to know the specific previous image tag. It is the fastest, safest, and most idiomatic way to recover from a failed deployment in Kubernetes.

**Why A is incorrect:**
Deleting the deployment removes all replicas and the deployment object itself. This causes a complete service outage and does not roll back to the previous version—it simply destroys the workload.

**Why C is incorrect:**
`kubectl set image` can be used to roll back by explicitly specifying the previous image tag, but this requires knowing the exact previous image URI. It is a valid approach but less efficient than `kubectl rollout undo`, which handles this automatically using Kubernetes revision history.

**Why D is incorrect:**
Scaling to 0 replicas stops all running pods but does not roll back to the previous version. The deployment definition still references the faulty image. Scaling back up would restart the same broken containers.

---

## Question 13
**Correct Answer: B**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Medium

**Why B is correct:**
Cloud Run natively supports traffic splitting between multiple revisions. Using `gcloud run services update-traffic SERVICE_NAME --to-revisions=v3=90,v4=10` splits traffic 90/10 between the stable and new revision. This is a built-in canary release feature that requires no external infrastructure, allows instant rollback by returning traffic to 100% on `v3`, and is the recommended approach for gradual rollouts in Cloud Run.

**Why A is incorrect:**
Deploying with `--no-traffic` correctly prevents `v4` from receiving any traffic initially. However, configuring a Cloud Load Balancer with weighted backends for Cloud Run revisions is unnecessary complexity—Cloud Run's native traffic splitting handles this without a separate load balancer.

**Why C is incorrect:**
Cloud Run revisions are not separate services deployable behind a GKE Ingress. GKE Ingress is for Kubernetes workloads, and Cloud Run services are not backends of GKE Ingress controllers.

**Why D is incorrect:**
Cloud Endpoints is an API management platform. It does not have native traffic percentage routing between Cloud Run revisions. Header-based routing would require custom logic in the application or an Envoy proxy configuration, which is unnecessary given Cloud Run's native traffic splitting.

---

## Question 14
**Correct Answer: B**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Hard

**Why B is correct:**
Cloud Logging log sinks (log routers) support both inclusion and exclusion filters. Creating two sinks ensures: (1) Audit logs (`logName:"cloudaudit.googleapis.com"`) are routed to BigQuery for structured querying and compliance analysis, and (2) All other logs are routed to a Cloud Storage bucket (with Archive or Coldline class for cost efficiency). Using separate sinks guarantees no logs are lost—both sinks process log entries independently. This is the pattern described under Section 3.4 of the ACE exam guide (configuring log routers and log sinks).

**Why A is incorrect:**
A single BigQuery sink with a filter would only capture audit logs in BigQuery, but all non-audit logs would still flow only to the default `_Default` log bucket, not to a cost-effective long-term storage destination. This does not achieve routing non-audit logs to Cloud Storage.

**Why C is incorrect:**
VPC Flow Logs capture network telemetry, not application or audit logs. Routing through Pub/Sub and Dataflow adds unnecessary complexity and cost when Cloud Logging's native log router can handle the routing directly.

**Why D is incorrect:**
Log Analytics on the `_Default` bucket allows SQL-like querying of logs, but it does not route logs to separate destinations for cost control. All logs would still reside in the same location, and BigQuery-linked datasets are a query interface, not a separate storage destination.

---

## Question 15
**Correct Answer: C**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Medium

**Why C is correct:**
Query Insights is a Cloud SQL feature specifically designed for diagnosing query performance issues in Cloud SQL for PostgreSQL and MySQL. It provides detailed analytics on top queries by CPU time, execution count, and latency, including query plans and latency distributions. It operates without restarting the instance or affecting active connections, making it ideal for live production troubleshooting. It is explicitly listed in the ACE exam guide under Section 3.4 as a cloud diagnostic tool.

**Why A is incorrect:**
Cloud Monitoring custom metrics dashboards show resource-level CPU utilization over time (the symptom) but cannot identify which specific SQL queries are causing the high CPU. It shows that a problem exists but not what is causing it.

**Why B is incorrect:**
Cloud Trace is a distributed tracing service for application-level request latency across microservices. It does not analyze database-level SQL query performance or provide query execution plans.

**Why D is incorrect:**
Cloud Profiler analyzes CPU and memory usage of running applications through continuous profiling. It profiles application code (e.g., Python, Java, Go) and generates flame graphs of function call stacks. It does not analyze SQL query execution within a managed database service like Cloud SQL.

---

## Question 16
**Correct Answer: D**
**Domain:** Section 3 – Ensuring successful operation of a cloud solution
**Difficulty:** Hard

**Why D is correct:**
The correct CMEK setup for Cloud Storage requires: (1) Creating a Cloud KMS key ring in the same region as the Cloud Storage bucket (cross-region CMEK is not supported for most storage classes), (2) Granting only the Cloud Storage service agent (`service-PROJECT_NUMBER@gs-project-accounts.iam.gserviceaccount.com`) the `roles/cloudkms.cryptoKeyEncrypterDecrypter` role on the specific KMS key—ensuring no other service can use the key, and (3) Setting the bucket's default encryption to reference that KMS key so all new objects are automatically encrypted with CMEK. This configuration enforces key usage restriction at the IAM level on the KMS key itself.

**Why A is incorrect:**
Applying an IAM condition to restrict the KMS key to only the Cloud Storage service account is a valid part of the solution, but setting a bucket default CMEK key alone does not enforce that no other service can use the key—without correctly scoping the KMS key IAM, other services with KMS roles in the project could still use it.

**Why B is incorrect:**
VPC Service Controls can restrict which projects can call the Cloud KMS API, but they operate at the network perimeter level and are not the primary mechanism for CMEK enforcement. They add defense-in-depth but do not by themselves restrict key usage to Cloud Storage specifically.

**Why C is incorrect:**
`constraints/gcp.restrictCmekCryptoKeyProjects` is an Organization Policy constraint that requires certain resource types to use CMEK keys only from specified projects. It ensures CMEK is used, but it does not restrict which services can use a given KMS key. The question specifically asks how to limit key usage to Cloud Storage only.

---

## Question 17
**Correct Answer: B**
**Domain:** Section 4 – Configuring access and security
**Difficulty:** Easy

**Why B is correct:**
`roles/viewer` is a basic IAM role that grants read-only access to all resources within the project scope to which it is assigned. It allows the user to view (get, list) resources but not create, modify, or delete them. It also does not include any IAM administration permissions. This is the correct role for a developer who needs visibility into all project resources without modification rights.

**Why A is incorrect:**
`roles/editor` grants read and write access to most resources (create, update, delete), which violates the requirement for read-only access.

**Why C is incorrect:**
`roles/browser` grants access to browse the project hierarchy, view project metadata, and list resources, but it does not grant read access to the actual data or configuration of resources (e.g., it does not allow reading Cloud Storage object data or Compute Engine instance details).

**Why D is incorrect:**
`roles/iam.securityReviewer` is specifically focused on reviewing IAM policies and security configurations. It does not grant broad read access to all resource types in a project (e.g., it would not allow viewing Compute Engine instances or Cloud Storage bucket configurations).

---

## Question 18
**Correct Answer: B**
**Domain:** Section 4 – Configuring access and security
**Difficulty:** Medium

**Why B is correct:**
Workload Identity Federation for GKE (Workload Identity) is the recommended, keyless mechanism for GKE pods to authenticate to Google Cloud APIs. By binding a Kubernetes ServiceAccount to a Google service account with the required IAM role (`roles/secretmanager.secretAccessor`), pods can obtain short-lived credentials automatically via the GKE metadata server—without any JSON key file. This follows the principle of least privilege and eliminates the risks of managing long-lived credentials. It is explicitly listed in the ACE exam guide under Section 4.2.

**Why A is incorrect:**
Mounting a service account JSON key as a Kubernetes Secret is an anti-pattern. JSON keys are long-lived credentials that can be exfiltrated, are difficult to rotate, and introduce significant security risk. The exam guide and Google Cloud security best practices explicitly discourage this approach.

**Why C is incorrect:**
Assigning Secret Manager access directly to the GKE node pool's default compute service account violates least privilege—every pod on every node in that pool would inherit those permissions, not just the specific application that needs access to secrets.

**Why D is incorrect:**
API keys are not appropriate for service-to-service authentication to Secret Manager. Secret Manager does not accept API keys for authorization. API keys also cannot be scoped to specific IAM roles or resources and represent a credential management risk.

---

## Question 19
**Correct Answer: C**
**Domain:** Section 4 – Configuring access and security
**Difficulty:** Hard

**Why C is correct:**
The IAM Recommender (part of Active Assist) analyzes Cloud Audit Logs to determine which permissions a principal has actually used over the past 90 days and generates recommendations to right-size IAM bindings. It produces a specific least-privilege role recommendation that can be reviewed and applied incrementally. Creating a custom role based on the recommendation and then swapping it for `roles/editor` achieves the least-privilege objective safely, without guessing at required permissions. The process allows review before application, so the running application is not disrupted. This tool is listed in the ACE exam guide under Section 3.4 (Active Assist for resource optimization).

**Why A is incorrect:**
Manually reviewing Cloud Audit Logs for 90 days of activity is extremely time-consuming and error-prone. It would require filtering by every API call from the service account across all services, and there is a high risk of missing used permissions or including permissions that were used only once. IAM Recommender automates exactly this process.

**Why B is incorrect:**
IAM Policy Analyzer shows what resources a principal can access given its current bindings—it analyzes the policy model. It does not analyze historical usage data. Simply removing `roles/editor` and testing would disrupt the running application.

**Why D is incorrect:**
VPC Service Controls restricts which APIs can be called from within a service perimeter, but they do not change IAM bindings or reduce the permissions granted to the service account. They are a network-level control, not an IAM-level scoping mechanism.

---

## Question 20
**Correct Answer: C**
**Domain:** Section 4 – Configuring access and security
**Difficulty:** Medium

**Why C is correct:**
Signed URLs allow time-limited, authenticated access to specific Cloud Storage objects without requiring the requester to have a Google account. A service account with read access to the bucket generates a cryptographically signed URL that includes an expiration time (up to 7 days, but 48 hours is valid). The vendor accesses the URL directly via HTTPS—no Google account, no IAM role on the bucket, no key file sharing required. This is the canonical pattern for granting temporary external access to Cloud Storage objects.

**Why A is incorrect:**
Sharing a service account JSON key gives the vendor credentials that represent the service account's identity, not just temporary access to the specific bucket. If the vendor misuses or leaks the key, it can be used for any action the service account has permission to perform. Key deletion afterward does not guarantee the key wasn't copied. This approach also shares long-lived credentials, violating the requirement.

**Why B is incorrect:**
Adding the vendor to a Google Group and assigning an IAM role requires the vendor to have a Google account (which the question explicitly states they do not have). IAM roles also do not expire automatically—they require manual removal.

**Why D is incorrect:**
IAM Conditions with time-based expressions can grant time-limited access, but the vendor principal must already have a Google identity (a Google account or identity federated via Workforce Identity Federation) to be added to an IAM policy. Since the vendor has no Google account, this approach cannot be used directly without significant additional setup.

---

## EXAM SUMMARY

| Question | Domain | Difficulty | Correct Answer |
|----------|--------|------------|----------------|
| 1 | Section 1 – Setup | Easy | B |
| 2 | Section 1 – Billing | Medium | A |
| 3 | Section 1 – Identity | Medium | B |
| 4 | Section 1 – APIs | Easy | B |
| 5 | Section 2 – Database | Hard | C |
| 6 | Section 2 – Compute | Medium | C |
| 7 | Section 2 – Storage | Easy | D |
| 8 | Section 2 – Networking | Medium | B |
| 9 | Section 2 – GKE | Medium | B |
| 10 | Section 2 – IaC | Hard | B |
| 11 | Section 3 – Compute Ops | Easy | B |
| 12 | Section 3 – GKE Ops | Medium | B |
| 13 | Section 3 – Cloud Run | Medium | B |
| 14 | Section 3 – Logging | Hard | B |
| 15 | Section 3 – Monitoring | Medium | C |
| 16 | Section 3 – CMEK | Hard | D |
| 17 | Section 4 – IAM | Easy | B |
| 18 | Section 4 – Service Accounts | Medium | B |
| 19 | Section 4 – IAM Recommender | Hard | C |
| 20 | Section 4 – Signed URLs | Medium | C |

---

**Domain Distribution Validation:**
- Section 1 (Setup, ~20%): Questions 1, 2, 3, 4 → 4 questions = 20% ✅
- Section 2 (Implement, ~30%): Questions 5, 6, 7, 8, 9, 10 → 6 questions = 30% ✅
- Section 3 (Operations, ~30%): Questions 11, 12, 13, 14, 15, 16 → 6 questions = 30% ✅
- Section 4 (Security, ~20%): Questions 17, 18, 19, 20 → 4 questions = 20% ✅

**Difficulty Distribution Validation:**
- Easy (25%): Questions 1, 4, 7, 11, 17 → 5 questions = 25% ✅
- Medium (50%): Questions 2, 3, 6, 8, 9, 12, 13, 15, 18, 20 → 10 questions = 50% ✅
- Hard (25%): Questions 5, 10, 14, 16, 19 → 5 questions = 25% ✅

---

*Practice Exam 01 of 5 | Google Cloud Associate Cloud Engineer Certification Series*
*Based on the official ACE Exam Guide (effective June 30, 2026)*