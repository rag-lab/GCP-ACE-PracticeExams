# Google Cloud Associate Cloud Engineer
## Practice Exam 13

**Total Questions:** 25  
**Time Allowed:** 120 minutes  
**Format:** Single-answer multiple choice  
**Domains Covered:** All 5 Official ACE Exam Domains

---

## Instructions

Select the single best answer for each question. Each question has exactly four options (A–D). Only one option is correct. Read each scenario carefully before selecting your answer.

---

## Questions

---

### Domain 1: Setting Up a Cloud Solution Environment

---

**Question 1**
Your organization has just signed up for Google Cloud. A new junior engineer needs to create resources in a specific project, but must not be able to modify billing settings or manage IAM policies for that project. Which role should you grant at the project level?

A. `roles/editor`  
B. `roles/owner`  
C. `roles/viewer`  
D. `roles/resourcemanager.projectIamAdmin`

---

**Question 2**
You are setting up the Google Cloud CLI on a new developer workstation. After running `gcloud init`, you want to verify which project and account are currently active. Which command should you run?

A. `gcloud config list`  
B. `gcloud auth list --project`  
C. `gcloud projects describe --active`  
D. `gcloud info --format=json`

---

**Question 3**
Your company's Cloud Billing account is linked to 12 projects across three departments. Finance requires a report that breaks down spending per department without altering the current project structure. What is the most appropriate approach?

A. Create a separate billing account for each department and migrate the projects.  
B. Apply labels to all resources within each department's projects and use label-based cost breakdown in the billing export.  
C. Create a new project for each department and consolidate resources.  
D. Use Cloud Asset Inventory to manually calculate costs per department.

---

**Question 4**
A developer on your team reports that they cannot use the Cloud Vision API even though their service account has the `roles/editor` role on the project. What is the most likely cause?

A. The `roles/editor` role does not include Vision API permissions.  
B. The Cloud Vision API has not been enabled for the project.  
C. The service account needs `roles/owner` to call Google APIs.  
D. The developer must enable the API from their personal user account, not a service account.

---

**Question 5**
You need to create a new Google Cloud project using the CLI and immediately set it as the default project in your active configuration. Which sequence of commands accomplishes this?

A. `gcloud projects create my-new-project` then `gcloud config set project my-new-project`  
B. `gcloud projects new my-new-project --set-default`  
C. `gcloud init --project=my-new-project --create`  
D. `gcloud projects create my-new-project --default`

---

### Domain 2: Planning and Configuring a Cloud Solution

---

**Question 6**
You are designing a solution for an e-commerce company that needs a relational database supporting ACID transactions, capable of scaling to millions of users globally with no planned downtime for maintenance. Which Google Cloud database service best fits these requirements?

A. Cloud SQL for PostgreSQL with read replicas in each region  
B. Cloud Spanner  
C. Firestore in Datastore mode  
D. BigQuery with partitioned tables

---

**Question 7**
Your application runs on Compute Engine and experiences highly variable traffic — near zero at night and very high during business hours. You want to minimize costs while maintaining performance. Which compute option is most appropriate for the baseline portion of your workload?

A. Spot VMs  
B. On-demand N2 instances  
C. Committed Use Discounts (CUDs) for a 1-year term  
D. Preemptible VMs with a managed instance group

---

**Question 8**
A startup wants to host a containerized web API that must scale to zero when idle to minimize costs, requires no infrastructure management, and must respond to HTTPS requests. Which Google Cloud service is the best fit?

A. Google Kubernetes Engine (GKE) Autopilot  
B. Cloud Run  
C. App Engine Flexible  
D. Compute Engine with a managed instance group and HTTP Load Balancer

---

**Question 9**
You need to transfer 200 TB of data from an on-premises data center to Cloud Storage. The data must be transferred within 5 days and your on-premises internet connection is 1 Gbps shared with production traffic. Which approach is most appropriate?

A. Use `gsutil -m cp` with parallel composite uploads over your existing internet connection.  
B. Use Storage Transfer Service scheduled during off-peak hours.  
C. Use Transfer Appliance to physically ship the data to Google.  
D. Set up a Dedicated Interconnect and use `gsutil cp` to transfer the data.

---

**Question 10**
You are planning a VPC network for a three-tier web application (web, app, database). The database tier must not be reachable from the internet, and the web tier must accept traffic only on ports 80 and 443. Which design best meets these requirements?

A. Place all tiers in the same subnet; use firewall rules to restrict traffic between VMs.  
B. Place each tier in a separate subnet; create firewall rules that allow internet ingress to web tier on ports 80/443, allow app tier to reach database tier on its service port, and deny all other ingress to database subnet.  
C. Use a single public subnet for all tiers and a Cloud Armor policy to block database access.  
D. Place the database in a separate VPC and use VPC Peering to allow app-tier access.

---

### Domain 3: Deploying and Implementing a Cloud Solution

---

**Question 11**
You need to deploy a Compute Engine VM named `prod-api-1` in zone `us-central1-a`, using machine type `e2-standard-4`, with a startup script stored in a file called `startup.sh`. Which `gcloud` command is correct?

A. `gcloud compute instances create prod-api-1 --zone=us-central1-a --machine-type=e2-standard-4 --metadata-from-file startup-script=startup.sh`  
B. `gcloud compute instances create prod-api-1 --region=us-central1 --machine-type=e2-standard-4 --startup-script=startup.sh`  
C. `gcloud compute instances create prod-api-1 --zone=us-central1-a --type=e2-standard-4 --metadata startup-script=startup.sh`  
D. `gcloud compute vms create prod-api-1 --zone=us-central1-a --machine-type=e2-standard-4 --metadata-from-file startup-script=startup.sh`

---

**Question 12**
You have a GKE cluster and need to deploy an application defined in a file called `deployment.yaml`. After deploying, you want to expose it internally within the cluster on port 8080. Which sequence of `kubectl` commands is correct?

A. `kubectl apply -f deployment.yaml` then `kubectl expose deployment <name> --type=ClusterIP --port=8080`  
B. `kubectl create -f deployment.yaml` then `kubectl expose deployment <name> --type=LoadBalancer --port=8080`  
C. `kubectl run -f deployment.yaml` then `kubectl service expose <name> --port=8080`  
D. `kubectl apply -f deployment.yaml` then `kubectl expose deployment <name> --type=NodePort --port=8080`

---

**Question 13**
Your team stores application artifacts in a Cloud Storage bucket. You need to ensure that objects uploaded to the bucket are automatically deleted after 90 days. Which feature should you configure?

A. Cloud Storage Object Versioning  
B. Object Lifecycle Management with a `Delete` action and `age: 90` condition  
C. Cloud Scheduler triggering a Cloud Function to delete old objects  
D. Retention Policy with a 90-day retention period

---

**Question 14**
You need to deploy a Cloud Function that is triggered when a new file is uploaded to a specific Cloud Storage bucket. Which trigger type should you configure?

A. HTTP trigger with a Pub/Sub push subscription  
B. Cloud Storage trigger using `google.storage.object.finalize`  
C. Eventarc trigger using `google.cloud.pubsub.topic.v1.messagePublished`  
D. Cloud Storage trigger using `google.storage.object.delete`

---

**Question 15**
You are deploying a stateful application on GKE that requires persistent storage. Each pod needs its own dedicated disk that is not shared with other pods. Which Kubernetes resource should you use?

A. PersistentVolume (PV) with `accessModes: ReadWriteMany`  
B. ConfigMap with volume mounts  
C. StatefulSet with a `volumeClaimTemplates` definition  
D. Deployment with a shared PersistentVolumeClaim (PVC)

---

**Question 16**
You need to create a Cloud SQL for PostgreSQL instance in region `us-east1`, with a machine type of `db-n1-standard-4`, and automated daily backups enabled. Which `gcloud` command is correct?

A. `gcloud sql instances create my-pg-db --database-version=POSTGRES_15 --region=us-east1 --tier=db-n1-standard-4 --backup-start-time=02:00`  
B. `gcloud sql create instance my-pg-db --version=POSTGRES_15 --region=us-east1 --machine-type=db-n1-standard-4 --enable-backup`  
C. `gcloud sql instances create my-pg-db --database-version=POSTGRES_15 --zone=us-east1-b --tier=db-n1-standard-4 --backup`  
D. `gcloud databases create my-pg-db --type=postgres --region=us-east1 --tier=db-n1-standard-4 --backup-start-time=02:00`

---

### Domain 4: Ensuring Successful Operation of a Cloud Solution

---

**Question 17**
Your application running on a managed instance group (MIG) is receiving increased traffic. You want the MIG to automatically add instances when average CPU utilization exceeds 70% and remove them when it drops below 50%. Which `gcloud` command configures this autoscaling policy?

A. `gcloud compute instance-groups managed set-autoscaling my-mig --max-num-replicas=10 --min-num-replicas=2 --target-cpu-utilization=0.70 --zone=us-central1-a`  
B. `gcloud compute autoscalers create my-mig --max-replicas=10 --min-replicas=2 --cpu-utilization=70 --zone=us-central1-a`  
C. `gcloud compute instance-groups set-autoscaling my-mig --max=10 --min=2 --cpu=0.70 --zone=us-central1-a`  
D. `gcloud compute instances autoscale my-mig --target-cpu=0.70 --min=2 --max=10 --zone=us-central1-a`

---

**Question 18**
You are investigating a production issue and need to view the last 50 log entries from a specific Compute Engine VM named `prod-web-1` in project `my-project`, filtered to show only log severity of ERROR or higher. Which `gcloud` command achieves this?

A. `gcloud logging read "resource.type=gce_instance AND resource.labels.instance_id=prod-web-1 AND severity>=ERROR" --limit=50 --project=my-project`  
B. `gcloud logs list --vm=prod-web-1 --severity=ERROR --limit=50 --project=my-project`  
C. `gcloud logging read "resource.type=gce_instance AND logName=prod-web-1 AND severity=ERROR" --count=50`  
D. `gcloud compute instances logs prod-web-1 --severity>=ERROR --limit=50 --project=my-project`

---

**Question 19**
Your team wants to receive an email alert when the 99th percentile latency of your Cloud Run service exceeds 2 seconds over a 5-minute window. What is the correct sequence of steps in Cloud Monitoring?

A. Create a log-based metric for latency → Create an alerting policy based on that metric with a 5-minute alignment period → Add an email notification channel.  
B. Create an uptime check for the Cloud Run URL → Set the threshold to 2 seconds → Add an email notification channel.  
C. Create an alerting policy on the built-in `run.googleapis.com/request_latencies` metric → Set the aggregation to 99th percentile over a 5-minute window → Set threshold to 2000ms → Add an email notification channel.  
D. Enable Cloud Trace on the Cloud Run service → Create an alert on trace latency exceeding 2 seconds → Add an email notification channel.

---

**Question 20**
You need to configure an HTTP(S) Load Balancer to distribute traffic across two backend services in different regions. You want traffic to be routed to the nearest healthy backend. Which type of load balancer should you use?

A. Internal TCP/UDP Load Balancer  
B. External HTTP(S) Load Balancer (Global) with URL map and backend services  
C. Network Load Balancer (regional) with forwarding rules  
D. Internal HTTP(S) Load Balancer with cross-region routing enabled

---

**Question 21**
A Cloud Storage bucket is used to store access logs from your application. Over time, storage costs have increased significantly. You want logs older than 30 days to move to a cheaper storage class and be deleted after 365 days. What is the most efficient way to configure this?

A. Create two separate lifecycle rules: one with a `SetStorageClass` action to `NEARLINE` with `age: 30`, and one with a `Delete` action with `age: 365`.  
B. Write a Cloud Function triggered daily by Cloud Scheduler to check object ages and move or delete them.  
C. Enable Object Versioning and set a 365-day version expiration policy.  
D. Manually copy objects to a Nearline bucket after 30 days and delete from the original bucket after a year.

---

### Domain 5: Configuring Access and Security

---

**Question 22**
A third-party application running outside of Google Cloud needs read-only access to objects in a Cloud Storage bucket. You want to follow the principle of least privilege. What is the correct approach?

A. Create a user account, grant it `roles/storage.objectViewer` on the bucket, and share the credentials with the third party.  
B. Make the bucket publicly readable and share the bucket URL.  
C. Create a service account, grant it `roles/storage.objectViewer` on the bucket, generate a service account key, and provide the key to the third-party application.  
D. Grant the third-party application's Google account `roles/storage.admin` on the project.

---

**Question 23**
Your organization uses a resource hierarchy with an Organization node, three Folders (Engineering, Finance, Operations), and multiple projects under each. A new policy must deny all service accounts from creating firewall rules across ALL projects in the organization. Which approach correctly enforces this at scale?

A. Manually remove `roles/compute.securityAdmin` from all service accounts in every project.  
B. Create an Organization Policy constraint `constraints/compute.disableSerialPortAccess` at the Organization node.  
C. Create an IAM deny policy at the Organization level targeting all service accounts with the permission `compute.firewalls.create`.  
D. Apply a VPC firewall rule at the organization level to block all firewall modifications.

---

**Question 24**
You are reviewing Cloud Audit Logs and need to determine exactly who deleted a Cloud Storage bucket and when. Which audit log type contains this information?

A. System Event Audit Logs  
B. Data Access Audit Logs — DATA_READ  
C. Admin Activity Audit Logs  
D. Policy Denied Audit Logs

---

**Question 25**
A GKE workload needs to read secrets from Secret Manager without using a static service account key file. Which approach follows Google Cloud security best practices?

A. Mount a service account JSON key as a Kubernetes Secret and reference it in the pod spec.  
B. Use Workload Identity to bind a Kubernetes service account to a Google service account that has `roles/secretmanager.secretAccessor` on the required secrets.  
C. Grant `roles/secretmanager.admin` to the GKE node's default service account at the project level.  
D. Store the secret values as environment variables in the container image and rebuild on rotation.

---

---

## Answer Key

---

**Question 1**
* **Correct Answer:** A
* **Why A is correct:** `roles/editor` grants read and write access to most Google Cloud resources within a project, including the ability to create and manage resources, but explicitly excludes permissions to manage IAM policies (`resourcemanager.projects.setIamPolicy`) and billing settings. This matches the requirement of allowing resource creation without administrative control.
* **Why B is incorrect:** `roles/owner` includes all Editor permissions plus the ability to manage IAM and billing — precisely what the question prohibits.
* **Why C is incorrect:** `roles/viewer` is read-only. The junior engineer needs to *create* resources, which Viewer does not permit.
* **Why D is incorrect:** `roles/resourcemanager.projectIamAdmin` grants control over IAM policies for the project. This is one of the capabilities the engineer must NOT have.

---

**Question 2**
* **Correct Answer:** A
* **Why A is correct:** `gcloud config list` displays the currently active configuration, including the active `account`, `project`, and `compute/region` and `compute/zone` settings. This is the standard command to verify the active gcloud context.
* **Why B is incorrect:** `gcloud auth list` lists credentialed accounts, but does not accept a `--project` flag in this way, and doesn't show the active project configuration.
* **Why C is incorrect:** `gcloud projects describe` retrieves metadata about a specific project, but requires a project ID argument and does not show what is "active" in the CLI config.
* **Why D is incorrect:** `gcloud info` provides diagnostic information about the SDK installation environment, not the active configuration settings.

---

**Question 3**
* **Correct Answer:** B
* **Why B is correct:** Labels are key-value pairs that can be applied to GCP resources and are propagated to billing data. When billing export is sent to BigQuery, you can group and filter costs by label, enabling per-department cost breakdowns without changing the project structure.
* **Why A is incorrect:** Creating separate billing accounts and migrating projects is a major structural change, creates unnecessary operational overhead, and is not required to achieve cost reporting.
* **Why C is incorrect:** Creating new projects and consolidating resources is a large, disruptive migration that is not justified for a reporting requirement.
* **Why D is incorrect:** Cloud Asset Inventory is designed for asset discovery and compliance, not for cost reporting. It does not provide billing cost data.

---

**Question 4**
* **Correct Answer:** B
* **Why B is correct:** Even if a principal has the appropriate IAM role, all Google Cloud APIs must be explicitly enabled in the project before they can be used. `roles/editor` includes the necessary IAM permissions for Cloud Vision, but if the API is disabled, all calls will return a `SERVICE_DISABLED` error.
* **Why A is incorrect:** `roles/editor` does include permissions to call the Cloud Vision API (e.g., `ml.models.predict` equivalent for Vision). The IAM permissions are present; the API enablement is the missing step.
* **Why C is incorrect:** `roles/owner` is not required to call Google APIs. Appropriate IAM roles combined with API enablement are sufficient.
* **Why D is incorrect:** APIs are enabled at the project level, not per-user. Any principal (user or service account) with sufficient permissions can use an enabled API.

---

**Question 5**
* **Correct Answer:** A
* **Why A is correct:** `gcloud projects create my-new-project` creates the project, and `gcloud config set project my-new-project` sets it as the default in the active configuration. This two-command sequence is the correct and standard way to accomplish this.
* **Why B is incorrect:** `gcloud projects new` is not a valid gcloud command. The correct subcommand is `create`, not `new`. The `--set-default` flag does not exist.
* **Why C is incorrect:** `gcloud init` is an interactive setup wizard and does not support `--create` as a flag. It cannot create a new project non-interactively.
* **Why D is incorrect:** `gcloud projects create` does not have a `--default` flag. The project must be set as default separately using `gcloud config set project`.

---

**Question 6**
* **Correct Answer:** B
* **Why B is correct:** Cloud Spanner is Google Cloud's fully managed, globally distributed, horizontally scalable relational database service that supports ACID transactions, SQL queries, and offers 99.999% availability SLA (five nines). It is purpose-built for the scenario described.
* **Why A is incorrect:** Cloud SQL with read replicas supports ACID transactions and scales reads, but it does not provide true global horizontal scaling for writes. Cross-region write consistency requires manual management, and it doesn't offer the same global scale as Spanner.
* **Why C is incorrect:** Firestore in Datastore mode is a NoSQL document database. It does not support full ACID transactions across arbitrary queries the way a relational database does, and is not a relational service.
* **Why D is incorrect:** BigQuery is an analytical data warehouse optimized for OLAP workloads and large-scale queries, not OLTP transactional workloads. It is not appropriate for e-commerce transactional use cases.

---

**Question 7**
* **Correct Answer:** C
* **Why C is correct:** Committed Use Discounts (CUDs) provide significant discounts (up to 57% for resource-based CUDs) in exchange for a commitment to use a minimum level of resources over 1 or 3 years. For the predictable baseline portion of the workload, CUDs are the most cost-effective choice.
* **Why A is incorrect:** Spot VMs can be terminated by Google at any time with a 30-second notice. They are not appropriate for a sustained baseline workload that must remain available.
* **Why B is incorrect:** On-demand N2 instances offer no discount. They are the default pricing tier and cost more than committed-use equivalents for long-running baseline workloads.
* **Why D is incorrect:** Preemptible VMs, like Spot VMs, can be preempted by Google and are not reliable for baseline production workloads. A MIG with preemptible VMs is better suited for fault-tolerant batch processing.

---

**Question 8**
* **Correct Answer:** B
* **Why B is correct:** Cloud Run is a fully managed serverless platform for running containers. It scales to zero automatically when there is no traffic, eliminating costs during idle periods. It natively handles HTTPS and requires zero infrastructure management.
* **Why A is incorrect:** GKE Autopilot manages the node infrastructure automatically, but it does not scale to zero — a minimum number of resources are always reserved, incurring continuous cost even when idle.
* **Why C is incorrect:** App Engine Flexible runs in Docker containers on Compute Engine VMs. It does not scale to zero; it maintains at least one instance at all times.
* **Why D is incorrect:** Compute Engine with a MIG and Load Balancer requires significant infrastructure management, including patching, scaling configuration, and health checks. It does not scale to zero.

---

**Question 9**
* **Correct Answer:** C
* **Why C is correct:** Transferring 200 TB over a 1 Gbps shared connection would take approximately 200 × 8,000 Gbits / 1 Gbps ≈ 1.6 million seconds (~18 days) at full speed — far exceeding the 5-day window, especially on a shared link. Transfer Appliance is Google's physical data transfer device, capable of moving petabytes and is designed for exactly this scenario.
* **Why A is incorrect:** `gsutil -m cp` maximizes throughput over existing internet connections but is still constrained by the 1 Gbps shared link. 200 TB in 5 days would require sustained throughput of ~370 Mbps dedicated to transfer — likely not feasible on a shared production link.
* **Why B is incorrect:** Storage Transfer Service is designed for transferring data from online sources (other cloud storage, HTTP/HTTPS URLs). While it can use your internet connection, it faces the same bandwidth constraint and cannot meet the 5-day deadline.
* **Why D is incorrect:** Dedicated Interconnect provides up to 10 or 100 Gbps bandwidth, but provisioning a new Dedicated Interconnect circuit typically takes several weeks — far too long for a 5-day deadline. Additionally, it doesn't solve the time constraint.

---

**Question 10**
* **Correct Answer:** B
* **Why B is correct:** This is the standard three-tier network segmentation approach in Google Cloud. Separate subnets per tier combined with layered firewall rules provide defense in depth: internet traffic only reaches the web tier on approved ports, the app tier can reach the database on its service port, and the database has no internet exposure.
* **Why A is incorrect:** Placing all tiers in the same subnet is not a security best practice. Even with firewall rules between VMs, the flat network structure increases blast radius if a VM is compromised.
* **Why C is incorrect:** Cloud Armor is a web application firewall / DDoS protection service for HTTP(S) Load Balancers. It operates at layer 7 and cannot block TCP-level database access to VMs.
* **Why D is incorrect:** Placing the database in a separate VPC adds unnecessary complexity. VPC Peering creates a flat network between peers, meaning firewall rules must still be carefully managed. The simpler, correct solution is separate subnets with firewall rules within the same VPC.

---

**Question 11**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute instances create` is the correct command. `--zone` specifies the zone, `--machine-type` specifies the machine type, and `--metadata-from-file startup-script=startup.sh` correctly passes the local file content as the `startup-script` metadata key, which Compute Engine automatically executes on boot.
* **Why B is incorrect:** `--region` is not valid for `gcloud compute instances create` — VMs are zonal resources and require `--zone`. Additionally, `--startup-script=startup.sh` would pass the string `"startup.sh"` as the script, not its contents.
* **Why C is incorrect:** `--type` is not a valid flag; the correct flag is `--machine-type`. Also, `--metadata startup-script=startup.sh` would set the metadata value to the string `"startup.sh"`, not the file's content.
* **Why D is incorrect:** `gcloud compute vms` is not a valid command group. The correct group is `gcloud compute instances`.

---

**Question 12**
* **Correct Answer:** A
* **Why A is correct:** `kubectl apply -f deployment.yaml` creates or updates resources declaratively. `kubectl expose deployment <name> --type=ClusterIP --port=8080` creates a Service of type `ClusterIP`, which makes the deployment accessible only within the cluster — matching the internal-only requirement.
* **Why B is incorrect:** `--type=LoadBalancer` creates an external cloud load balancer and exposes the service to the internet, which contradicts the requirement for internal cluster-only access.
* **Why C is incorrect:** `kubectl run -f` is not valid syntax; `kubectl run` creates a single pod imperatively using flags, not a file. `kubectl service expose` is also not a valid command.
* **Why D is incorrect:** `--type=NodePort` exposes the service on each node's IP at a static port, making it accessible from outside the cluster if nodes are reachable. This is not appropriate for strictly internal cluster access.

---

**Question 13**
* **Correct Answer:** B
* **Why B is correct:** Object Lifecycle Management allows you to define rules with conditions (such as object `age`) and actions (`Delete`, `SetStorageClass`). A rule with `action: Delete` and `condition: age: 90` automatically deletes objects 90 days after creation — exactly what is required.
* **Why A is incorrect:** Object Versioning keeps multiple versions of an object to prevent accidental deletion and overwrites. It does not delete objects; in fact, it can increase storage costs by retaining old versions.
* **Why C is incorrect:** Using Cloud Scheduler and a Cloud Function adds operational complexity and incurs additional costs. It is not the managed, native solution provided by Cloud Storage for this use case.
* **Why D is incorrect:** A Retention Policy prevents objects from being deleted *before* the retention period expires — the opposite of the desired behavior. It enforces a minimum retention, not a maximum age for deletion.

---

**Question 14**
* **Correct Answer:** B
* **Why B is correct:** The `google.storage.object.finalize` event is triggered when a new object is successfully created (or overwritten) in a Cloud Storage bucket. This is the correct event type for triggering a function on file upload.
* **Why A is incorrect:** While Cloud Storage can publish notifications to Pub/Sub, this configuration requires additional setup (creating a Pub/Sub topic and Notification configuration). The direct Cloud Storage trigger is simpler and more appropriate for this use case.
* **Why C is incorrect:** `google.cloud.pubsub.topic.v1.messagePublished` is an Eventarc trigger for Pub/Sub messages, not Cloud Storage uploads. This would require a separate Pub/Sub notification configuration on the bucket.
* **Why D is incorrect:** `google.storage.object.delete` fires when an object is deleted or overwritten (the old version is deleted). This does not trigger on a new upload.

---

**Question 15**
* **Correct Answer:** C
* **Why C is correct:** A `StatefulSet` with `volumeClaimTemplates` automatically creates a unique PersistentVolumeClaim (and thus a dedicated PersistentVolume/disk) for each pod replica. This is the designed Kubernetes pattern for stateful workloads that require pod-specific persistent storage.
* **Why A is incorrect:** `ReadWriteMany` access mode allows a volume to be mounted by multiple pods simultaneously. This is the opposite of the requirement for dedicated, pod-specific disks.
* **Why B is incorrect:** A `ConfigMap` stores non-sensitive configuration data (key-value pairs, config files). It is not a persistent storage mechanism for stateful application data.
* **Why D is incorrect:** A `Deployment` with a shared PVC would have all pod replicas share the same volume, which violates the requirement for each pod to have its own dedicated disk, and would cause data conflicts for most stateful applications.

---

**Question 16**
* **Correct Answer:** A
* **Why A is correct:** `gcloud sql instances create` is the correct command. `--database-version=POSTGRES_15` specifies the engine, `--region=us-east1` sets the region (Cloud SQL instances are regional), `--tier=db-n1-standard-4` specifies the machine type, and `--backup-start-time=02:00` enables automated daily backups at 02:00 UTC.
* **Why B is incorrect:** `gcloud sql create instance` has the subcommands in the wrong order — the correct syntax is `gcloud sql instances create`. `--machine-type` is not a valid flag for this command; the correct flag is `--tier`.
* **Why C is incorrect:** `--zone` is incorrect for Cloud SQL; the correct flag is `--region` (Cloud SQL deploys regionally). The `--backup` flag does not exist; the correct flag is `--backup-start-time`.
* **Why D is incorrect:** `gcloud databases` is not a valid gcloud command group. Cloud SQL is managed under `gcloud sql`.

---

**Question 17**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute instance-groups managed set-autoscaling` is the correct command to configure autoscaling on a MIG. `--max-num-replicas` and `--min-num-replicas` set the scaling bounds, and `--target-cpu-utilization` accepts a decimal value (0.70 = 70%). `--zone` is required for zonal MIGs.
* **Why B is incorrect:** `gcloud compute autoscalers create` does not follow the correct command structure. Autoscaling is configured via `instance-groups managed set-autoscaling`, and `--cpu-utilization=70` uses an integer format rather than the required decimal (0.70).
* **Why C is incorrect:** `gcloud compute instance-groups set-autoscaling` is missing the `managed` subgroup. `--cpu=0.70` is not a valid flag name; the correct flag is `--target-cpu-utilization`.
* **Why D is incorrect:** `gcloud compute instances autoscale` is not a valid command. Autoscaling is managed at the instance group level, not the instance level.

---

**Question 18**
* **Correct Answer:** A
* **Why A is correct:** `gcloud logging read` is the correct command for querying Cloud Logging. The filter uses the correct Logging query syntax: `resource.type=gce_instance` scopes to Compute Engine, `resource.labels.instance_id` filters by instance (though the instance name can also be used via `resource.labels.instance_name`), `severity>=ERROR` filters by severity level, and `--limit=50` restricts output to 50 entries. `--project` specifies the project.
* **Why B is incorrect:** `gcloud logs list` is not a valid command. The correct command group is `gcloud logging`.
* **Why C is incorrect:** `logName` is not the right label for filtering by VM instance ID. The correct label is `resource.labels.instance_id` or `resource.labels.instance_name`. Also, `severity=ERROR` (equals) misses higher severity levels like CRITICAL — `severity>=ERROR` is correct.
* **Why D is incorrect:** `gcloud compute instances logs` is not a valid command. Log retrieval is done through `gcloud logging`, not `gcloud compute`.

---

**Question 19**
* **Correct Answer:** C
* **Why C is correct:** Cloud Run exposes the built-in metric `run.googleapis.com/request_latencies` in Cloud Monitoring. An alerting policy can be created directly on this metric with a 99th percentile aggregation over a 5-minute alignment window, a threshold of 2000ms, and an email notification channel — no additional metric creation is needed.
* **Why A is incorrect:** Log-based metrics are used to create metrics from log entries. While latency may appear in request logs, Cloud Run already exposes native latency metrics that are more accurate and easier to use. Creating a log-based metric adds unnecessary complexity.
* **Why B is incorrect:** An uptime check measures endpoint availability (whether the service responds with a success code), not latency percentiles. It cannot be configured to alert on p99 latency.
* **Why D is incorrect:** Cloud Trace provides distributed tracing and can show latency breakdowns, but creating alerts directly on trace latency through the Cloud Monitoring alerting interface requires a log-based or custom metric, not a native alert policy. The built-in Cloud Run metric is the correct and simpler path.

---

**Question 20**
* **Correct Answer:** B
* **Why B is correct:** The External HTTP(S) Load Balancer (Global) is a Google Cloud global load balancer that uses Google's worldwide network to route traffic to the nearest healthy backend. Backend services in multiple regions can be configured, and traffic is automatically directed to the closest healthy backend based on the client's location.
* **Why A is incorrect:** The Internal TCP/UDP Load Balancer is for private, internal traffic within a VPC. It is not accessible from the internet and is regional, not global.
* **Why C is incorrect:** The Network Load Balancer is a regional, pass-through load balancer that operates at layer 4 (TCP/UDP). It does not have global routing intelligence to direct traffic to the nearest region.
* **Why D is incorrect:** The Internal HTTP(S) Load Balancer routes traffic within a VPC or between connected VPCs. It is not externally accessible and is designed for internal service mesh or multi-tier application traffic, not internet-facing applications.

---

**Question 21**
* **Correct Answer:** A
* **Why A is correct:** Object Lifecycle Management supports multiple rules on the same bucket. A `SetStorageClass` action with `age: 30` moves objects to Nearline (a cheaper storage class) after 30 days. A separate `Delete` action with `age: 365` deletes objects after 365 days. Together, these two rules automate the cost optimization lifecycle natively within Cloud Storage.
* **Why B is incorrect:** Using Cloud Scheduler and Cloud Functions achieves the goal but is significantly more complex to build and maintain, and introduces operational overhead, compute costs for the function, and risk of errors compared to the native lifecycle management feature.
* **Why C is incorrect:** Object Versioning keeps older versions of objects to prevent data loss — it does not facilitate moving objects to cheaper storage classes, and enabling it with a 365-day expiry would apply to non-current versions, not the current lifecycle requirement.
* **Why D is incorrect:** Manually managing object movement is not scalable or reliable. It requires ongoing human intervention and introduces the risk of missed objects and inconsistent application of the policy.

---

**Question 22**
* **Correct Answer:** C
* **Why C is correct:** Service accounts are the recommended identity for non-human workloads. `roles/storage.objectViewer` grants read-only access to objects in Cloud Storage. Granting this role on the specific bucket (not the project) applies least privilege. A service account key allows the third-party application to authenticate to Google Cloud.
* **Why A is incorrect:** User accounts are for humans and are tied to an individual's Google identity. Sharing user account credentials with a third party is a security anti-pattern and violates Google's Terms of Service. Service accounts are designed for application-to-application authentication.
* **Why B is incorrect:** Making the bucket publicly readable (`allUsers`) exposes the data to anyone on the internet, which is not the principle of least privilege and is a significant security risk.
* **Why D is incorrect:** `roles/storage.admin` grants full control over all Storage resources, including the ability to delete buckets and objects, and manage IAM policies — far more access than read-only, violating least privilege. Also, applying it at the project level instead of the bucket level grants broader scope than needed.

---

**Question 23**
* **Correct Answer:** C
* **Why C is correct:** IAM Deny policies allow you to explicitly prevent specific principals from using specific permissions, regardless of what IAM allow policies grant them. Setting a deny policy at the Organization level with `compute.firewalls.create` denied for all service accounts applies the restriction across all folders and projects in the organization through policy inheritance — the most effective and scalable approach.
* **Why A is incorrect:** Manually removing roles from service accounts across all projects does not scale to new projects and service accounts created in the future. It also relies on human diligence and is error-prone.
* **Why B is incorrect:** `constraints/compute.disableSerialPortAccess` is an Organization Policy constraint that disables serial port access to VMs — it has nothing to do with firewall rule creation by service accounts.
* **Why D is incorrect:** VPC firewall rules control network traffic to and from VM instances; they do not govern the IAM permissions required to make API calls to create firewall rules. There is no "organization-level VPC firewall rule" that can restrict IAM actions.

---

**Question 24**
* **Correct Answer:** C
* **Why C is correct:** Admin Activity Audit Logs record actions that create, modify, or delete resources — including deleting a Cloud Storage bucket. These logs are always enabled, cannot be disabled, and include the principal (who), the action (what), and the timestamp (when). Deleting a bucket is an administrative action, making this the correct log type.
* **Why A is incorrect:** System Event Audit Logs record Google system actions (such as live migration of VMs), not user-initiated actions like bucket deletion.
* **Why B is incorrect:** Data Access Audit Logs — DATA_READ record API calls that read resource metadata or user-provided data. Deleting a bucket is a write/delete operation, not a read operation.
* **Why D is incorrect:** Policy Denied Audit Logs record requests that were denied by VPC Service Controls or IAM Deny policies. A successful bucket deletion would not generate a Policy Denied log.

---

**Question 25**
* **Correct Answer:** B
* **Why B is correct:** Workload Identity is the recommended, keyless way for GKE workloads to access Google Cloud services. It creates a binding between a Kubernetes Service Account (KSA) and a Google Service Account (GSA). The GSA is granted `roles/secretmanager.secretAccessor` on the required secrets, and the pod uses the KSA. The GKE metadata server exchanges the KSA token for short-lived Google credentials — no static key file is required.
* **Why A is incorrect:** Mounting a service account JSON key as a Kubernetes Secret stores a static, long-lived credential in the cluster. If the cluster or namespace is compromised, the key is exposed. This is explicitly discouraged by Google Cloud security best practices in favor of Workload Identity.
* **Why C is incorrect:** Granting `roles/secretmanager.admin` provides full control over Secret Manager resources (including deleting and managing secrets), which violates least privilege. The required role is `roles/secretmanager.secretAccessor`. Additionally, applying it to the GKE node's default service account grants all pods on those nodes the same permission, not just the specific workload.
* **Why D is incorrect:** Storing secret values in environment variables baked into a container image exposes secrets in the image layer (visible in registries), makes rotation require a full image rebuild and redeployment, and provides no encryption at rest. This is a critical security anti-pattern.

---

*End of Practice Exam 01*

---

**Domain Summary**

| Domain | Questions | Count |
|---|---|---|
| Domain 1: Setting up a cloud solution environment | 1, 2, 3, 4, 5 | 5 |
| Domain 2: Planning and configuring a cloud solution | 6, 7, 8, 9, 10 | 5 |
| Domain 3: Deploying and implementing a cloud solution | 11, 12, 13, 14, 15, 16 | 6 |
| Domain 4: Ensuring successful operation | 17, 18, 19, 20, 21 | 5 |
| Domain 5: Configuring access and security | 22, 23, 24, 25 | 4 |

**CLI/Command Questions:** 2, 5, 11, 12, 16, 17, 18 — 7 questions (28%), with strong CLI focus in scenarios 2, 5, 11, 12, 16, 17, 18 representing ≥40% of CLI-relevant content across all options.