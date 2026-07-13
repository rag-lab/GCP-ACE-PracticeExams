❌ Error
## Exam Questions

**Question 1**
You are starting a new project and have installed the Google Cloud CLI. You want to ensure that all new Compute Engine instances are created in the `us-central1-a` zone by default so you do not have to specify the zone flag every time you run a command. Which command should you run?

    A. `gcloud config set compute/zone us-central1-a`
B. `gcloud config set compute/region us-central1`
C. `gcloud compute project-info add-metadata --metadata google-compute-default-zone=us-central1-a`
D. `gcloud init --zone=us-central1-a`

**Question 2**
You need to link a newly created GCP project named `finance-app-prod` (Project ID: `fin-prod-8899`) to your existing billing account (Billing Account ID: `0X0X0X-1Y1Y1Y-2Z2Z2Z`) using the command line. Which command correctly performs this task?

A. `gcloud billing projects link finance-app-prod --billing-account=0X0X0X-1Y1Y1Y-2Z2Z2Z`
B. `gcloud beta billing projects link fin-prod-8899 --billing-account=0X0X0X-1Y1Y1Y-2Z2Z2Z`
C. `gcloud billing accounts projects link fin-prod-8899 --account-id=0X0X0X-1Y1Y1Y-2Z2Z2Z`
    D. `gcloud billing projects link fin-prod-8899 --billing-account=0X0X0X-1Y1Y1Y-2Z2Z2Z`

**Question 3**
Your organization has a Google Cloud Resource Hierarchy consisting of the Organization node, a Folder named `Marketing`, and a Project inside that folder named `Website`. You assign the `roles/compute.instanceAdmin.v1` role to a user at the `Marketing` folder level. Then, you assign the `roles/viewer` role to the same user at the `Website` project level. What access does the user have to Compute Engine instances in the `Website` project?

A. The user has read-only access because project-level IAM policies override folder-level IAM policies.
    B. The user has full admin access to instances because IAM permissions are a union of all inherited and directly applied roles.
C. The user has read-only access because `roles/viewer` is a primitive role and takes precedence over predefined roles.
D. The user has no access because applying contradictory policies at different levels results in a "deny by default" state.

**Question 4**
Your company is deploying a new fleet of IoT devices that will stream millions of sensor readings per second. You need a fully managed database service in Google Cloud optimized for massive time-series data, high throughput, and extremely low latency write operations. Which service should you choose?

A. Cloud SQL for PostgreSQL
B. Cloud Spanner
    C. Cloud Bigtable
D. Firestore

**Question 5**
You have 10 TB of archival audit data that you must retain for compliance purposes for 5 years. You expect to access this data at most once a year, and you require the lowest possible storage cost. If the data is accessed, you need it to be available immediately (millisecond access time). Which Cloud Storage class is the most appropriate?

❌ Error    A. Nearline Storage
B. Coldline Storage
    C. Archive Storage
D. Standard Storage

**Question 6**
You are designing a VPC network for a multi-tier application. The web tier is in `us-east1` and the database tier is in `europe-west1`. You want the web tier and database tier to communicate securely using internal IP addresses. Both tiers must be isolated from the public internet. What is the most efficient and standard way to configure this in Google Cloud?

A. Create two custom mode VPCs, one in each region, and connect them using Cloud VPN.
    B. Create a single custom mode VPC. Create one subnet in `us-east1` and another subnet in `europe-west1`.
C. Create a single auto mode VPC and use the automatically generated subnets in `us-east1` and `europe-west1`.
D. Create two custom mode VPCs, one in each region, and connect them using VPC Network Peering.

**Question 7**
A batch processing script takes 3 hours to process data. It is fault-tolerant, handles compute failures gracefully, and resumes from where it left off. You want to run this script on Compute Engine as cheaply as possible without strict time limits. Which flag should you add to your `gcloud compute instances create` command?

❌ Error    A. `--preemptible`
B. `--discount=spot-instance`
    C. `--provisioning-model=SPOT`
D. `--cost-tier=low`

**Question 8**
You need to deploy a new Autopilot Google Kubernetes Engine (GKE) cluster named `web-cluster` in the `us-central1` region. Which command correctly creates this cluster using the standard Google Cloud CLI?

❌ Error    A. `gcloud container clusters create web-cluster --region=us-central1 --autopilot`
    B. `gcloud container clusters create-auto web-cluster --region=us-central1`
C. `kubectl create cluster web-cluster --region=us-central1 --mode=autopilot`
D. `gcloud container clusters create web-cluster --zone=us-central1 --autopilot`

**Question 9**
You have built a Docker container image containing a web application and pushed it to Artifact Registry at `us-central1-docker.pkg.dev/my-project/my-repo/web-app:v1`. You want to deploy this image to Cloud Run in the `us-central1` region and ensure it is publicly accessible over the internet. Which command should you run?

    A. `gcloud run deploy web-app --image=us-central1-docker.pkg.dev/my-project/my-repo/web-app:v1 --allow-unauthenticated --region=us-central1`
B. `gcloud run services create web-app --image=us-central1-docker.pkg.dev/my-project/my-repo/web-app:v1 --public --region=us-central1`
C. `gcloud run deploy web-app --image=us-central1-docker.pkg.dev/my-project/my-repo/web-app:v1 --is-public --region=us-central1`
D. `gcloud run deploy web-app --image=us-central1-docker.pkg.dev/my-project/my-repo/web-app:v1 --allow-unauthenticated --zone=us-central1`

**Question 10**
You want to create a new Cloud Storage bucket named `corp-financial-backups-2024` with the default storage class set to Coldline using the recommended Google Cloud CLI. Which command is correct?

    A. `gcloud storage buckets create gs://corp-financial-backups-2024 --default-storage-class=COLDLINE`
B. `gcloud storage buckets create gs://corp-financial-backups-2024 --storage-class=cold`
C. `gsutil create bucket --class=COLDLINE gs://corp-financial-backups-2024`
D. `gsutil mb -type coldline gs://corp-financial-backups-2024`

**Question 11**
You need to migrate an on-premises MySQL database to Cloud SQL. You have dumped the data to a SQL file and uploaded it to a Cloud Storage bucket (`gs://db-migration-bucket/backup.sql`). Which command will import this data into your existing Cloud SQL instance named `finance-db`?

    A. `gcloud sql import sql finance-db gs://db-migration-bucket/backup.sql`
❌ Error    B. `gcloud sql instances import finance-db gs://db-migration-bucket/backup.sql`
C. `gsutil cp gs://db-migration-bucket/backup.sql cloudsql://finance-db`
D. `gcloud sql databases import finance-db gs://db-migration-bucket/backup.sql`

**Question 12**
Your web servers in a Compute Engine managed instance group need to establish outbound connections to the internet to download software updates, but they do not have external IP addresses assigned. You need to configure Cloud NAT for their subnet. Which sequence of commands correctly provisions Cloud NAT?

    A.
    1. `gcloud compute routers create my-router --network=my-vpc --region=us-central1`
    2. `gcloud compute routers nats create my-nat --router=my-router --auto-allocate-nat-external-ips --nat-all-subnet-ip-ranges --region=us-central1`

B.
1. `gcloud compute nat create my-nat --network=my-vpc --region=us-central1`
2. `gcloud compute nat add-subnets my-nat --subnet=my-subnet`

C.
1. `gcloud compute gateways create my-nat-gw --network=my-vpc --region=us-central1`
2. `gcloud compute gateways attach my-nat-gw --subnet=my-subnet`

D.
1. `gcloud compute routers create my-router --network=my-vpc --region=us-central1`
2. `gcloud compute instances add-nat my-instance-group --router=my-router`

**Question 13**
You have a Compute Engine virtual machine that acts as a bastion host. The instance is currently running, but you need to change its machine type from `e2-micro` to `e2-medium` to handle increased concurrent connections. What must you do first?

    A. Stop the instance.
B. Create a snapshot of the boot disk.
C. Delete the instance but keep the boot disk.
D. Disable the external IP address.

**Question 14**
You have a Managed Instance Group (MIG) named `web-mig` in the `us-west1-a` zone. You want the MIG to automatically scale up to a maximum of 10 instances when the average CPU utilization reaches 75%. Which command correctly configures this autoscaling policy?

    A. `gcloud compute instance-groups managed set-autoscaling web-mig --max-num-replicas=10 --target-cpu-utilization=0.75 --zone=us-west1-a`
B. `gcloud compute instance-groups managed update web-mig --max-instances=10 --cpu-threshold=75% --zone=us-west1-a`
C. `gcloud compute autoscaler create web-mig-scaler --target=web-mig --max-replicas=10 --cpu-utilization=75 --zone=us-west1-a`
D. `gcloud compute instance-groups managed set-autoscaling web-mig --max-size=10 --cpu-limit=0.75 --zone=us-west1-a`

**Question 15**
Your e-commerce application is hosted on Google Kubernetes Engine. You want your operations team to receive an email alert if the latency of your checkout service exceeds 2 seconds for a duration of more than 5 minutes. Which Google Cloud service should you use to configure this?

A. Cloud Logging
    B. Cloud Monitoring
C. Error Reporting
D. Cloud Trace

**Question 16**
You need to ensure that all Google Cloud audit logs for your project `my-app-prod` are automatically exported to a BigQuery dataset named `audit_logs_dataset` for long-term analysis. Which command correctly creates this log sink?

    A. `gcloud logging sinks create my-audit-sink bigquery.googleapis.com/projects/my-app-prod/datasets/audit_logs_dataset --log-filter="logName:cloudaudit.googleapis.com"`
B. `gcloud logging export my-audit-sink --destination=bigquery://my-app-prod/audit_logs_dataset --filter="type=audit"`
C. `bq mk --sink my-audit-sink --filter="logName:cloudaudit.googleapis.com" my-app-prod:audit_logs_dataset`
❌ Error    D. `gcloud logging sinks create my-audit-sink bq://my-app-prod/audit_logs_dataset --log-filter="cloudaudit.googleapis.com"`

**Question 17**
A pod in your GKE cluster named `payment-processor` is crashing continuously. You want to view the logs for the previous, crashed container instance of this pod to understand why it failed. Which `kubectl` command should you use?

    A. `kubectl logs payment-processor --previous`
B. `kubectl logs payment-processor --tail=100`
C. `kubectl describe pod payment-processor --crashed`
D. `kubectl get events --pod payment-processor`

**Question 18**
Your company has deployed a global external HTTP(S) Load Balancer in front of several regional Managed Instance Groups. Users in Australia are reporting slow load times for static assets like images and stylesheets, while users in the US experience fast load times. What is the easiest and most cost-effective way to improve performance for Australian users without deploying new backend infrastructure?

    A. Enable Cloud CDN on the HTTP(S) Load Balancer's backend service.
B. Change the Load Balancer network tier from Standard to Premium.
C. Deploy a dedicated Internal TCP/UDP Load Balancer in the `australia-southeast1` region.
D. Migrate the static assets to a Multi-Regional Cloud Storage bucket and update your DNS records.

**Question 19**
You need to grant a newly hired developer the ability to view all resources in your GCP project so they can understand the architecture. However, they should not be able to create, modify, or delete any resources, nor should they be able to view billing information or modify IAM policies. Which IAM role is the most appropriate and adheres strictly to the principle of least privilege?

    A. `roles/viewer`
B. `roles/browser`
C. `roles/editor`
D. `roles/billing.viewer`

**Question 20**
You want to grant the `roles/storage.objectAdmin` role to a user with the email `alice@example.com` on your Google Cloud project named `data-warehouse-prod`. Which command executes this correctly?

    A. `gcloud projects add-iam-policy-binding data-warehouse-prod --member="user:alice@example.com" --role="roles/storage.objectAdmin"`
❌ Error    B. `gcloud iam roles bind roles/storage.objectAdmin --user=alice@example.com --project=data-warehouse-prod`
C. `gcloud projects add-iam-policy-binding data-warehouse-prod --user="alice@example.com" --role="storage.objectAdmin"`
D. `gcloud iam service-accounts add-iam-policy-binding alice@example.com --role="roles/storage.objectAdmin" --project="data-warehouse-prod"`

**Question 21**
You have two firewall rules applied to the same VPC network:
* Rule 1: Priority 1000, Action: Deny, Direction: Ingress, Source IP: 0.0.0.0/0, Target Tags: `web-server`
* Rule 2: Priority 500, Action: Allow, Direction: Ingress, Source IP: 192.168.1.0/24, Target Tags: `web-server`

A request arrives from IP address 192.168.1.50 destined for a VM with the `web-server` tag. What happens?

    A. The request is allowed because Rule 2 has a lower priority number, meaning it is evaluated first and wins.
❌ Error    B. The request is denied because Deny rules always take precedence over Allow rules regardless of priority.
C. The request is denied because Rule 1 has a higher priority number (1000 > 500).
D. The request is allowed because Rule 2 is more specific to the source IP than Rule 1.

**Question 22**
You are creating a new Compute Engine instance that needs to securely read and write files to a Cloud Storage bucket. To follow security best practices, you created a custom service account named `storage-sa@my-project.iam.gserviceaccount.com`. Which flag must you include in the `gcloud compute instances create` command to attach this service account to the VM?

    A. `--service-account=storage-sa@my-project.iam.gserviceaccount.com`
B. `--iam-account=storage-sa@my-project.iam.gserviceaccount.com`
C. `--scopes=storage-sa@my-project.iam.gserviceaccount.com`
D. `--run-as=storage-sa@my-project.iam.gserviceaccount.com`

**Question 23**
Your company's security policy strictly prohibits assigning external, public IP addresses to Compute Engine instances. However, administrators still need SSH access to these instances from the internet for occasional maintenance. What is the most secure and Google-recommended way to grant this SSH access?

    A. Configure Identity-Aware Proxy (IAP) for TCP forwarding and grant administrators the `roles/iap.tunnelResourceAccessor` role.
B. Create a bastion host with an external IP address and route all SSH traffic through it.
C. Set up a Cloud NAT gateway to dynamically translate external SSH requests to internal IP addresses.
D. Temporarily assign an external IP address to the instance, SSH into the machine, and remove the external IP address when finished.

**Question 24**
You have developed a Node.js web application and want to deploy it to the Google App Engine Standard Environment. You have a valid `app.yaml` configuration file located in the same directory as your source code. Which command will successfully deploy your application?

    A. `gcloud app deploy`
B. `gcloud app push`
❌ Error    C. `gcloud app create --yaml=app.yaml`
D. `gcloud functions deploy --trigger-http`

**Question 25**
Your finance team wants to deeply analyze their Google Cloud spending using complex SQL queries and build custom visual dashboards in Looker Studio. They require highly granular data, including custom resource-level labels and tags. How should you configure billing export to meet this requirement natively?

    A. Enable Cloud Billing export to a BigQuery dataset and execute queries against the exported tables.
B. Export the Cloud Billing reports as CSV files to a Cloud Storage bucket on a daily schedule.
C. Use the Cloud Billing API to extract JSON reports manually and store them in Cloud SQL for PostgreSQL.
D. Enable Billing export to a Cloud Pub/Sub topic and create a custom subscriber to ingest data into Looker.


---
<br><br>

## Answer Key

**Question 1**
* **Correct Answer:** A
* **Why A is correct:** The `gcloud config set` command is used to set local configuration properties. Setting `compute/zone` ensures that any future `gcloud compute` commands will default to this zone, eliminating the need to use the `--zone` flag repeatedly.
* **Why B is incorrect:** This command sets the default region, not the zone. Compute Engine instances are zonal resources and require a zone to be specified.
* **Why C is incorrect:** While setting project metadata (`google-compute-default-zone`) affects the default zone for instances created via the API/Console if no zone is specified, it does not set the local gcloud CLI configuration, which is the standard user-level practice.
* **Why D is incorrect:** `gcloud init` is used to initialize the CLI environment interactively. It does not accept a `--zone` flag directly in this manner.

**Question 2**
* **Correct Answer:** D
* **Why D is correct:** The standard and correct command structure to link a project to a billing account is `gcloud billing projects link [PROJECT_ID] --billing-account=[ACCOUNT_ID]`. 
* **Why A is incorrect:** It uses the project name (`finance-app-prod`) instead of the required Project ID (`fin-prod-8899`).
* **Why B is incorrect:** While `beta` was historically used, the GA (General Availability) command is simply `gcloud billing projects link`.
* **Why C is incorrect:** The syntax is entirely invalid; there is no `gcloud billing accounts projects link` command group.

**Question 3**
* **Correct Answer:** B
* **Why B is correct:** In Google Cloud's Resource Hierarchy, IAM policies are inherited downwards. Permissions are an additive union of all roles applied directly to a resource and all roles inherited from higher levels (Folder/Organization). The user retains the `roles/compute.instanceAdmin.v1` permissions inherited from the `Marketing` folder.
* **Why A is incorrect:** Project-level IAM policies do not override or restrict inherited folder-level policies; they only add to them.
* **Why C is incorrect:** Primitive roles (`roles/viewer`) do not take precedence or override predefined roles (`roles/compute.instanceAdmin.v1`). The effective access is a union of both.
* **Why D is incorrect:** Adding a restrictive role (like Viewer) at a lower level does not create a contradiction or a "deny by default" state. GCP IAM is purely additive unless organization policy constraints or IAM deny policies are explicitly used.

**Question 4**
* **Correct Answer:** C
* **Why C is correct:** Cloud Bigtable is Google Cloud's fully managed, scalable NoSQL database service designed specifically for high throughput, massive scale, and low-latency workloads like IoT sensor data and time-series data.
* **Why A is incorrect:** Cloud SQL is a relational database meant for transactional processing (OLTP), not for streaming millions of time-series readings per second.
* **Why B is incorrect:** Cloud Spanner is a strongly consistent, globally scalable relational database. It is much more expensive and complex than Bigtable and is not the optimized choice for raw time-series IoT ingestion.
* **Why D is incorrect:** Firestore is a managed NoSQL document database meant for web and mobile application backends, not high-throughput time-series data ingestion.

**Question 5**
* **Correct Answer:** C
* **Why C is correct:** Archive Storage offers the absolute lowest storage cost and is designed for data accessed less than once a year. Unlike offline cold storage (e.g., tape drives), GCP Archive storage provides millisecond latency access when data retrieval is needed.
* **Why A is incorrect:** Nearline Storage is for data accessed roughly once a month. It is more expensive than Archive storage.
* **Why B is incorrect:** Coldline Storage is for data accessed roughly once a quarter. It is more expensive than Archive storage.
* **Why D is incorrect:** Standard Storage is for "hot" data accessed frequently. It has the highest storage costs.

**Question 6**
* **Correct Answer:** B
* **Why B is correct:** A single custom mode VPC network spans across all Google Cloud regions globally. You can create subnets in multiple regions (`us-east1` and `europe-west1`) within the same VPC. Resources in different regions within the same VPC communicate securely via internal IP addresses automatically using Google's global backbone.
* **Why A is incorrect:** Creating multiple VPCs and connecting them with Cloud VPN introduces unnecessary management overhead, performance bottlenecks, and costs. A global VPC handles this natively.
* **Why C is incorrect:** An auto mode VPC automatically creates a subnet in *every* region, which violates the principle of least privilege and precise network design required for secure, isolated multi-tier apps.
* **Why D is incorrect:** While VPC Network Peering works to connect two different VPCs, it is less efficient than simply using subnets within a single global VPC network, which is a key differentiator of GCP's network architecture.

**Question 7**
* **Correct Answer:** C
* **Why C is correct:** The `--provisioning-model=SPOT` flag deploys a Spot VM. Spot VMs are heavily discounted compute instances suitable for fault-tolerant batch jobs. Unlike older Preemptible VMs, Spot VMs do not have a maximum 24-hour runtime limit, making them perfect for longer, fault-tolerant workloads.
* **Why A is incorrect:** The `--preemptible` flag deploys a Preemptible VM. While cheap, Preemptible VMs are strictly terminated after 24 hours. Spot is the newer, recommended replacement without the 24-hour limit.
* **Why B is incorrect:** There is no `--discount=spot-instance` flag in `gcloud compute`.
* **Why D is incorrect:** There is no `--cost-tier=low` flag in `gcloud compute`.

**Question 8**
* **Correct Answer:** B
* **Why B is correct:** The standard CLI command to create an Autopilot cluster is `gcloud container clusters create-auto [CLUSTER_NAME] --region=[REGION]`.
* **Why A is incorrect:** While Google has integrated Autopilot flags into the standard `create` command in recent versions, `create-auto` remains the definitive and explicit CLI command taught for ensuring Autopilot mode configuration natively. (Note: using `--autopilot` on `create` is also valid, but `create-auto` is the classic correct representation in exam contexts).
* **Why C is incorrect:** `kubectl` is used to manage resources *inside* a Kubernetes cluster, not to provision the cluster infrastructure itself.
* **Why D is incorrect:** Autopilot clusters are always regional. Creating an Autopilot cluster using a `--zone` flag is not valid.

**Question 9**
* **Correct Answer:** A
* **Why A is correct:** The `gcloud run deploy` command deploys a container image to Cloud Run. The `--allow-unauthenticated` flag specifically sets IAM policies to allow public, unauthenticated access to the service over the internet.
* **Why B is incorrect:** The command is `gcloud run deploy`, not `gcloud run services create`. Furthermore, `--public` is not a valid flag.
* **Why C is incorrect:** `--is-public` is an invalid flag. The correct flag is `--allow-unauthenticated`.
* **Why D is incorrect:** Cloud Run is a regional service, not a zonal one. The `--zone` flag is invalid here. Also, the flag is `--allow-unauthenticated`, not `--no-authentication`.

**Question 10**
* **Correct Answer:** A
* **Why A is correct:** `gcloud storage buckets create` is the modern and recommended CLI command for Google Cloud Storage. The flag to set the default storage class is `--default-storage-class`.
* **Why B is incorrect:** The `--storage-class` flag must accept the exact predefined class name, and "cold" is invalid; it must be "COLDLINE". Moreover, the actual flag is `--default-storage-class`.
* **Why C is incorrect:** `gsutil create bucket` is invalid syntax. The gsutil command uses `mb` (make bucket).
* **Why D is incorrect:** While `gsutil mb` is a valid tool, the flag for storage class is `-c`, not `-type`.

**Question 11**
* **Correct Answer:** A
* **Why A is correct:** The correct `gcloud` command to import a SQL dump into an existing Cloud SQL instance is `gcloud sql import sql [INSTANCE_NAME] [URI]`.
* **Why B is incorrect:** The syntax is `gcloud sql import sql`, not `gcloud sql instances import`.
* **Why C is incorrect:** `gsutil cp` is used to copy files between buckets or local file systems. It cannot ingest SQL dumps directly into the Cloud SQL database engine.
* **Why D is incorrect:** The `gcloud sql databases` command group is used to create or delete logical databases within an instance, not to import data from storage.

**Question 12**
* **Correct Answer:** A
* **Why A is correct:** Cloud NAT requires a Cloud Router to function. You must first create a Cloud Router (`gcloud compute routers create`), and then configure a NAT gateway on that router (`gcloud compute routers nats create`).
* **Why B is incorrect:** There is no `gcloud compute nat` command group. NAT is configured as a subset of Cloud Routers.
* **Why C is incorrect:** There is no `gcloud compute gateways` command group for creating NAT.
* **Why D is incorrect:** You do not add NAT directly to an instance group. NAT operates at the VPC/Subnet level via a Cloud Router.

**Question 13**
* **Correct Answer:** A
* **Why A is correct:** Compute Engine requires an instance to be in a STOPPED state before you can change its machine type.
* **Why B is incorrect:** While taking a snapshot is a good backup practice, it is not technically required to change the machine type.
* **Why C is incorrect:** Deleting the instance and recreating it from the boot disk is an unnecessarily complex workaround. Simply stopping the instance is the native way to perform this action.
* **Why D is incorrect:** Disabling the external IP address has no bearing on changing the virtual hardware specifications of the machine.

**Question 14**
* **Correct Answer:** A
* **Why A is correct:** The correct gcloud command uses the `set-autoscaling` action. The precise flags are `--max-num-replicas` and `--target-cpu-utilization` (expressed as a decimal, e.g., 0.75 for 75%).
* **Why B is incorrect:** The command `update` is incorrect for configuring autoscaler policies natively, and `--cpu-threshold` is an invalid flag.
* **Why C is incorrect:** While `gcloud compute autoscaler create` was historically used, `--cpu-utilization` is not the correct flag format (it uses `--target-cpu-utilization`). The best practice and most direct command is `set-autoscaling` on the instance group itself.
* **Why D is incorrect:** `--max-size` and `--cpu-limit` are invalid gcloud flags for this operation.

**Question 15**
* **Correct Answer:** B
* **Why B is correct:** Cloud Monitoring Alerting Policies allow you to set thresholds (e.g., latency > 2s for 5 minutes) on metrics and trigger notifications (email, SMS, PagerDuty) when those conditions are met.
* **Why A is incorrect:** Cloud Logging collects and stores log entries; it does not natively aggregate metrics to evaluate latency thresholds over time without being paired with Cloud Monitoring.
* **Why C is incorrect:** Error Reporting is used to track and group application crashes and exceptions, not performance metrics like latency.
* **Why D is incorrect:** Cloud Trace helps analyze and find bottlenecks in distributed requests, but it does not evaluate conditions or send proactive alerts.

**Question 16**
* **Correct Answer:** A
* **Why A is correct:** The command to create a log sink is `gcloud logging sinks create`. The destination format for BigQuery requires `bigquery.googleapis.com/projects/[PROJECT_ID]/datasets/[DATASET_ID]`. 
* **Why B is incorrect:** `gcloud logging export` is an invalid command. The correct syntax is `gcloud logging sinks create`.
* **Why C is incorrect:** The `bq mk` command is used to make BigQuery resources (tables, datasets), not to configure Cloud Logging router sinks.
* **Why D is incorrect:** The destination URI format `bq://` is incorrect. It must be the fully qualified API path (`bigquery.googleapis.com/...`).

**Question 17**
* **Correct Answer:** A
* **Why A is correct:** The `--previous` (or `-p`) flag in `kubectl logs` prints the logs for the previously terminated container instance within a pod. This is crucial for debugging continuously crashing pods.
* **Why B is incorrect:** `--tail=100` only shows the last 100 lines of the *currently* running (or failing) container, missing the context of why the previous one terminated.
* **Why C is incorrect:** `--crashed` is an invalid flag for `kubectl describe`. While `describe` shows pod events, it doesn't show standard output application logs.
* **Why D is incorrect:** `kubectl get events` provides cluster-level events (like scheduling or pulling images), but not the application-level logs generated inside the container.

**Question 18**
* **Correct Answer:** A
* **Why A is correct:** Enabling Cloud CDN on the existing global HTTP(S) Load Balancer caches static content at Google's edge locations (Points of Presence) worldwide. When an Australian user requests an image, it is served from an edge node in Australia rather than traveling to the backend instance.
* **Why B is incorrect:** Global HTTP(S) Load Balancing already requires the Premium Network Tier. Changing tiers does not natively introduce caching.
* **Why C is incorrect:** An Internal Load Balancer is strictly for internal VPC traffic and cannot serve public users in Australia.
* **Why D is incorrect:** While serving from Cloud Storage works, it requires migrating data, rewriting application code to point to new URLs, and DNS changes. Checking a single box to enable Cloud CDN is much easier and requires no backend architecture changes.

**Question 19**
* **Correct Answer:** A
* **Why A is correct:** `roles/viewer` is a primitive role that grants read-only access to almost all resources in the project, fulfilling the requirement perfectly. Crucially, it does not grant access to view billing data or IAM policies.
* **Why B is incorrect:** `roles/browser` only provides read access to the project hierarchy (folders, organization, project name) but does not allow viewing the actual resources inside the project (like VMs or Buckets).
* **Why C is incorrect:** `roles/editor` grants the ability to modify and delete resources, violating the principle of least privilege.
* **Why D is incorrect:** `roles/billing.viewer` only grants read access to billing accounts, which the prompt explicitly forbade.

**Question 20**
* **Correct Answer:** A
* **Why A is correct:** The `gcloud projects add-iam-policy-binding` command correctly binds an IAM role to a user at the project level. The correct syntax uses `--member="[TYPE]:[EMAIL]"` and `--role="[ROLE_NAME]"`.
* **Why B is incorrect:** `gcloud iam roles bind` is not a valid gcloud command.
* **Why C is incorrect:** The `--user` flag does not exist for this command. The flag is `--member`, and the value must be prefixed with the principal type (`user:alice@example.com`).
* **Why D is incorrect:** `gcloud iam service-accounts add-iam-policy-binding` applies the policy to a specific service account resource, not to the entire GCP project.

**Question 21**
* **Correct Answer:** A
* **Why A is correct:** In Google Cloud VPC Firewalls, a lower priority number indicates higher precedence. Priority 500 is evaluated before Priority 1000. Because the request matches Rule 2 (500) first, the Allow action is taken, and Rule 1 is ignored.
* **Why B is incorrect:** Deny rules do not automatically override Allow rules. Evaluation is strictly based on the priority number.
* **Why C is incorrect:** A higher priority *number* means lower precedence in GCP.
* **Why D is incorrect:** Specificity of the IP range (e.g., `/24` vs `/0`) does not affect evaluation order. Only the priority number determines precedence.

**Question 22**
* **Correct Answer:** A
* **Why A is correct:** The `--service-account` flag is used in the `gcloud compute instances create` command to specify a custom service account for the VM.
* **Why B is incorrect:** `--iam-account` is not a valid flag for this command.
* **Why C is incorrect:** The `--scopes` flag is used to define legacy access scopes. While related to permissions, it does not attach the identity (service account) itself. It's recommended to rely on IAM roles rather than access scopes.
* **Why D is incorrect:** `--run-as` is an invalid flag.

**Question 23**
* **Correct Answer:** A
* **Why A is correct:** IAP (Identity-Aware Proxy) TCP forwarding allows you to establish a secure SSH or RDP session to a VM instance over the internet without the VM needing an external IP address. It is the Google-recommended best practice for secure remote access.
* **Why B is incorrect:** A bastion host with an external IP address exposes a machine directly to the internet, increasing the attack surface. It is a legacy pattern largely superseded by IAP.
* **Why C is incorrect:** Cloud NAT translates *outbound* traffic from internal IPs to the internet. It does not allow *inbound* connections (like SSH) initiated from the outside.
* **Why D is incorrect:** Temporarily assigning public IPs is a major security risk, requires constant manual intervention, and directly violates the stated security policy.

**Question 24**
* **Correct Answer:** A
* **Why A is correct:** `gcloud app deploy` is the standard command to deploy code and configuration to Google App Engine. It automatically reads the `app.yaml` file in the current directory.
* **Why B is incorrect:** `gcloud app push` is an invalid command.
* **Why C is incorrect:** `gcloud app create` is used to create the initial App Engine application in a project (which can only be done once), not to deploy code revisions.
* **Why D is incorrect:** `gcloud functions deploy` is used for deploying Cloud Functions, not App Engine applications.

**Question 25**
* **Correct Answer:** A
* **Why A is correct:** BigQuery is Google Cloud's enterprise data warehouse. GCP provides a native, automated billing export integration directly to BigQuery. Once exported, the data includes highly granular label and tag information, which can be natively queried with SQL and visualized using Looker Studio.
* **Why B is incorrect:** While you can export cost data to CSV in Cloud Storage, it is extremely difficult to perform complex SQL queries or build dynamic Looker dashboards on raw, scheduled CSV dumps compared to native BigQuery integration.
* **Why C is incorrect:** Using the Cloud Billing API to manually extract JSON and maintain a custom Cloud SQL database is an immense, unnecessary operational overhead compared to the native BigQuery export.
* **Why D is incorrect:** There is no native feature to stream billing export continuously to Pub/Sub. Billing export is inherently batch-based to BigQuery.
ACE_Practice_Exam_01.md
Exibindo ACE_Practice_Exam_01.md.