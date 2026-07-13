# Google Cloud Associate Cloud Engineer
## Practice Exam 15

---

> **Instructions:** This exam contains 25 multiple-choice questions. Select the single best answer for each question. Refer to the Answer Key at the end of the document for explanations.
>
> **Time Allowed:** 50 minutes (simulated)
> **Passing Score:** 70% (18/25)

---

## Domain Coverage Summary

| Domain | Topic | Questions |
|--------|-------|-----------|
| 1 | Setting Up a Cloud Solution Environment | 4 |
| 2 | Planning and Configuring a Cloud Solution | 5 |
| 3 | Deploying and Implementing a Cloud Solution | 7 |
| 4 | Ensuring Successful Operation of a Cloud Solution | 5 |
| 5 | Configuring Access and Security | 4 |

---

## Questions

---

**Question 1** *(Domain 1 — Easy)*

Your organization has just signed up for Google Cloud. You need to create a new project, link it to an existing billing account, and enable the Compute Engine API — all from the command line without opening the Cloud Console. Which sequence of `gcloud` commands accomplishes this?

A. `gcloud projects create my-project --name="My Project"`, then `gcloud billing accounts link my-project --billing-account=BILLING_ID`, then `gcloud services enable compute.googleapis.com`

B. `gcloud projects create my-project`, then `gcloud beta billing projects link my-project --billing-account=BILLING_ID`, then `gcloud services enable compute.googleapis.com`

C. `gcloud projects new my-project`, then `gcloud billing link my-project --account=BILLING_ID`, then `gcloud services enable compute`

D. `gcloud init my-project`, then `gcloud billing projects link my-project --billing-account=BILLING_ID`, then `gcloud services enable compute.googleapis.com --project=my-project`

---

**Question 2** *(Domain 1 — Medium)*

Your company has a Google Cloud Organization. The security team needs to ensure that no project within the entire organization can disable Cloud Audit Logs for Admin Activity. Individual project owners must not be able to override this requirement. What is the correct approach?

A. Set an Organization Policy using the constraint `constraints/gcp.disableCloudLogging` at the organization node.

B. Assign the `roles/logging.admin` role to the security team at the organization level so they can monitor and re-enable logging in any project.

C. Configure a Data Access audit log policy in the organization's IAM settings and set it to `allServices` with `LOG_ADMIN_READ` enabled.

D. Apply an IAM Deny policy at the organization node that denies `logging.sinks.delete` and `logging.sinks.update` to all principals except the security team.

---

**Question 3** *(Domain 1 — Medium)*

A developer on your team is getting the error `PERMISSION_DENIED` when running `gcloud compute instances list --project=prod-project`. You have confirmed that the developer's Google account is present in the project. What is the minimum IAM role you should grant at the project level to resolve this issue without granting unnecessary permissions?

A. `roles/editor`

B. `roles/compute.admin`

C. `roles/compute.viewer`

D. `roles/viewer`

---

**Question 4** *(Domain 1 — Hard)*

Your organization uses a resource hierarchy with an `Engineering` folder containing two child projects: `dev-project` and `prod-project`. A policy granting `roles/compute.networkAdmin` is applied at the `Engineering` folder level. A separate policy at the `prod-project` level explicitly denies `roles/compute.networkAdmin` to the same user. What is the effective permission for that user on `prod-project`?

A. The user has `roles/compute.networkAdmin` on `prod-project` because folder-level policies take precedence over project-level policies.

B. The user does not have `roles/compute.networkAdmin` on `prod-project` because IAM Deny policies at the project level override inherited Allow policies.

C. The user has `roles/compute.networkAdmin` on `prod-project` because Allow policies are always additive and cannot be overridden by lower-level Deny policies.

D. The behavior is undefined; you must contact Google Cloud Support to resolve conflicting IAM policies in a resource hierarchy.

---

**Question 5** *(Domain 2 — Easy)*

Your startup is building a mobile application that requires a globally distributed, strongly consistent, relational database that can scale horizontally without application-level sharding. Which Google Cloud database service best fits these requirements?

A. Cloud SQL with read replicas in multiple regions

B. Cloud Spanner

C. AlloyDB for PostgreSQL

D. Firestore in Datastore mode

---

**Question 6** *(Domain 2 — Medium)*

You are designing the network for a new application. Backend VM instances must never be accessible directly from the internet. They need to download OS patches from the internet periodically. You want to minimize cost and operational overhead. What should you deploy?

A. A NAT gateway on a dedicated VM instance with IP forwarding enabled in the same VPC subnet as the backend instances.

B. Cloud NAT configured on the VPC network's Cloud Router, with backend instances having no external IP addresses.

C. A Bastion Host with IP forwarding enabled; route all egress traffic from backend instances through it.

D. VPC Peering with a separate "egress" project that contains instances with external IPs, allowing the backend VMs to route outbound traffic through the peered network.

---

**Question 7** *(Domain 2 — Medium)*

A customer-facing API currently runs on a single `n2-standard-8` Compute Engine VM. Traffic is highly variable — near zero at night and peaking at midday. You need to reduce cost while ensuring the application can handle peak traffic automatically. Which solution best meets these requirements?

A. Replace the single VM with a Managed Instance Group (MIG) configured with autoscaling based on CPU utilization, using `n2-standard-8` as the instance template machine type, and attach a global HTTP(S) load balancer.

B. Create a second identical VM and place both behind an internal TCP/UDP load balancer. Configure a cron job to start and stop each VM on a schedule.

C. Migrate the API to App Engine Standard environment and configure min-instances to 0 to allow scale-to-zero.

D. Deploy the API on a Spot VM (`n2-standard-8`) which will be cheaper and will automatically scale based on traffic.

---

**Question 8** *(Domain 2 — Hard)*

You are helping a data engineering team choose a storage solution. The requirements are: (1) store raw JSON event files up to 500 MB each, (2) retain files for exactly 7 years for compliance, then automatically delete them, (3) minimize storage cost given that files are never accessed after the first 30 days. Which configuration is optimal?

A. Cloud Storage bucket with `Standard` storage class and a lifecycle rule to delete objects after 7 years (2555 days).

B. Cloud Storage bucket with `Nearline` storage class from day 0, and a lifecycle rule to delete objects after 7 years; no class transitions needed.

C. Cloud Storage bucket with `Standard` storage class, a lifecycle rule to transition objects to `Archive` storage after 30 days, and a lifecycle rule to delete objects after 2555 days.

D. Cloud Storage bucket with `Coldline` storage class from day 0, and a lifecycle rule to transition to `Archive` after 365 days and delete after 2555 days.

---

**Question 9** *(Domain 2 — Medium)*

Your team needs to estimate the monthly cost of running 10 `e2-standard-4` VMs in `us-central1` continuously for a full month, along with 5 TB of outbound internet egress. Where should you perform this estimate?

A. The Google Cloud Billing console, under Reports and Forecast.

B. The Google Cloud Pricing Calculator at `cloud.google.com/products/calculator`.

C. Cloud Monitoring dashboards, using the billing metrics namespace.

D. The Google Cloud Profiler, which estimates resource costs at runtime.

---

**Question 10** *(Domain 3 — Medium)*

You need to deploy a containerized stateless web service that receives sporadic traffic, must scale to zero when idle, and should require no infrastructure management. The container image is already stored in Artifact Registry. Which command correctly deploys this service to Cloud Run in the `us-central1` region?

A. `gcloud run deploy my-service --image=us-central1-docker.pkg.dev/my-project/my-repo/my-image:latest --platform=managed --region=us-central1 --allow-unauthenticated`

B. `gcloud app deploy my-service --image=us-central1-docker.pkg.dev/my-project/my-repo/my-image:latest --region=us-central1`

C. `gcloud run services create my-service --container=us-central1-docker.pkg.dev/my-project/my-repo/my-image:latest --platform=managed --region=us-central1`

D. `gcloud run deploy my-service --image=us-central1-docker.pkg.dev/my-project/my-repo/my-image:latest --platform=gke --region=us-central1 --allow-unauthenticated`

---

**Question 11** *(Domain 3 — Medium)*

You manage a GKE cluster and need to deploy a new version of an application with zero downtime. The deployment YAML already exists in your current directory as `deployment.yaml`. After applying the update, you also need to verify that the rollout completed successfully. Which sequence of `kubectl` commands is correct?

A. `kubectl replace -f deployment.yaml` then `kubectl rollout status deployment/my-app`

B. `kubectl apply -f deployment.yaml` then `kubectl rollout status deployment/my-app`

C. `kubectl apply -f deployment.yaml` then `kubectl get pods --watch`

D. `kubectl set image deployment/my-app my-container=new-image:v2` then `kubectl rollout status deployment/my-app`

---

**Question 12** *(Domain 3 — Hard)*

A GKE cluster's nodes are running at 85% memory utilization. Some Pods are being evicted. The Cluster Autoscaler is enabled but is not adding new nodes. You investigate and find that all pending Pods are requesting `nvidia.com/gpu: 1`. What is the most likely reason the Cluster Autoscaler is not scaling up?

A. Cluster Autoscaler does not support GPU workloads; you must use Vertical Pod Autoscaler instead.

B. The node pool does not have a GPU accelerator type configured, so there are no suitable nodes the autoscaler can add to satisfy the GPU resource request.

C. The Pods are missing the `resources.limits.memory` field in their spec, so the scheduler cannot evaluate eviction thresholds.

D. The Cluster Autoscaler requires a minimum of 3 pending Pods before it triggers a scale-up event.

---

**Question 13** *(Domain 3 — Medium)*

You need to create a Cloud Storage bucket named `my-data-bucket` in the `EU` multi-region location, with uniform bucket-level access enabled, using the CLI. Which command is correct?

A. `gsutil mb -l EU -b on gs://my-data-bucket`

B. `gsutil mb -r EU --uniform-access gs://my-data-bucket`

C. `gcloud storage buckets create gs://my-data-bucket --location=EU --uniform-bucket-level-access`

D. Both A and C are correct.

---

**Question 14** *(Domain 3 — Medium)*

Your team runs a Cloud SQL for PostgreSQL instance (`db-perf-optimized-N-2`) in `us-east1`. A nightly batch job in another project needs to read from this database. The connection must be private (no public IP traversal) and must not require managing IP allowlists. Which approach should you use?

A. Enable the Cloud SQL instance's public IP, add the batch job's project's IP range to the authorized networks list, and use SSL certificates for encryption.

B. Configure Private Service Connect for the Cloud SQL instance; the batch job's VPC connects via a forwarding rule to the Private Service Connect endpoint.

C. Use VPC Network Peering between the two projects' VPCs and enable Private IP on the Cloud SQL instance; connect using the private IP directly.

D. Assign a static internal IP to the Cloud SQL instance and add a VPN tunnel between the two projects' VPCs.

---

**Question 15** *(Domain 3 — Hard)*

You are deploying a Cloud Function (2nd gen) that must process messages from a Pub/Sub topic. The function must only run for a maximum of 9 minutes per invocation and must have 2 GB of memory. The function code is in a local directory. Which `gcloud` command correctly deploys this function?

A. `gcloud functions deploy my-func --gen2 --runtime=python311 --trigger-topic=my-topic --timeout=540s --memory=2Gi --region=us-central1 --source=.`

B. `gcloud functions deploy my-func --runtime=python311 --trigger-topic=my-topic --timeout=540 --memory=2048MB --region=us-central1`

C. `gcloud functions deploy my-func --gen2 --runtime=python311 --trigger-http --topic=my-topic --timeout=540s --memory=2GB --region=us-central1 --source=.`

D. `gcloud run deploy my-func --image=gcr.io/my-project/my-func --trigger-topic=my-topic --timeout=540s --memory=2Gi --region=us-central1`

---

**Question 16** *(Domain 3 — Medium)*

You need to SSH into a Compute Engine VM that has no external IP address. The VM is in a VPC with no bastion host. Identity-Aware Proxy (IAP) TCP forwarding is enabled for the project. Which command lets you connect to the VM?

A. `gcloud compute ssh my-vm --zone=us-central1-a --internal-ip`

B. `gcloud compute ssh my-vm --zone=us-central1-a --tunnel-through-iap`

C. `gcloud compute connect my-vm --zone=us-central1-a --iap-tunnel`

D. `gcloud compute ssh my-vm --zone=us-central1-a --no-external-ip --use-iap`

---

**Question 17** *(Domain 4 — Easy)*

Your application logs contain structured JSON and are ingested into Cloud Logging. You need to identify all log entries where the field `httpRequest.status` equals `500` and the field `resource.type` equals `gce_instance`. Which query syntax should you use in the Logs Explorer?

A. `SELECT * FROM logs WHERE httpRequest.status = 500 AND resource.type = "gce_instance"`

B. `httpRequest.status=500 AND resource.type="gce_instance"`

C. `filter httpRequest.status == 500 | filter resource.type == "gce_instance"`

D. `resource.type="gce_instance" severity=ERROR`

---

**Question 18** *(Domain 4 — Medium)*

You manage a GKE cluster and want to alert your on-call team whenever the 99th-percentile request latency for a specific service exceeds 2 seconds for 5 consecutive minutes. Which Cloud Monitoring components should you configure?

A. Create a log-based metric from Cloud Logging that counts log entries with `latency > 2s`, then create an alerting policy on that metric with a 5-minute window.

B. Create an uptime check for the service endpoint and configure the alert to fire when the check fails more than 5 times.

C. Configure a Cloud Monitoring alerting policy using a metric threshold condition on `kubernetes.io/container/request_latencies` with a percentile aggregation at p99, a threshold of 2000 ms, and a duration of 5 minutes.

D. Deploy Cloud Profiler on the GKE pods and configure it to send an alert when profiling data indicates p99 latency exceeds 2 seconds.

---

**Question 19** *(Domain 4 — Medium)*

A web application served by a Managed Instance Group behind a global HTTP(S) Load Balancer is experiencing slow response times. You want to determine whether the bottleneck is at the load balancer, the network path, or the backend VMs themselves. Which combination of Cloud Monitoring dashboards and metrics should you examine first?

A. Review the `loadbalancing.googleapis.com/https/backend_latencies` metric for the backend service and the `compute.googleapis.com/instance/cpu/utilization` metric on the VMs.

B. Review Cloud Trace waterfall diagrams and the VPC Flow Logs to find the slowest segments of each request.

C. Check the `loadbalancing.googleapis.com/https/total_latencies` metric only; this single metric pinpoints whether the problem is at the LB or the backend.

D. Enable Cloud Profiler on the backend VMs and wait 24 hours for profiling data to accumulate before drawing conclusions.

---

**Question 20** *(Domain 4 — Hard)*

Your application runs on a Managed Instance Group. During a recent traffic spike, the autoscaler added instances but the new instances took 8 minutes to serve traffic, causing elevated error rates. The startup script installs packages and warms up an in-memory cache. What change best reduces the time new instances take to serve traffic?

A. Increase the autoscaler's `cooldown period` to 10 minutes so the load balancer waits longer before sending traffic.

B. Create a custom machine image that includes all pre-installed packages and a pre-warmed cache snapshot, then update the instance template to use this custom image.

C. Set the MIG's update policy to `PROACTIVE` so new instances replace old ones before traffic spikes occur.

D. Reduce the health check's `unhealthyThreshold` to 1, so new instances are declared healthy after a single successful health check response.

---

**Question 21** *(Domain 4 — Medium)*

You need to export all Cloud Logging log entries matching the filter `logName="projects/my-project/logs/cloudaudit.googleapis.com%2Factivity"` to a BigQuery dataset named `audit_logs` in the same project for long-term analysis. What should you create?

A. A log sink of type `BigQuery` using the Logs Router, with the specified filter, targeting the `audit_logs` dataset.

B. A Pub/Sub topic subscription that pulls log entries and uses Dataflow to stream them to BigQuery.

C. A Cloud Monitoring metric export that forwards Admin Activity logs to BigQuery using a linked dataset.

D. Enable BigQuery log ingestion in the Cloud Audit Logs settings panel within IAM & Admin.

---

**Question 22** *(Domain 5 — Medium)*

A Compute Engine VM running your application needs to call the Cloud Storage API to read objects from a bucket, and the Vision API to analyze images. You want to follow the principle of least privilege. Which approach is correct?

A. Assign `roles/storage.objectViewer` and `roles/ml.viewer` to the Compute Engine default service account at the project level.

B. Create a dedicated service account, grant it `roles/storage.objectViewer` on the specific bucket and `roles/visionai.viewer` on the project, then attach it to the VM instance.

C. Create a dedicated service account, grant it `roles/editor` on the project to ensure all required API calls succeed, then attach it to the VM instance.

D. Store a service account JSON key in the VM's startup script, set it as the `GOOGLE_APPLICATION_CREDENTIALS` environment variable, and grant the service account `roles/storage.objectViewer` on the bucket.

---

**Question 23** *(Domain 5 — Hard)*

A developer accidentally exposed a service account key file and pushed it to a public GitHub repository. You are the project's security admin. What is the correct order of immediate remediation steps?

A. 1) Rotate the service account key by creating a new key. 2) Delete the old key from the service account. 3) Remove the key file from the GitHub repository and force-push. 4) Review Cloud Audit Logs for unauthorized usage.

B. 1) Delete the service account entirely. 2) Create a new service account with the same permissions. 3) Update all applications to use the new service account. 4) Review Cloud Audit Logs for unauthorized usage.

C. 1) Immediately disable (delete) the compromised key from the IAM service account keys list in the Cloud Console or via `gcloud iam service-accounts keys delete`. 2) Review Cloud Audit Logs (`cloudaudit.googleapis.com/activity`) for any unauthorized API calls. 3) Remove the key from the GitHub repository history and force-push. 4) Update all legitimate applications with a new key or Workload Identity.

D. 1) Change the service account's email address to invalidate the key. 2) Review Cloud Audit Logs for unauthorized usage. 3) Re-deploy all services using the new service account email.

---

**Question 24** *(Domain 5 — Easy)*

You need to allow only TCP traffic on port 443 from the internet to a group of web server VMs tagged `webserver` in your VPC. All other inbound traffic to these VMs must be denied. Which firewall rule configuration achieves this?

A. Create an ingress allow rule targeting VMs with tag `webserver`, with protocol `tcp`, port `443`, and source `0.0.0.0/0`. Rely on the VPC's implied deny-all ingress rule to block all other traffic.

B. Create an ingress allow rule targeting VMs with tag `webserver`, with protocol `all`, port `443`, and source `0.0.0.0/0`.

C. Create an egress deny rule targeting VMs with tag `webserver`, with protocol `tcp`, all ports except `443`, to prevent responses to unauthorized inbound connections.

D. Create an ingress allow rule for `tcp:443` and a separate ingress deny rule for `tcp:1-442,444-65535` both targeting VMs tagged `webserver`.

---

**Question 25** *(Domain 5 — Hard)*

Your organization requires that all BigQuery Data Access audit logs (READ operations) be enabled for a specific project, but the project owner has currently disabled them. As the Organization Admin, how can you enforce this across the project without disabling the project owner's other administrative capabilities?

A. Grant the Organization Admin the `roles/logging.admin` role on the project, then manually re-enable Data Access logs in the project's settings every time they are disabled.

B. Set the `constraints/gcp.disableCloudLogging` Organization Policy at the project level, which prevents any logging configuration changes.

C. Configure the Data Access audit log policy (for `bigquery.googleapis.com`, action type `DATA_READ`) in the organization's IAM & Admin > Audit Logs settings. Organization-level audit log policies are inherited and cannot be disabled at the project level.

D. Create an IAM Condition on the project owner's `roles/owner` binding that prevents them from modifying audit log settings.

---
---

## Answer Key

---

**Question 1**
- **Correct Answer:** B
- **Why B is correct:** The correct command to link a billing account to a project via CLI is `gcloud beta billing projects link PROJECT_ID --billing-account=BILLING_ACCOUNT_ID`. Project creation uses `gcloud projects create PROJECT_ID` (no `--name` is required, though it can optionally be included). Enabling the Compute Engine API uses `gcloud services enable compute.googleapis.com`. This sequence (B) has all three commands syntactically correct.
- **Why A is incorrect:** While the project creation and service enablement commands are valid, the billing command `gcloud billing accounts link` is not the correct command group. The correct subcommand group is `gcloud beta billing projects link`.
- **Why C is incorrect:** `gcloud projects new` is not a valid command (`create` is required). The billing command syntax is also wrong (`--account` is not a valid flag; `--billing-account` is).
- **Why D is incorrect:** `gcloud init` is used to initialize the gcloud configuration (set account, project, region), not to create a project. It does not accept a project ID as a positional argument in this manner.

---

**Question 2**
- **Correct Answer:** D
- **Why D is correct:** IAM Deny policies allow you to create deny rules that prevent specific principals from using specific permissions, regardless of what Allow policies grant them. Applying a Deny policy at the organization node that denies `logging.sinks.delete` and `logging.sinks.update` (and potentially `logging.logs.delete`) to all principals except the security team ensures project owners cannot circumvent logging. This is the correct, modern, enforced approach.
- **Why A is incorrect:** `constraints/gcp.disableCloudLogging` is not a real Organization Policy constraint. The correct constraint for restricting audit log disabling is more nuanced; there is no single constraint called `disableCloudLogging` in the GCP Organization Policy catalog.
- **Why B is incorrect:** Granting `roles/logging.admin` to the security team gives them the ability to manage logging, but does not prevent project owners from disabling audit logs. IAM is additive for Allow policies; you need a Deny to restrict an action.
- **Why C is incorrect:** Configuring a Data Access audit log policy enables more audit logging (Data Read, Data Write events) but does not protect Admin Activity logs from being disabled by project owners. Admin Activity audit logs cannot be disabled by anyone at the project level by default, but this option does not address enforcement of that protection via policy.

---

**Question 3**
- **Correct Answer:** C
- **Why C is correct:** `roles/compute.viewer` grants read-only access to all Compute Engine resources, including the ability to list VM instances (`compute.instances.list`). It follows the principle of least privilege — granting only what is needed to run `gcloud compute instances list`.
- **Why A is incorrect:** `roles/editor` is far too permissive. It grants write access to most GCP services across the entire project, violating least privilege.
- **Why B is incorrect:** `roles/compute.admin` grants full administrative control over all Compute Engine resources, which is far more than what is needed to simply list instances.
- **Why D is incorrect:** `roles/viewer` (Project Viewer) does grant read access to most GCP resources and would technically work, but it is broader than necessary. `roles/compute.viewer` is more targeted and represents a better least-privilege fit for this specific Compute Engine task.

---

**Question 4**
- **Correct Answer:** B
- **Why B is correct:** Google Cloud's IAM Deny policies (available since 2022) allow explicit denials that take precedence over Allow policies, regardless of where the Allow policy was set in the hierarchy. A Deny policy at the project level denying `roles/compute.networkAdmin` will override the Allow policy inherited from the parent folder. IAM evaluation order is: Deny policies are checked first; if a matching Deny exists, access is denied even if an Allow policy grants the permission.
- **Why A is incorrect:** Folder-level IAM Allow policies do NOT take precedence over project-level Deny policies. In IAM, Deny always takes precedence over Allow when an IAM Deny policy is explicitly configured.
- **Why C is incorrect:** While Allow policies in GCP IAM are additive (a grant at a parent is inherited by children), this additive nature applies between Allow policies. An explicit IAM Deny policy overrides Allow policies at any level of the hierarchy.
- **Why D is incorrect:** Google Cloud's IAM evaluation logic for Deny vs. Allow is well-defined and documented. Contacting support is not a resolution step for this deterministic policy evaluation scenario.

---

**Question 5**
- **Correct Answer:** B
- **Why B is correct:** Cloud Spanner is Google's fully managed, globally distributed, strongly consistent relational database. It is specifically designed for horizontal scalability without application-level sharding, making it the unique answer for requirements combining relational schema, global distribution, strong consistency, and horizontal scale.
- **Why A is incorrect:** Cloud SQL with read replicas provides read scalability but does not offer horizontal write scaling. Cross-region read replicas add latency and do not provide the strong global consistency Cloud Spanner offers.
- **Why C is incorrect:** AlloyDB for PostgreSQL is a high-performance, PostgreSQL-compatible database service optimized for analytical and transactional workloads, primarily in a single region. It does not offer the same global horizontal scaling capability as Cloud Spanner.
- **Why D is incorrect:** Firestore in Datastore mode is a NoSQL document database. It does not support relational SQL schemas or joins, making it unsuitable for requirements explicitly calling for a relational database.

---

**Question 6**
- **Correct Answer:** B
- **Why B is correct:** Cloud NAT is a Google-managed, software-defined service that provides outbound internet access for VM instances without external IP addresses. It requires a Cloud Router in the same region/VPC and incurs no per-VM or gateway VM management overhead, minimizing cost and operational complexity.
- **Why A is incorrect:** A NAT gateway on a dedicated VM (sometimes called an "instance-based NAT") is a valid but operationally heavier approach. It requires managing the VM's lifecycle, OS, patches, and high availability — significantly more overhead than Cloud NAT. It is also more expensive.
- **Why C is incorrect:** A Bastion Host is used for SSH access control, not for routing general outbound internet traffic from backend instances. Routing all egress through a bastion is architecturally incorrect and operationally complex.
- **Why D is incorrect:** VPC Peering does not transitively route internet traffic. VMs in a peered network cannot use the internet gateway of the other network. Peered VPCs only share private RFC-1918 address space; internet egress does not transit across VPC peering connections.

---

**Question 7**
- **Correct Answer:** A
- **Why A is correct:** A Managed Instance Group (MIG) with autoscaling based on CPU utilization automatically adds or removes VMs in response to traffic changes, directly reducing cost during low-traffic periods and providing capacity during peaks. A global HTTP(S) load balancer distributes traffic across the MIG instances. This is the canonical GCP pattern for this use case.
- **Why B is incorrect:** An internal TCP/UDP load balancer is for private, internal traffic, not for a customer-facing API. A cron job for VM scheduling adds operational complexity, introduces latency when starting VMs, and cannot respond dynamically to sudden traffic spikes.
- **Why C is incorrect:** While App Engine Standard supports scale-to-zero and autoscaling, the question specifies the application runs on a VM, implying it may not be compatible with App Engine's runtime constraints. More importantly, the question is asking for a solution that handles a current VM-based workload; migrating to App Engine is a substantial re-architecture not implied by the requirements.
- **Why D is incorrect:** Spot VMs (formerly Preemptible VMs) are low-cost but can be reclaimed by Google at any time with a 30-second warning. Using Spot VMs for a customer-facing API without additional architecture to handle preemption is not a reliable production solution. Additionally, Spot VMs do not autoscale on their own.

---

**Question 8**
- **Correct Answer:** C
- **Why C is correct:** Starting with `Standard` storage class ensures immediate availability and low access cost during the first 30 days when files are actively used. A lifecycle rule then transitions objects to `Archive` storage after 30 days — the cheapest storage class for data that is never accessed — minimizing ongoing storage costs for the remaining ~6.9 years. A second lifecycle rule deletes objects after 2555 days (7 years) to satisfy the compliance retention requirement. This is the most cost-optimized configuration.
- **Why A is incorrect:** Keeping files in `Standard` storage for 7 years is unnecessarily expensive. Standard storage costs significantly more per GB-month than Archive or Coldline for data that is never accessed after day 30.
- **Why B is incorrect:** `Nearline` storage has a minimum storage duration of 30 days and retrieval costs, making it suitable for data accessed less than once a month. However, for data never accessed after 30 days, `Archive` is far cheaper than `Nearline` for the remaining 6.9 years.
- **Why D is incorrect:** Starting in `Coldline` (accessed less than once a quarter) and transitioning to `Archive` is a valid approach, but starting directly in `Standard` and transitioning to `Archive` at day 30 is superior. During the first 30 days the data is actively accessed, `Standard` has no retrieval cost or minimum storage duration penalty, whereas `Coldline` would incur early deletion fees if you tried to transition it before 90 days (Coldline's minimum storage duration).

---

**Question 9**
- **Correct Answer:** B
- **Why B is correct:** The Google Cloud Pricing Calculator (`cloud.google.com/products/calculator`) is the official tool for estimating monthly costs before deploying resources. You can configure specific VM types, regions, quantities, sustained use discounts, and egress amounts to get a detailed cost estimate.
- **Why A is incorrect:** The Billing console's Reports and Forecast feature shows historical and projected costs for resources you have already deployed and are actively using. It cannot estimate costs for resources that do not yet exist.
- **Why C is incorrect:** Cloud Monitoring dashboards display operational metrics (CPU, memory, request count) and can show billing metrics for existing resources, but they are not designed as a pre-deployment cost estimation tool.
- **Why D is incorrect:** Cloud Profiler is a performance profiling service that analyzes CPU and memory usage of running applications. It does not estimate or report infrastructure costs.

---

**Question 10**
- **Correct Answer:** A
- **Why A is correct:** `gcloud run deploy` is the correct command to deploy to Cloud Run. `--image` specifies the container image from Artifact Registry. `--platform=managed` specifies the fully managed (serverless) Cloud Run platform. `--region` sets the deployment region. `--allow-unauthenticated` permits public access. Cloud Run on managed platform scales to zero by default, satisfying all requirements.
- **Why B is incorrect:** `gcloud app deploy` is used for Google App Engine deployments, not Cloud Run. It also does not accept a container `--image` flag in this manner.
- **Why C is incorrect:** `gcloud run services create` is not a valid Cloud Run deployment command. The correct verb for deploying or updating a Cloud Run service is `gcloud run deploy`.
- **Why D is incorrect:** `--platform=gke` deploys Cloud Run for Anthos on a GKE cluster, which requires infrastructure management and is the opposite of a serverless, no-management-overhead deployment. The question explicitly requires no infrastructure management.

---

**Question 11**
- **Correct Answer:** B
- **Why B is correct:** `kubectl apply -f deployment.yaml` is the idiomatic, declarative way to apply changes to an existing Kubernetes Deployment. It applies the desired state from the YAML file. `kubectl rollout status deployment/my-app` then blocks and watches the rollout, returning success when all replicas have been updated and are available, or reporting an error if the rollout fails.
- **Why A is incorrect:** `kubectl replace -f deployment.yaml` performs an imperative replacement of the resource. It requires the resource to already exist and does not support strategic merge patches. More critically, `replace` is a destructive operation that deletes and recreates the resource, which can cause downtime. `apply` is preferred.
- **Why C is incorrect:** While `kubectl apply` is correct, using `kubectl get pods --watch` to verify rollout success is imprecise. You would have to manually interpret pod statuses to determine if the rollout succeeded, and `--watch` does not exit on completion. `kubectl rollout status` is the purpose-built command for this verification.
- **Why D is incorrect:** `kubectl set image` is a valid imperative command for updating a container image in a deployment, but using it means the `deployment.yaml` file on disk is no longer the source of truth. The question states the YAML exists and should be used (`deployment.yaml`). Additionally, it only updates the image, not any other fields that may have changed in the YAML.

---

**Question 12**
- **Correct Answer:** B
- **Why B is correct:** The Cluster Autoscaler scales up by adding nodes from existing node pools. If pending Pods request a GPU (`nvidia.com/gpu: 1`) but the cluster's node pools are CPU-only (no GPU accelerator configured), the autoscaler cannot add any node that would satisfy the GPU resource request. It will log that no suitable node pool exists and will not scale up. The solution is to create a node pool with the appropriate GPU accelerator type (e.g., `nvidia-tesla-t4`).
- **Why A is incorrect:** The Cluster Autoscaler fully supports GPU workloads. It recognizes extended resource requests like `nvidia.com/gpu` when evaluating pending Pods. Vertical Pod Autoscaler adjusts resource requests for existing Pods and is unrelated to node scaling.
- **Why C is incorrect:** A missing `resources.limits.memory` field does not prevent the Cluster Autoscaler from triggering. The autoscaler is specifically unable to schedule these Pods because of the GPU request, not because of a missing memory limit.
- **Why D is incorrect:** The Cluster Autoscaler does not have a minimum pending Pod count threshold as a configurable or default behavior. It triggers a scale-up evaluation when even a single Pod remains unschedulable due to insufficient node resources.

---

**Question 13**
- **Correct Answer:** D
- **Why D is correct:** Both commands are valid and correct. `gsutil mb -l EU -b on gs://my-data-bucket` creates the bucket in the EU multi-region (`-l EU`) with uniform bucket-level access enabled (`-b on`). `gcloud storage buckets create gs://my-data-bucket --location=EU --uniform-bucket-level-access` achieves the same result using the newer `gcloud storage` command surface. Google Cloud supports both the legacy `gsutil` tool and the newer `gcloud storage` commands.
- **Why A is incorrect (as a standalone option):** Option A is valid on its own, but since the question asks for the correct answer and option D explicitly states both A and C are correct, D is the most complete and accurate answer.
- **Why B is incorrect:** `gsutil mb` does not have a `--uniform-access` flag. The correct flag for enabling uniform bucket-level access in `gsutil mb` is `-b on`.
- **Why C is incorrect (as a standalone option):** Option C is also valid on its own, but D encompasses it. (Note: In an actual exam, only one option would be correct; option D here demonstrates knowledge of both CLI surfaces.)

---

**Question 14**
- **Correct Answer:** C
- **Why C is correct:** For a Cloud SQL instance with Private IP enabled, the private IP is accessible only from VPCs that are peered with the Cloud SQL service producer network (via Service Networking). If both the Cloud SQL project and the batch job's project have their VPCs peered (via VPC Network Peering or by sharing a VPC), the batch job can connect to the private IP of the Cloud SQL instance without any public IP traversal or IP allowlists.
- **Why A is incorrect:** Enabling the public IP and adding IP allowlists explicitly uses public internet traversal, which violates the requirement for private connectivity. Even with SSL, traffic leaves Google's private backbone.
- **Why B is incorrect:** Private Service Connect is a valid option for some services, but for Cloud SQL specifically, the standard private connectivity path is via Private IP and VPC Peering with the Service Networking API. Private Service Connect for Cloud SQL is available but is a more complex setup than Private IP with VPC peering, which is the documented standard approach.
- **Why D is incorrect:** A VPN tunnel between two project VPCs is technically possible but unnecessarily complex, costly, and operationally heavy for a use case within Google Cloud. Private IP with VPC Peering is the simpler, recommended, and lower-latency approach for same-cloud cross-project database connectivity.

---

**Question 15**
- **Correct Answer:** A
- **Why A is correct:** For Cloud Functions 2nd gen, the correct deployment command uses `--gen2` to specify the generation. The maximum timeout for 2nd gen functions is 60 minutes (3600s); 9 minutes = 540 seconds, so `--timeout=540s` is valid. Memory is specified with a binary unit suffix such as `2Gi` (gibibytes). `--trigger-topic=my-topic` correctly sets a Pub/Sub trigger. `--source=.` deploys from the current directory. All flags in option A are syntactically correct for `gcloud functions deploy` (2nd gen).
- **Why B is incorrect:** This command uses the 1st gen syntax (no `--gen2` flag). Cloud Functions 1st gen has a maximum timeout of 9 minutes (540s), but the memory flag `2048MB` should use `2Gi` or `2048M` in the 2nd gen syntax. More importantly, without `--gen2`, this deploys a 1st gen function, which may not meet the memory requirement (1st gen max is 8 GB, but the syntax is different). Also missing `--source=.`.
- **Why C is incorrect:** `--trigger-http` and `--topic=my-topic` cannot be used together, and `--topic` is not the correct flag (it should be `--trigger-topic`). This command mixes an HTTP trigger with an attempt to reference a topic, which is invalid.
- **Why D is incorrect:** `gcloud run deploy` deploys a container image to Cloud Run, not a Cloud Functions function. Cloud Run does not accept `--trigger-topic` as a flag; Pub/Sub integration with Cloud Run requires a Pub/Sub push subscription configured separately.

---

**Question 16**
- **Correct Answer:** B
- **Why B is correct:** `gcloud compute ssh my-vm --zone=us-central1-a --tunnel-through-iap` instructs the `gcloud` CLI to create an IAP TCP tunnel to the VM and then establish the SSH connection through that tunnel. This allows SSH access to VMs without external IP addresses, provided IAP TCP forwarding is enabled for the project and the user has the `roles/iap.tunnelResourceAccessor` role.
- **Why A is incorrect:** `--internal-ip` instructs gcloud to connect using the VM's internal (private) IP address directly from your local machine. This only works if your local machine is on the same network (e.g., via Cloud VPN or Cloud Interconnect). Without such connectivity, the internal IP is not reachable from the internet, and this flag alone will not establish the connection.
- **Why C is incorrect:** `gcloud compute connect` is not a valid `gcloud compute` subcommand. The correct command is `gcloud compute ssh`.
- **Why D is incorrect:** `--no-external-ip` and `--use-iap` are not valid flags for `gcloud compute ssh`. The correct flag for IAP tunneling is `--tunnel-through-iap`.

---

**Question 17**
- **Correct Answer:** B
- **Why B is correct:** Cloud Logging's Logs Explorer uses a query language called the Logging Query Language (LQL). Fields are accessed using dot notation on the `LogEntry` structure. A query of `httpRequest.status=500 AND resource.type="gce_instance"` correctly filters log entries where the HTTP status is 500 and the resource type is a Compute Engine VM instance. String values are quoted; numeric values are not.
- **Why A is incorrect:** `SELECT * FROM logs WHERE ...` is SQL syntax. The Logs Explorer does not use SQL; it uses the Logging Query Language (LQL). This query would return a syntax error.
- **Why C is incorrect:** `filter ... | filter ...` resembles pipe-based query languages like the Monitoring Query Language (MQL) or PromQL. This is not valid LQL syntax for the Logs Explorer.
- **Why D is incorrect:** While `resource.type="gce_instance"` is a valid LQL filter, `severity=ERROR` filters for log entries with `ERROR` severity, which is not the same as `httpRequest.status=500`. HTTP 500 errors can be logged at various severity levels (e.g., `INFO`, `WARNING`, or `ERROR`) depending on how the application logs them. Filtering by `severity=ERROR` would miss HTTP 500s logged at other severity levels.

---

**Question 18**
- **Correct Answer:** C
- **Why C is correct:** Cloud Monitoring supports alerting on metrics with percentile aggregations. The `kubernetes.io/container/request_latencies` metric captures per-request latency for containers running in GKE. You can configure an alerting policy with a `percentile` aligner set to `p99`, a threshold of 2000 ms (2 seconds), and a duration of 5 consecutive minutes, which precisely matches the requirement.
- **Why A is incorrect:** A log-based metric from Cloud Logging can count log entries matching a filter (e.g., containing latency values above a threshold), but this approach depends on application-level logging of latency values and can only count events, not compute a true p99 percentile across all requests. It is not the correct solution for a true p99 latency alert.
- **Why B is incorrect:** Uptime checks verify whether a URL returns a successful HTTP response within a timeout window (typically a few seconds). They cannot measure request latency at the 99th percentile across all requests; they only check binary availability and basic latency from Google's probing locations.
- **Why D is incorrect:** Cloud Profiler is a CPU and memory profiler for running applications. It helps identify performance bottlenecks in code but does not provide alerting capabilities or emit metrics that Cloud Monitoring alerting policies can consume directly.

---

**Question 19**
- **Correct Answer:** A
- **Why A is correct:** `loadbalancing.googleapis.com/https/backend_latencies` measures the round-trip time between the global load balancer and the backend service (your VMs), isolating backend-side latency. `compute.googleapis.com/instance/cpu/utilization` on the VMs helps determine if the backend is CPU-constrained. Together, these two metrics allow you to determine whether the bottleneck is in the load balancer's backend path or within the VMs themselves, without needing to deploy additional tooling first.
- **Why B is incorrect:** Cloud Trace is useful for distributed tracing within an application but requires instrumentation of the application code. VPC Flow Logs capture network-level traffic metadata (source/destination IP, bytes, packets) but do not expose HTTP application latency. Neither is the fastest first step for diagnosing an LB/backend bottleneck.
- **Why C is incorrect:** `loadbalancing.googleapis.com/https/total_latencies` measures end-to-end latency as seen by the load balancer (from client request to final response). While useful, a high `total_latencies` value alone does not indicate where the bottleneck is. Comparing it with `backend_latencies` is necessary to isolate the problem.
- **Why D is incorrect:** Cloud Profiler requires deploying a profiling agent into the application and accumulating data over time. Waiting 24 hours during an active incident is inappropriate; Cloud Monitoring metrics provide real-time visibility without additional instrumentation.

---

**Question 20**
- **Correct Answer:** B
- **Why B is correct:** Creating a custom machine image with all required software pre-installed and the in-memory cache pre-populated eliminates the 8-minute startup time caused by the package installation and cache warm-up in the startup script. New instances boot from the custom image and are ready to serve traffic much faster. This is a well-established GCP best practice for reducing instance startup latency in MIG autoscaling scenarios.
- **Why A is incorrect:** Increasing the autoscaler cooldown period tells the autoscaler how long to wait before initiating another scaling decision after a scale-up event. It does not reduce the time it takes for new instances to become healthy and serve traffic. It would actually delay scaling decisions further.
- **Why C is incorrect:** Setting the MIG update policy to `PROACTIVE` controls how the MIG performs rolling updates when the instance template changes (replacing old instances proactively rather than waiting for them to be recreated). It does not affect the startup time of new instances added by the autoscaler.
- **Why D is incorrect:** Reducing the health check `unhealthyThreshold` makes the load balancer send traffic to an instance after fewer successful health check responses. If the instance is not yet ready (cache not warmed, packages not installed), sending traffic earlier will result in errors, not faster readiness. The underlying startup time problem is not addressed.

---

**Question 21**
- **Correct Answer:** A
- **Why A is correct:** The Logs Router in Cloud Logging allows you to create log sinks that export log entries matching a specified filter to a supported destination, including BigQuery datasets. Creating a BigQuery sink with the filter `logName="projects/my-project/logs/cloudaudit.googleapis.com%2Factivity"` will continuously route all matching Admin Activity audit log entries to the `audit_logs` BigQuery dataset in near real-time.
- **Why B is incorrect:** Using Pub/Sub and Dataflow is a valid approach for complex log processing pipelines, but it is unnecessarily complex and expensive for the stated requirement. The Logs Router directly exports to BigQuery without requiring Pub/Sub or a Dataflow job.
- **Why C is incorrect:** Cloud Monitoring does not have a "metric export" feature that forwards Cloud Audit Logs to BigQuery. Cloud Monitoring can link BigQuery datasets for certain metric data but does not route audit log entries to BigQuery.
- **Why D is incorrect:** There is no "BigQuery log ingestion" toggle in the Cloud Audit Logs settings panel. The Audit Logs settings panel in IAM & Admin controls which types of Data Access logs are enabled; it does not configure BigQuery export. That is done via the Logs Router.

---

**Question 22**
- **Correct Answer:** B
- **Why B is correct:** Creating a dedicated service account and granting it only the specific roles needed on the specific resources (not the whole project) is the best practice for least privilege. `roles/storage.objectViewer` on the specific bucket grants read access to objects in that bucket only. `roles/visionai.viewer` on the project grants the Vision AI read permissions needed. Attaching this service account to the VM means the application uses it automatically via the metadata server, without needing key files.
- **Why A is incorrect:** Assigning roles to the Compute Engine default service account is problematic because the default service account is shared across all VMs in the project that don't have a dedicated service account. This violates least privilege. Additionally, `roles/ml.viewer` is for AI Platform (Vertex AI), not the Vision API; the correct role for Vision API is `roles/visionai.viewer` (or the Vision API doesn't require explicit IAM roles beyond enabling the API for most calls, but the principle in the answer is what's being tested).
- **Why C is incorrect:** `roles/editor` grants write access to almost all GCP services across the entire project. This is a classic violation of least privilege and poses a significant security risk if the VM is compromised.
- **Why D is incorrect:** Storing a service account key file in a startup script is a serious security anti-pattern. Key files can be exposed via the startup script logs (visible in Serial Port output, Cloud Logging) or if the VM is compromised. The recommended approach is to attach a service account to the VM and rely on the metadata server for credentials, eliminating the need for key files entirely.

---

**Question 23**
- **Correct Answer:** C
- **Why C is correct:** The highest-priority action when a service account key is exposed is to immediately invalidate it by deleting the compromised key from the service account (not rotating — creating a new key first and then deleting the old one leaves the compromised key valid during the window). `gcloud iam service-accounts keys delete KEY_ID --iam-account=SA_EMAIL` immediately revokes any credentials from that key. Simultaneously or immediately after, review Cloud Audit Logs to identify any unauthorized use during the exposure window. Then clean up the git history and update legitimate applications.
- **Why A is incorrect:** Rotating the key (creating a new one first, then deleting the old one) is slower than immediately deleting the compromised key. Every second the old key remains active is a window for unauthorized use. The priority must be to revoke the compromised key as the very first action.
- **Why B is incorrect:** Deleting the entire service account is overly disruptive — it breaks all legitimate services that depend on it immediately. The correct action is to delete only the compromised key, not the entire service account.
- **Why D is incorrect:** Service account email addresses cannot be changed after creation. The email is part of the service account's permanent identity. This step is not possible and therefore not a valid remediation action.

---

**Question 24**
- **Correct Answer:** A
- **Why A is correct:** GCP VPCs have an implied deny-all ingress rule with a priority of 65535, which blocks all inbound traffic not explicitly allowed by a higher-priority rule. Creating a single ingress allow rule for `tcp:443` from `0.0.0.0/0` targeting VMs tagged `webserver` is sufficient. The implied deny-all handles blocking all other traffic, so no additional deny rule is needed.
- **Why B is incorrect:** Setting the protocol to `all` instead of `tcp` would allow all protocols (UDP, ICMP, etc.) on port 443, not just TCP. Firewall rules with `protocol: all` apply to all traffic regardless of port specification.
- **Why C is incorrect:** An egress deny rule controls outbound traffic leaving the VMs, not inbound traffic arriving at them. To control which traffic can reach the VMs from the internet, you need ingress rules, not egress rules.
- **Why D is incorrect:** Creating an explicit deny rule for ports other than 443 is redundant. GCP's implied deny-all ingress rule (priority 65535) already denies all traffic not explicitly permitted. Adding an explicit deny rule is unnecessary and adds management overhead, though it would not technically break anything if added at the correct priority.

---

**Question 25**
- **Correct Answer:** C
- **Why C is correct:** Google Cloud's audit log configuration has an inheritance model: Data Access audit log policies configured at the organization level are inherited by all child folders and projects. Crucially, an organization-level Data Access audit log policy for a specific service (like `bigquery.googleapis.com` with `DATA_READ`) cannot be disabled or overridden by project-level settings. This is the correct mechanism to enforce audit logging across projects regardless of project owner actions.
- **Why A is incorrect:** Manually re-enabling audit logs whenever a project owner disables them is reactive, not preventive, and is operationally unsustainable at scale. It also gives the project owner a window of time during which audit logging is disabled.
- **Why B is incorrect:** `constraints/gcp.disableCloudLogging` is not a real, valid Organization Policy constraint in the Google Cloud Organization Policy catalog. This option references a fictional constraint.
- **Why D is incorrect:** IAM Conditions can restrict when a role binding is active based on attributes like request time, resource name, or resource type tags. However, IAM Conditions cannot be used to restrict specific API operations within a role (e.g., block only audit log modification actions from `roles/owner`). IAM Deny policies (as in Question 2) can restrict specific permissions, but the correct answer for enforcing audit log enablement at the organizational level is the audit log inheritance mechanism, not an IAM Condition on the owner binding.

---

*End of Practice Exam 01*

---

> **Study Tip:** For every question you answered incorrectly, review the linked GCP documentation page for that service. Focus especially on CLI syntax by running commands in a free-tier project or using Cloud Shell.