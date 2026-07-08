# Google Cloud Associate Cloud Engineer Practice Exam 01

**File:** `ACE_Practice_Exam_01.md`  
**Question count:** 25  
**Format:** Multiple choice, one correct answer per question  

---

**Question 1**
You are creating a new Google Cloud project for a development team. The team must be able to create VM instances but should not be able to modify project IAM policies or billing settings. Which predefined IAM role should you grant at the project level?

A. `roles/owner`
❌ Error     B. `roles/editor`
    C. `roles/compute.instanceAdmin.v1`
D. `roles/compute.networkAdmin`

**Question 2**
Your company uses an Organization node with separate folders for `Production` and `Development`. A security policy must prevent external IP addresses from being assigned to VM instances in all production projects, including future projects. Where should you apply the organization policy constraint?

A. Apply the policy to each Compute Engine VM instance in production projects.
    B. Apply the policy to the `Production` folder.
C. Apply the policy only to the current production projects.
D. Apply the policy to each VPC network in production projects.

**Question 3**
You have installed the Google Cloud CLI on a new workstation. You need to initialize the CLI, authenticate with your user account, select a default project, and configure a default region and zone interactively. Which command should you run?

A. `gcloud auth login --project PROJECT_ID --zone us-central1-a`
    B. `gcloud config set project PROJECT_ID && gcloud auth activate-service-account`
❌ Error     C. `gcloud init`
D. `gcloud projects create PROJECT_ID --set-as-default`

**Question 4**
A project was created, but a developer cannot create Cloud Run services because the Cloud Run Admin API is not enabled. You need to enable the API for project `app-dev-123` using the CLI. Which command should you run?

    A. `gcloud services enable run.googleapis.com --project=app-dev-123`
B. `gcloud run services enable run.googleapis.com --project=app-dev-123`
C. `gcloud apis enable cloudrun.googleapis.com --project=app-dev-123`
D. `gcloud projects services enable run.googleapis.com app-dev-123`

**Question 5**
A finance team wants to be notified when a project monthly spend is expected to exceed a fixed amount. They do not want to stop workloads automatically. What should you configure?

❌ Error     A. A Cloud Monitoring uptime check on the billing account
    B. A billing budget with email alerts
C. A committed use discount for the project
D. A quota limit for all billable APIs

**Question 6**
You need to deploy a stateless web application that receives unpredictable traffic. The application is packaged as a container image, must scale to zero when idle, and does not require direct Kubernetes management. Which compute option should you choose?

A. Compute Engine unmanaged instance group
B. Google Kubernetes Engine Standard cluster
    C. Cloud Run
D. App Engine flexible environment with minimum instances set to 1

**Question 7**
You need to create a Compute Engine VM named `web-1` in zone `us-central1-a` using machine type `e2-medium`, image family `debian-12`, image project `debian-cloud`, and network tag `web`. Which command should you run?

    A. `gcloud compute instances create web-1 --zone=us-central1-a --machine-type=e2-medium --image-family=debian-12 --image-project=debian-cloud --tags=web`
B. `gcloud compute disks create web-1 --zone=us-central1-a --type=e2-medium --image-family=debian-12 --tags=web`
C. `gcloud app instances create web-1 --zone=us-central1-a --machine-type=e2-medium --image=debian-12 --tags=web`
❌ Error     D. `gcloud compute instances create web-1 --region=us-central1 --machine=e2-medium --image-project=debian-cloud --network-tags=web`

**Question 8**
Your team needs a relational database for a regional application using PostgreSQL. The team wants Google to manage backups, patching, and high availability. The workload does not require global horizontal scaling. Which service should you choose?

    A. Cloud SQL for PostgreSQL
B. Cloud Spanner
C. Bigtable
D. BigQuery

**Question 9**
A data analytics team needs to store event records and run SQL analytics over petabyte-scale datasets. They do not need low-latency transactional updates. Which Google Cloud service should they use?

A. Firestore in Native mode
    B. BigQuery
C. Memorystore for Redis
D. Cloud SQL

**Question 10**
You need to create a custom mode VPC network named `prod-vpc` without automatically created subnets. Which command should you run?

    A. `gcloud compute networks create prod-vpc --subnet-mode=custom`
B. `gcloud compute networks create prod-vpc --subnet-mode=auto`
C. `gcloud compute subnetworks create prod-vpc --mode=custom`
D. `gcloud compute networks create prod-vpc --no-subnets`

**Question 11**
You need to create a subnet named `app-subnet` in network `prod-vpc`, region `us-central1`, with IP range `10.10.0.0/20`. Which command should you run?

    A. `gcloud compute subnetworks create app-subnet --network=prod-vpc --region=us-central1 --range=10.10.0.0/20`
B. `gcloud compute networks subnets create app-subnet --vpc=prod-vpc --zone=us-central1-a --cidr=10.10.0.0/20`
C. `gcloud compute networks create app-subnet --network=prod-vpc --region=us-central1 --range=10.10.0.0/20`
D. `gcloud compute subnetworks create app-subnet --network=prod-vpc --global --range=10.10.0.0/20`

**Question 12**
You are estimating the monthly cost of a proposed architecture before implementation. You need to compare VM machine types, storage classes, and network egress assumptions. Which tool should you use first?

A. Cloud Billing export to BigQuery
    B. Google Cloud Pricing Calculator
C. Cloud Monitoring Metrics Explorer
D. Recommender API

**Question 13**
You need to deploy a container image `us-docker.pkg.dev/my-proj/app/web:v1` to Cloud Run service `web` in region `us-central1`. The service must allow unauthenticated HTTPS requests. Which command should you run?

    A. `gcloud run deploy web --image=us-docker.pkg.dev/my-proj/app/web:v1 --region=us-central1 --allow-unauthenticated`
B. `gcloud compute instances create web --image=us-docker.pkg.dev/my-proj/app/web:v1 --region=us-central1 --allow-http`
C. `kubectl run web --image=us-docker.pkg.dev/my-proj/app/web:v1 --region=us-central1 --allow-unauthenticated`
D. `gcloud functions deploy web --image=us-docker.pkg.dev/my-proj/app/web:v1 --region=us-central1 --trigger-http --allow-unauthenticated`

**Question 14**
You need to create a GKE Autopilot cluster named `app-cluster` in region `us-central1`. Which command should you run?

    A. `gcloud container clusters create-auto app-cluster --region=us-central1`
B. `gcloud container clusters create app-cluster --zone=us-central1-a --enable-autopilot`
❌ Error     C. `kubectl create cluster app-cluster --region=us-central1 --autopilot`
D. `gcloud compute clusters create-auto app-cluster --region=us-central1`

**Question 15**
You have a Kubernetes manifest file named `deployment.yaml`. Your current `kubectl` context points to the correct GKE cluster. Which command should you run to create or update the resources declared in the file?

    A. `kubectl apply -f deployment.yaml`
B. `kubectl create deployment deployment.yaml`
C. `gcloud container deployments apply deployment.yaml`
D. `kubectl set image -f deployment.yaml`

**Question 16**
You need to upload a local file named `report.csv` to Cloud Storage bucket `gs://analytics-raw` using the command line. Which command should you run?

    A. `gsutil cp report.csv gs://analytics-raw/`
B. `gcloud storage buckets upload report.csv gs://analytics-raw/`
C. `bq load report.csv gs://analytics-raw/`
D. `gsutil mv gs://analytics-raw/ report.csv`

**Question 17**
You need to load newline-delimited JSON data from `gs://raw-events/events.json` into BigQuery table `analytics.events`. The schema should be autodetected. Which command should you run?

    A. `bq load --autodetect --source_format=NEWLINE_DELIMITED_JSON analytics.events gs://raw-events/events.json`
B. `bq query --source_format=NEWLINE_DELIMITED_JSON analytics.events gs://raw-events/events.json`
C. `gsutil load --format=json gs://raw-events/events.json analytics.events`
D. `gcloud bigquery tables import analytics.events --source=gs://raw-events/events.json --format=json`

**Question 18**
You need to allow HTTP traffic from the internet to VM instances with the network tag `web` in VPC `prod-vpc`. Which command should you run?

    A. `gcloud compute firewall-rules create allow-http --network=prod-vpc --allow=tcp:80 --source-ranges=0.0.0.0/0 --target-tags=web`
B. `gcloud compute routes create allow-http --network=prod-vpc --destination-range=0.0.0.0/0 --next-hop-gateway=default-internet-gateway`
C. `gcloud compute firewall-rules create allow-http --network=prod-vpc --allow=udp:80 --target-service-accounts=web`
D. `gcloud compute networks update prod-vpc --allow=tcp:80 --source-ranges=0.0.0.0/0 --target-tags=web`

**Question 19**
A managed instance group serves a web application behind an HTTP(S) load balancer. You need the group to add or remove instances based on average CPU utilization, targeting 60%. Which command should you run?

    A. `gcloud compute instance-groups managed set-autoscaling web-mig --zone=us-central1-a --max-num-replicas=10 --target-cpu-utilization=0.6`
B. `gcloud compute instances set-autoscaling web-mig --zone=us-central1-a --max-instances=10 --cpu=60`
C. `gcloud compute instance-groups unmanaged set-autoscaling web-mig --zone=us-central1-a --max-num-replicas=10 --target-cpu-utilization=0.6`
D. `gcloud compute backend-services update web-mig --max-num-replicas=10 --target-cpu-utilization=0.6`

**Question 20**
You need to view the last 50 log entries for a Compute Engine VM named `web-1` from Cloud Logging by using the CLI. Which command should you run?

❌ Error     A. `gcloud logging read 'resource.type="gce_instance" AND resource.labels.instance_id="web-1"' --limit=50`
    B. `gcloud logging read 'resource.type="gce_instance" AND labels."compute.googleapis.com/resource_name"="web-1"' --limit=50`
C. `gcloud compute instances logs read web-1 --limit=50`
D. `gcloud monitoring logs read web-1 --resource=gce_instance --limit=50`

**Question 21**
You have a Cloud Run service with revisions `web-00010` and `web-00011`. You want to gradually release the new revision by sending 10% of traffic to `web-00011` and 90% to `web-00010`. Which command should you run?

    A. `gcloud run services update-traffic web --region=us-central1 --to-revisions=web-00011=10,web-00010=90`
B. `gcloud run deploy web --region=us-central1 --traffic=web-00011=10,web-00010=90`
C. `kubectl rollout traffic web --to-revisions=web-00011=10,web-00010=90`
D. `gcloud compute backend-services update web --traffic-split=web-00011:10,web-00010:90`

**Question 22**
You need to create a lifecycle rule for a Cloud Storage bucket that deletes objects older than 365 days. You have created `lifecycle.json` with the correct rule. Which command applies the lifecycle configuration to bucket `gs://archive-data`?

    A. `gsutil lifecycle set lifecycle.json gs://archive-data`
B. `gsutil retention set lifecycle.json gs://archive-data`
C. `gcloud storage buckets update gs://archive-data --lifecycle-file=lifecycle.json`
D. `gsutil iam ch lifecycle.json gs://archive-data`

**Question 23**
An application running on a Compute Engine VM needs to write objects to a specific Cloud Storage bucket. You want to follow least privilege and avoid storing service account keys on the VM. What should you do?

    A. Attach a service account to the VM and grant that service account `roles/storage.objectCreator` on the bucket.
B. Grant the VM instance `roles/editor` on the project and store a JSON key file on the boot disk.
C. Grant all authenticated users `roles/storage.objectAdmin` on the bucket.
D. Grant your user account `roles/storage.admin` and use `gcloud auth login` on the VM.

**Question 24**
A developer needs to impersonate service account `deploy-sa@app-prod.iam.gserviceaccount.com` to deploy applications, but should not be able to manage or rotate that service account keys. Which IAM role should you grant on the service account?

    A. `roles/iam.serviceAccountTokenCreator`
B. `roles/iam.serviceAccountKeyAdmin`
C. `roles/iam.serviceAccountAdmin`
❌ Error     D. `roles/editor`

**Question 25**
You need to investigate who deleted a firewall rule in a project. You want to use Cloud Audit Logs and filter for the relevant Compute Engine firewall deletion method. Which log filter is most appropriate?

    A. `protoPayload.serviceName="compute.googleapis.com" AND protoPayload.methodName="v1.compute.firewalls.delete"`
B. `resource.type="gce_firewall_rule" AND severity="ERROR"`
C. `protoPayload.serviceName="logging.googleapis.com" AND protoPayload.methodName="DeleteFirewallRule"`
D. `resource.type="gce_instance" AND protoPayload.methodName="v1.compute.instances.delete"`

---

## Answer Key

**Question 1**
* **Correct Answer:** C
* **Why C is correct:** `roles/compute.instanceAdmin.v1` grants permissions to create and manage Compute Engine instances without granting broad project administration, billing, or IAM policy management permissions.
* **Why A is incorrect:** `roles/owner` is overly broad and includes permissions to manage IAM policies and many administrative settings.
* **Why B is incorrect:** `roles/editor` is also too broad because it grants broad modify permissions across many services.
* **Why D is incorrect:** `roles/compute.networkAdmin` is focused on networking resources and does not provide the right primary permissions to create and manage VM instances.

**Question 2**
* **Correct Answer:** B
* **Why B is correct:** Organization policies inherit down the resource hierarchy. Applying the constraint at the `Production` folder enforces it for current and future projects under that folder without affecting the `Development` folder.
* **Why A is incorrect:** Organization policy constraints are not applied directly to individual VM instances for this inheritance scenario.
* **Why C is incorrect:** Applying the policy only to current projects would not automatically cover future production projects.
* **Why D is incorrect:** VPC networks are resources within projects and are not the correct hierarchy level for enforcing an inherited organization policy across projects.

**Question 3**
* **Correct Answer:** C
* **Why C is correct:** `gcloud init` starts an interactive workflow to authenticate, choose or configure a project, and set default configuration properties such as compute region and zone.
* **Why A is incorrect:** `gcloud auth login` authenticates a user but does not perform the complete initialization workflow or set the zone with the flags shown.
* **Why B is incorrect:** This sets a project and activates a service account, but it does not interactively initialize a user-based CLI configuration.
* **Why D is incorrect:** `gcloud projects create` creates a project; it does not initialize the local CLI configuration.

**Question 4**
* **Correct Answer:** A
* **Why A is correct:** Cloud Run uses the service name `run.googleapis.com`, and `gcloud services enable` enables a Google Cloud API for the specified project.
* **Why B is incorrect:** `gcloud run services` manages Cloud Run services, not API enablement.
* **Why C is incorrect:** `cloudrun.googleapis.com` is not the correct service name for the Cloud Run Admin API; the correct API service is `run.googleapis.com`.
* **Why D is incorrect:** The syntax is invalid for enabling services with `gcloud`.

**Question 5**
* **Correct Answer:** B
* **Why B is correct:** Billing budgets with alerts notify stakeholders when actual or forecasted costs reach configured thresholds, without automatically stopping workloads.
* **Why A is incorrect:** An uptime check monitors service availability, not billing thresholds.
* **Why C is incorrect:** Committed use discounts can reduce costs for eligible resources but do not provide spend alerts.
* **Why D is incorrect:** Quotas can limit resource usage, but they are not the correct tool for forecasted budget notifications and may disrupt workloads.

**Question 6**
* **Correct Answer:** C
* **Why C is correct:** Cloud Run is designed for stateless containerized applications, supports request-based autoscaling, and can scale to zero when idle without requiring Kubernetes cluster administration.
* **Why A is incorrect:** An unmanaged instance group does not provide Cloud Run managed scale-to-zero behavior.
* **Why B is incorrect:** GKE Standard is appropriate when Kubernetes control is needed, but it adds cluster management overhead and does not inherently scale the application to zero like Cloud Run.
* **Why D is incorrect:** App Engine flexible with minimum instances set to 1 would not scale to zero.

**Question 7**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute instances create` is the correct command group for creating a VM, and the flags correctly specify zone, machine type, image family, image project, and network tag.
* **Why B is incorrect:** `gcloud compute disks create` creates disks, not VM instances.
* **Why C is incorrect:** `gcloud app instances` does not create Compute Engine VMs.
* **Why D is incorrect:** Compute Engine VM creation requires a zone for zonal instances; `--machine` and `--network-tags` are not the correct flags in this context.

**Question 8**
* **Correct Answer:** A
* **Why A is correct:** Cloud SQL for PostgreSQL is the managed relational database choice for regional PostgreSQL workloads where Google manages backups, patching, and high availability.
* **Why B is incorrect:** Cloud Spanner is designed for horizontally scalable relational workloads, including global scale, which is not required here.
* **Why C is incorrect:** Bigtable is a wide-column NoSQL database and is not a managed PostgreSQL relational database.
* **Why D is incorrect:** BigQuery is an analytics warehouse, not an OLTP PostgreSQL database.

**Question 9**
* **Correct Answer:** B
* **Why B is correct:** BigQuery is the appropriate serverless data warehouse for SQL analytics over very large datasets.
* **Why A is incorrect:** Firestore is a NoSQL document database for application data, not the best fit for petabyte-scale SQL analytics.
* **Why C is incorrect:** Memorystore is an in-memory cache, not an analytics warehouse.
* **Why D is incorrect:** Cloud SQL supports relational transactional workloads but is not intended for petabyte-scale analytical querying.

**Question 10**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute networks create prod-vpc --subnet-mode=custom` creates a custom mode VPC without automatically created subnets.
* **Why B is incorrect:** `--subnet-mode=auto` creates automatically managed subnets in each region.
* **Why C is incorrect:** `gcloud compute subnetworks create` creates a subnet, not the VPC network.
* **Why D is incorrect:** `--no-subnets` is not the correct flag for creating a custom mode VPC network.

**Question 11**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute subnetworks create` with `--network`, `--region`, and `--range` is the correct syntax to create a regional subnet in a VPC.
* **Why B is incorrect:** The command group and flags are not valid for Google Cloud CLI subnet creation.
* **Why C is incorrect:** `gcloud compute networks create` creates a VPC network, not a subnet.
* **Why D is incorrect:** Subnets are regional resources, not global resources.

**Question 12**
* **Correct Answer:** B
* **Why B is correct:** The Google Cloud Pricing Calculator is intended for estimating costs before deployment based on selected services, resource sizes, and usage assumptions.
* **Why A is incorrect:** Billing export to BigQuery analyzes actual billing data after costs are incurred.
* **Why C is incorrect:** Metrics Explorer is used for operational metrics, not pre-deployment cost estimates.
* **Why D is incorrect:** Recommender provides optimization recommendations for existing resources, not initial architecture cost estimates.

**Question 13**
* **Correct Answer:** A
* **Why A is correct:** `gcloud run deploy` deploys a container image to Cloud Run, and `--allow-unauthenticated` permits public HTTPS access.
* **Why B is incorrect:** Compute Engine instance creation does not deploy a Cloud Run service from a container image.
* **Why C is incorrect:** `kubectl run` deploys to Kubernetes and does not accept the Cloud Run region or unauthenticated flags shown.
* **Why D is incorrect:** Cloud Functions is a different service and `gcloud functions deploy` is not the correct command for deploying this Cloud Run service.

**Question 14**
* **Correct Answer:** A
* **Why A is correct:** `gcloud container clusters create-auto` is the command used to create a GKE Autopilot cluster, and `--region` creates a regional cluster.
* **Why B is incorrect:** `--enable-autopilot` is not the correct standard command form for creating an Autopilot cluster.
* **Why C is incorrect:** `kubectl` manages Kubernetes resources in an existing cluster; it does not create GKE clusters.
* **Why D is incorrect:** `gcloud compute clusters` is not the correct command group for GKE clusters.

**Question 15**
* **Correct Answer:** A
* **Why A is correct:** `kubectl apply -f deployment.yaml` creates or updates Kubernetes resources declared in a manifest file.
* **Why B is incorrect:** `kubectl create deployment` creates a deployment imperatively and does not apply a full manifest file as shown.
* **Why C is incorrect:** `gcloud container deployments apply` is not the correct command to apply Kubernetes manifests.
* **Why D is incorrect:** `kubectl set image` updates container images on existing resources; it does not create or update all resources in a manifest.

**Question 16**
* **Correct Answer:** A
* **Why A is correct:** `gsutil cp` copies a local file to a Cloud Storage bucket path.
* **Why B is incorrect:** The `gcloud storage buckets` command group manages buckets; it is not the shown syntax for uploading an object.
* **Why C is incorrect:** `bq load` loads data into BigQuery, not into a Cloud Storage bucket.
* **Why D is incorrect:** The command reverses the intended direction and uses `mv`, which moves rather than copies.

**Question 17**
* **Correct Answer:** A
* **Why A is correct:** `bq load --autodetect --source_format=NEWLINE_DELIMITED_JSON dataset.table gs://...` loads newline-delimited JSON from Cloud Storage into BigQuery and autodetects the schema.
* **Why B is incorrect:** `bq query` runs SQL queries; it does not load data from Cloud Storage into a table.
* **Why C is incorrect:** `gsutil` manages Cloud Storage objects and does not load data into BigQuery tables.
* **Why D is incorrect:** The `gcloud bigquery tables import` command shown is not the standard CLI command for loading data into BigQuery.

**Question 18**
* **Correct Answer:** A
* **Why A is correct:** This creates an ingress firewall rule allowing TCP port 80 from the internet to instances with the target network tag `web` in the specified VPC.
* **Why B is incorrect:** A route does not create a firewall allowance for inbound HTTP traffic.
* **Why C is incorrect:** HTTP uses TCP port 80, not UDP port 80, and the option incorrectly uses a service account value as if it were a tag.
* **Why D is incorrect:** `gcloud compute networks update` does not create firewall rules with these flags.

**Question 19**
* **Correct Answer:** A
* **Why A is correct:** `gcloud compute instance-groups managed set-autoscaling` configures autoscaling for a managed instance group, and `--target-cpu-utilization=0.6` sets the CPU target to 60%.
* **Why B is incorrect:** `gcloud compute instances set-autoscaling` is not the correct command group for MIG autoscaling.
* **Why C is incorrect:** Autoscaling is configured for managed instance groups, not unmanaged instance groups.
* **Why D is incorrect:** Backend services are load balancing components and do not directly configure MIG autoscaling with these flags.

**Question 20**
* **Correct Answer:** B
* **Why B is correct:** Cloud Logging can filter Compute Engine logs by `resource.type="gce_instance"` and the `compute.googleapis.com/resource_name` label to match the VM name, with `--limit=50` limiting returned entries.
* **Why A is incorrect:** `resource.labels.instance_id` contains a numeric instance ID, not the VM name `web-1`.
* **Why C is incorrect:** `gcloud compute instances logs read` is not the standard command for querying Cloud Logging entries.
* **Why D is incorrect:** `gcloud monitoring logs read` is not the correct command group for Cloud Logging log reads.

**Question 21**
* **Correct Answer:** A
* **Why A is correct:** `gcloud run services update-traffic` changes Cloud Run traffic allocation, and `--to-revisions` sets explicit percentages for named revisions.
* **Why B is incorrect:** `gcloud run deploy` can deploy a new revision, but the shown `--traffic` syntax is not the correct command for updating existing revision traffic splits.
* **Why C is incorrect:** `kubectl rollout` does not manage Cloud Run revision traffic in fully managed Cloud Run.
* **Why D is incorrect:** Compute Engine backend services do not configure Cloud Run revision traffic splitting.

**Question 22**
* **Correct Answer:** A
* **Why A is correct:** `gsutil lifecycle set lifecycle.json gs://archive-data` applies the lifecycle configuration file to the Cloud Storage bucket.
* **Why B is incorrect:** Retention policies are different from lifecycle management rules.
* **Why C is incorrect:** The shown `gcloud storage buckets update` lifecycle flag is not the standard command form tested here; `gsutil lifecycle set` is the correct command.
* **Why D is incorrect:** `gsutil iam ch` modifies IAM policies, not object lifecycle rules.

**Question 23**
* **Correct Answer:** A
* **Why A is correct:** Attaching a service account to the VM lets the application obtain credentials from the metadata server without stored keys. Granting `roles/storage.objectCreator` on the bucket follows least privilege for writing new objects.
* **Why B is incorrect:** `roles/editor` is overly broad, and storing service account keys on a VM increases credential-management risk.
* **Why C is incorrect:** Granting all authenticated users object administration access is not least privilege and exposes the bucket broadly.
* **Why D is incorrect:** Using a user credential on a VM is not appropriate for an application workload and grants broader administrative access than needed.

**Question 24**
* **Correct Answer:** A
* **Why A is correct:** `roles/iam.serviceAccountTokenCreator` allows principals to impersonate a service account and create short-lived credentials without granting service account administration or key management permissions.
* **Why B is incorrect:** `roles/iam.serviceAccountKeyAdmin` allows key management, which the prompt explicitly says the developer should not be able to do.
* **Why C is incorrect:** `roles/iam.serviceAccountAdmin` is broader than needed and can manage service accounts.
* **Why D is incorrect:** `roles/editor` is a broad project role and is not appropriate for least-privilege service account impersonation.

**Question 25**
* **Correct Answer:** A
* **Why A is correct:** Admin Activity audit logs for Compute Engine firewall deletion include the Compute Engine service name and a firewall delete method name, making this the most targeted filter.
* **Why B is incorrect:** Filtering only by resource type and severity is not specific enough and firewall deletion audit entries are not necessarily severity `ERROR`.
* **Why C is incorrect:** Firewall rule deletion is a Compute Engine Admin Activity event, not a Cloud Logging API event.
* **Why D is incorrect:** This filter searches for VM instance deletion, not firewall rule deletion.
