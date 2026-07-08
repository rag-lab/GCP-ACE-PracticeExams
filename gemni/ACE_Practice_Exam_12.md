# ACE_Practice_Exam_01.md

## Google Cloud Associate Cloud Engineer (ACE) Practice Exam 1

### Questions

#### Question 1
Your company needs to start a new project for a tracking application. You have been tasked with setting up the project environment. You have created the project using the Google Cloud Console, but you notice that you cannot provision any Compute Engine instances yet. What is the most likely cause of this issue?
A. The Cloud Compute Engine API has not been enabled in the new project.
B. The project has not been linked to a valid Cloud Billing account.
C. You do not have the `resourcemanager.projects.create` permission.
D. The default VPC network has been automatically deleted.

#### Question 2
A large enterprise wants to organize its Google Cloud resources to mirror its organizational structure. The company has multiple departments (HR, Finance, Engineering), and each department has distinct environment lifecycle stages (Development, Staging, Production). They want to enforce a policy where production resources cannot share policies with development resources, while maintaining centralized governance. How should you design the resource hierarchy?
A. Create a single project for the entire organization and use separate VPCs for each department and lifecycle stage.
B. Create an organization node, sub-folders for each department, further sub-folders for Production and Development inside each department folder, and place individual projects within those sub-folders.
C. Create a flat structure of multiple standalone projects directly under the organization node, using a strict naming convention to distinguish departments and lifecycles.
D. Create separate organization nodes for each department and link them via VPC Network Peering to maintain isolation.

#### Question 3
Your team is planning to deploy a web application that requires a relational database backend. The database must support automated backups, high availability across multiple zones within a region, and automatic storage scaling up to 10 TB. It must handle standard SQL queries. You need to estimate the monthly cost using the Google Cloud Pricing Calculator. Which database service should you select and configure?
A. Cloud Bigtable configured with multi-cluster routing.
B. Cloud SQL for PostgreSQL configured with High Availability (HA) and automatic storage increase enabled.
C. Cloud Spanner with a multi-region configuration.
D. Cloud Storage using a Dual-region bucket with Object Lifecycle Management.

#### Question 4
You are architecting a high-performance computing (HPC) workload on Compute Engine. The application requires sustained high network throughput (at least 50 Gbps) to transfer data between instances and needs to utilize attached NVIDIA A100 GPUs for parallel processing. Which machine series and network configuration should you plan to use?
A. N2 machine type with standard network interface configurations and standard network tier.
B. E2 machine type with internal load balancers and network tags.
C. A2 machine type configured with a Tier 1 maximum egress bandwidth network performance configuration.
D. C2 machine type utilizing gVNIC with the Standard network service tier.

#### Question 5
A mobile game development studio needs to store unstructured player profile media (images and short video clips). This data is uploaded continuously and must be immediately accessible to players worldwide for the first 30 days. After 30 days, the data is rarely accessed but must be retained for compliance reasons for at least 1 year. Which cost-effective storage configuration should you plan?
A. Store all data in a Cloud Storage Standard bucket and use an Object Lifecycle Management rule to transition objects to Archive storage after 30 days.
B. Store all data in a Cloud Storage Standard bucket and use an Object Lifecycle Management rule to transition objects to Nearline storage after 30 days.
C. Store all data in a Cloud SQL database and set up a database cron job to delete old records after 30 days.
D. Store data directly in Cloud Bigtable and use time-to-live (TTL) column qualifiers set to 30 days.

#### Question 6
You need to deploy a new virtual machine instance named `web-server-01` in the `us-central1-a` zone using the `gcloud` command-line tool. The instance must use the `e2-medium` machine type and be attached to the default VPC network. Which command should you execute?
A. `gcloud compute instances create web-server-01 --zone=us-central1-a --machine-type=e2-medium`
B. `gcloud compute instances deploy web-server-01 --region=us-central1 --type=e2-medium`
C. `gcloud instances create web-server-01 --zone=us-central1-a --size=e2-medium`
D. `gcloud compute virtual-machines create web-server-01 --zone=us-central1-a --machine-type=e2-medium`

#### Question 7
Your team wants to deploy a containerized microservice to Google Kubernetes Engine (GKE). The microservice requires high availability and must survive a zonal outage within the `europe-west1` region. You want to minimize administrative overhead for managing the underlying cluster infrastructure. How should you deploy the cluster?
A. Create a GKE Standard zonal cluster and configure node auto-provisioning across multiple zones.
B. Create a GKE Autopilot regional cluster specifying the `europe-west1` region.
C. Create a single-node GKE Standard cluster and attach a regional persistent disk to the pod.
D. Deploy the containers across multiple separate GKE zonal clusters and link them with an External HTTP(S) Load Balancer.

#### Question 8
You are using Terraform to manage your Google Cloud infrastructure. You have an existing production VPC network that was created manually via the Google Cloud Console. You want to bring this existing VPC network under Terraform management so that you can update its subnets and firewall rules via code, without destroying or recreating the network. What is the correct sequence of steps?
A. Run `terraform apply` directly, and Terraform will automatically detect the manually created network by its name.
B. Declare the VPC network resource in your Terraform configuration file, find its resource ID, run `terraform import`, and then run `terraform plan` to verify compliance.
C. Delete the manual VPC network in the Cloud Console, write the Terraform configuration, and then run `terraform apply`.
D. Use the `gcloud compute networks export` command to generate a Terraform state file directly into Cloud Storage.

#### Question 9
You are developing a web API using a custom compiled binary written in Go that requires specific OS-level C-libraries that are not standard. The application must auto-scale rapidly from zero to hundreds of instances based on incoming HTTP traffic spikes, and you do not want to manage container orchestration, VMs, or cluster scaling. Which deployment option fits best?
A. App Engine Standard environment
B. App Engine Flexible environment
C. Cloud Run
D. Compute Engine with a Managed Instance Group

#### Question 10
You need to create a serverless workflow where an image file uploaded to a Cloud Storage bucket named `user-photos-bucket` automatically triggers a Python script that generates a thumbnail. Which configuration should you implement?
A. Deploy a Cloud Function with an event-driven trigger for Cloud Storage, specifying the `google.storage.object.finalize` event and the `user-photos-bucket`.
B. Set up a Cloud Tasks queue that polls the Cloud Storage bucket every 5 seconds for new files and executes a script.
C. Configure a Cloud Storage Pub/Sub notification to send messages to a Compute Engine instance running a continuous bash listener script.
D. Use App Engine Standard with a cron job configured to check bucket contents every minute.

#### Question 11
An application running on a Compute Engine VM is failing silently, and you need to inspect its runtime logs to find the error traceback. You open the Cloud Logging viewer in the Google Cloud Console. You want to view only the logs generated by this specific instance named `app-worker-prod` in the last 1 hour that have a severity level of `ERROR`. What should you do?
A. Export all logs to BigQuery and write a SQL query filtering by timestamp and instance name.
B. In the Query builder, filter by resource type `gce_instance`, instance name `app-worker-prod`, select `ERROR` from the severity dropdown, and set the time range to "Last 1 hour".
C. Run `gcloud compute instances get-serial-port-output app-worker-prod` from Cloud Shell.
D. Create a Cloud Monitoring dashboard tracking CPU utilization and correlate the spikes with the timestamps.

#### Question 12
You manage a stateless web application deployed on a Compute Engine Managed Instance Group (MIG). The application experiences sudden traffic surges every Friday morning. You notice that during peak times, users experience high latency because the MIG takes too long to spin up new instances after the CPU usage spikes. How should you optimize the autoscaling configuration?
A. Increase the autoscaling metric's target CPU utilization to 95% to ensure instances are fully utilized.
B. Configure a predictive autoscaling policy on the Managed Instance Group to forecast traffic and scale up ahead of time.
C. Change the MIG configuration to use an unmanaged instance group to remove scaling delays.
D. Set the minimum number of instances in the MIG to 100 permanently to handle any unexpected surge.

#### Question 13
You deployed a containerized web application to a GKE cluster. Users report receiving `502 Bad Gateway` errors. You discover that one of the pods is failing to start properly, and its status is listed as `CrashLoopBackOff`. You need to diagnose why the application code inside the container is crashing immediately upon startup. Which command should you run first?
A. `kubectl get nodes`
B. `kubectl describe deployment [deployment-name]`
C. `kubectl logs [pod-name]`
D. `kubectl exec -it [pod-name] -- /bin/sh`

#### Question 14
You have applied an Object Lifecycle Management policy to a Cloud Storage bucket designed to move objects to Nearline storage after 14 days. However, you notice that several objects older than 20 days are still in the Standard storage class. You need to troubleshoot why the policy is not working for these objects. What is a valid reason for this behavior?
A. The lifecycle management service takes up to 24 hours to execute policies after a condition is met.
B. Object Lifecycle Management is only applicable to buckets with uniform bucket-level access disabled.
C. The objects have an active object hold placed on them, or the policy condition specifies a different object prefix/suffix filter that does not match these files.
D. The lifecycle policy cannot transition data from Standard directly to Nearline; it must go to Coldline first.

#### Question 15
You need to grant a new contractor permission to read objects within a specific Cloud Storage bucket named `financial-reports-data`. The contractor should not be able to modify objects, delete objects, or view any other buckets or resources within the project. Which IAM role should you grant to the contractor, and at what scope?
A. Grant the `Storage Admin` role at the Project level.
B. Grant the `Storage Object Viewer` role at the Bucket level for `financial-reports-data`.
C. Grant the `Viewer` basic role at the Project level.
D. Grant the `Storage Object Creator` role at the Folder level.

#### Question 16
An application running on a Compute Engine virtual machine needs to read and write data to a BigQuery dataset within the same project. Following Google Cloud security best practices, you want to avoid hardcoding any API keys or service account credentials inside the application code. How should you configure access?
A. Download a JSON service account key, upload it to the VM, and set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable.
B. Assign the primitive `Owner` role to the default Compute Engine service account.
C. Create a custom service account with the required BigQuery permissions, attach it to the Compute Engine VM during creation, and use Application Default Credentials (ADC) in the code.
D. Enable public access on the BigQuery dataset so that any compute resource can access it without authentication.

#### Question 17
You are troubleshooting connectivity between two Compute Engine instances in a custom VPC network. `frontend-vm` (IP: 10.0.1.5, network tag: `frontend`) is trying to send traffic over port 8080 to `backend-vm` (IP: 10.0.2.10, network tag: `backend`). The connection times out. There is an ingress firewall rule named `allow-backend-8080` defined as follows: Targets: `backend`, Source filters: IP ranges `10.0.1.0/24`, Protocols and ports: `tcp:8080`, Action: Allow. Why is the traffic still being blocked?
A. The firewall rule must target the `frontend` tag instead of the `backend` tag.
B. There is no matching egress firewall rule on `frontend-vm` allowing outbound traffic to `10.0.2.10:8080`, and the implied egress rule denies all traffic.
C. The source IP range filter `10.0.1.0/24` does not include the IP address of `frontend-vm`.
D. There is a higher-priority ingress firewall rule that denies all traffic, or the instance's OS-level firewall is blocking the port.

#### Question 18
Your company uses Google Workspace to manage user identities. A new cloud engineer has joined the team, and you need to grant them administrative access to manage cloud resources. What is the correct sequence of identity management actions?
A. Ask the engineer to create a personal `@gmail.com` account and add it to the project IAM page.
B. Create the user account in the Google Workspace Admin Console, then assign the appropriate IAM roles to that account within the Google Cloud Console.
C. Create a standalone Google Cloud Identity platform account specifically for the engineer separate from corporate email.
D. Generate an IAM Service Account for the engineer and give them the private key to log in to the Cloud Console.

#### Question 19
You are setting up a Cloud SQL for MySQL instance to host a production environment. To ensure business continuity, you must configure the instance to withstand the failure of an entire primary data center zone without data loss or prolonged downtime. Which configuration should you select?
A. Set up a read replica in a different Google Cloud region and configure manual failover scripts.
B. Enable High Availability (HA) by choosing a regional deployment, which automatically provisions a standby instance in another zone with synchronous replication.
C. Configure automated nightly backups and store them in a multi-region Cloud Storage bucket.
D. Create a local cron job on a VM to execute `mysqldump` and copy the data to an external SFTP server.

#### Question 20
You need to capture internal application performance metrics (such as custom memory utilization pools and active thread counts) from a legacy Java application running inside a Compute Engine virtual machine instance. These metrics do not natively surface to the hypervisor level. How should you collect and view these metrics in Cloud Monitoring?
A. Use the default Compute Engine monitoring graphs, which automatically capture internal JVM thread metrics.
B. Install the Cloud Ops Agent on the VM instance, configure it to collect application metrics, and create a custom dashboard in Cloud Monitoring.
C. Set up an external uptime check that pings the application endpoint every 10 seconds.
D. Write a script that parses the VM's serial port output logs and streams them to Cloud Storage.

---

### Answer Key and Explanations

#### Question 1
**Correct Answer:** B

* **Why B is correct:** In Google Cloud, you cannot allocate paid infrastructure (such as Compute Engine resources) to a project until that project is linked to an active, valid Cloud Billing account.
* **Why A is incorrect:** While the API must be enabled, Google Cloud generally auto-enables basic resource APIs or prompts you to enable them when navigating the UI, but it will block execution cleanly with a billing error first if billing is absent.
* **Why C is incorrect:** The scenario specifies that you have *already successfully created* the project, meaning you possessed the project creation permissions.
* **Why D is incorrect:** The default VPC network is automatically provisioned during project generation and is not deleted unless a user explicitly deletes it via API or Console.

#### Question 2
**Correct Answer:** B

* **Why B is correct:** This architecture utilizes the native Google Cloud resource hierarchy. Folders allow you to isolate administrative boundaries and group related projects together, ensuring you can apply distinct IAM policies and Organizational Policies to Development vs. Production groups while maintaining centralized organizational root node control.
* **Why A is incorrect:** Putting everything into a single project violates the principle of separation of concerns and runs straight into project-wide resource limits and IAM over-granting issues.
* **Why C is incorrect:** Flat structures do not scale effectively and rely strictly on human convention rather than automated hierarchical policy inheritance features.
* **Why D is incorrect:** Creating separate organizational nodes requires completely distinct domain architectures, which prevents a single enterprise from having centralized governance.

#### Question 3
**Correct Answer:** B

* **Why B is correct:** Cloud SQL is Google Cloud's fully managed relational database service supporting PostgreSQL, MySQL, and SQL Server. It natively supports automatic storage scaling up to 64 TB and regional High Availability configurations.
* **Why A is incorrect:** Cloud Bigtable is a NoSQL wide-column database engine designed for analytical and operational workloads, not standard relational SQL transactions.
* **Why C is incorrect:** Cloud Spanner is built for global-scale, horizontally autoscaling relational needs. While it would work, choosing it for a 10 TB regional application is a highly expensive overkill solution compared to Cloud SQL.
* **Why D is incorrect:** Cloud Storage is an object storage platform for unstructured files, completely unsuited for executing relational database transactions.

#### Question 4
**Correct Answer:** C

* **Why C is correct:** The A2 machine series is explicitly designed for GPU-accelerated workloads (NVIDIA Ampere A100). Furthermore, to achieve networking speeds greater than 32 Gbps up to 50/100 Gbps, you must configure Tier 1 maximum egress bandwidth performance settings.
* **Why A is incorrect:** N2 machine series do not natively feature integrated high-density configuration hooks for NVIDIA A100 accelerators, nor do they reach 50 Gbps on standard tier connections.
* **Why B is incorrect:** E2 instances are cost-optimized, general-purpose machines that do not support hardware accelerator attachments like the A100.
* **Why D is incorrect:** C2 instances are compute-optimized but do not offer standard scaling pathways for NVIDIA A100 GPUs, and standard network tiers limit maximum throughput well below 50 Gbps.

#### Question 5
**Correct Answer:** B

* **Why B is correct:** Standard storage is optimal for data that requires low-latency, immediate global access for the first 30 days. Transitioning to Nearline after 30 days aligns with data that is accessed less than once a month, optimizing costs while ensuring continuous compliance capability.
* **Why A is incorrect:** Archive storage is designed for data accessed less than once a year. Moving files to Archive after only 30 days can incur massive data retrieval penalization rates if an audit or compliance retrieval occurs within that first year.
* **Why C is incorrect:** Storing binary image/video blobs directly in a relational database like Cloud SQL causes performance bloat and is significantly more expensive than Cloud Storage.
* **Why D is incorrect:** Cloud Bigtable is intended for rapid structured NoSQL key-value lookups, not for storing unstructured player media files economically.

#### Question 6
**Correct Answer:** A

* **Why A is correct:** The correct syntax for deploying a Compute Engine VM via the SDK is `gcloud compute instances create [INSTANCE_NAME]` accompanied by the explicit `--zone` and `--machine-type` flags.
* **Why B is incorrect:** `deploy` is not a valid verb for instance generation under the `gcloud compute instances` command group, and machines require a zone specification rather than a region during initialization.
* **Why C is incorrect:** The command component is missing the `compute` noun group identifier, and the parameter flag for setting machine types is `--machine-type`, not `--size`.
* **Why D is incorrect:** `virtual-machines` is not a valid component of the `gcloud` syntax tree; virtual machine resources are strictly mapped beneath `gcloud compute instances`.

#### Question 7
**Correct Answer:** B

* **Why B is correct:** GKE Autopilot manages the underlying node pools, scaling, and cluster upgrades automatically, minimizing administrative overhead. Specifying a regional cluster distributes nodes across three separate zones, protecting the containerized architecture from a single zone failure.
* **Why A is incorrect:** GKE Standard clusters require manual node maintenance, sizing, and OS configuration, which increases overall operational management overhead.
* **Why C is incorrect:** A single-node cluster cannot provide high availability; if the single node's zone goes down, the workload completely terminates.
* **Why D is incorrect:** Managing multiple separate independent clusters introduces excessive manual configuration, routing complexity, and administrative overhead.

#### Question 8
**Correct Answer:** B

* **Why B is correct:** To adopt infrastructure that was provisioned manually into an active Terraform state without destructive changes, you must write matching resource blocks in your code files and run the `terraform import` command.
* **Why A is incorrect:** Terraform does not natively crawl your Google Cloud account to auto-import existing manually created objects simply by matching names when running `apply`.
* **Why C is incorrect:** Deleting the production network creates a catastrophic service outage for any attached resources, defeating the goal of safe code integration.
* **Why D is incorrect:** While `gcloud` can export resource configurations, it does not output natively compatible live Terraform state mapping structures directly to Cloud Storage for syncing purposes.

#### Question 9
**Correct Answer:** C

* **Why C is correct:** Cloud Run is a fully managed, serverless platform that allows you to run containerized applications. It abstracts all infrastructure, scales from zero rapidly based on HTTP demand, and because you package your app as a container, you can include any custom OS-level C-libraries required by your Go binary.
* **Why A is incorrect:** App Engine Standard runs on highly restrictive sandboxed runtimes, meaning you cannot introduce custom compiled binaries or arbitrary OS-level libraries.
* **Why B is incorrect:** App Engine Flexible can support custom containers, but it scales significantly slower than Cloud Run and cannot scale completely down to zero instances.
* **Why D is incorrect:** Compute Engine MIGs require you to manage virtual machine scaling rules, OS updates, and image configurations, which violates the requirement to avoid managing VMs.

#### Question 10
**Correct Answer:** A

* **Why A is correct:** Cloud Functions is a serverless execution framework that natively supports object-level triggers from Cloud Storage. The `google.storage.object.finalize` event fires automatically the moment an upload completes, running the attached script instantly.
* **Why B is incorrect:** Cloud Tasks is a message queue engine; it does not have native storage bucket polling capabilities, and setting up an active poller introduces unnecessary latency.
* **Why C is incorrect:** Setting up continuous processing daemons on a dedicated Compute Engine instance removes the serverless benefits and increases compute costs.
* **Why D is incorrect:** Using App Engine with a recurring cron framework introduces a polling model, which means files aren't processed immediately upon upload, and it creates unneeded compute overhead.

#### Question 11
**Correct Answer:** B

* **Why B is correct:** The Cloud Logging Query builder is designed precisely to filter log items by resource type (`gce_instance`), specific identifiers (instance names), log severity levels, and precise chronological time windows.
* **Why A is incorrect:** Exporting to BigQuery works for long-term compliance analytics, but it introduces storage costs and query latency for a simple troubleshooting task.
* **Why C is incorrect:** The serial port command prints low-level system boot logs or direct console outputs, not application-level log tracebacks tracked by the logging agent.
* **Why D is incorrect:** Cloud Monitoring metrics show numerical usage patterns (like CPU utilization) but do not output text tracebacks or error logs.

#### Question 12
**Correct Answer:** B

* **Why B is correct:** Predictive autoscaling uses machine learning to evaluate historical load patterns on your MIG and proactively provisions instances *ahead* of expected cyclical surges, ensuring capacity is ready before traffic spikes.
* **Why A is incorrect:** Increasing the target CPU threshold to 95% makes the scaling framework *less* responsive, requiring instances to become almost completely exhausted before triggering a scale-up.
* **Why C is incorrect:** Unmanaged instance groups do not support automated scaling architectures, which would force you to handle scaling configurations manually.
* **Why D is incorrect:** Keeping 100 instances running continuously is highly inefficient and creates expensive billing overhead during low-traffic periods.

#### Question 13
**Correct Answer:** C

* **Why C is correct:** The `kubectl logs [pod-name]` command retrieves the standard output (`stdout`) and standard error (`stderr`) streams directly from the application container, allowing you to see the exact stack trace or configuration error causing the runtime crash.
* **Why A is incorrect:** `kubectl get nodes` displays the health status of the primary cluster nodes, not the internal runtime state of an individual pod's container application code.
* **Why B is incorrect:** `kubectl describe deployment` provides details about the deployment configuration, replicas, and recent events, but it does not output the application's internal code logs.
* **Why D is incorrect:** You cannot execute an interactive shell (`kubectl exec`) inside a pod that is stuck in a `CrashLoopBackOff` state because the container is not actively running.

#### Question 14
**Correct Answer:** C

* **Why C is correct:** Object Lifecycle Management conditions must match entirely. If an object has an active object hold or a retention policy applied, or if the rule specifies strict path prefix/suffix criteria that do not match the files, the transition rule will bypass them.
* **Why A is incorrect:** While lifecycle updates execute asynchronously and can take up to 24 hours, the scenario notes that the objects are already 20 days old (6 days past the 14-day threshold), ruling out standard execution delay.
* **Why B is incorrect:** Object Lifecycle Management is fully supported regardless of whether uniform bucket-level access or fine-grained IAM controls are enabled.
* **Why D is incorrect:** Lifecycle rules do not require sequential progressive transitions through every storage class; you can transition data directly from Standard to any class (Nearline, Coldline, or Archive).

#### Question 15
**Correct Answer:** B

* **Why B is correct:** Following the principle of least privilege, granting `Storage Object Viewer` gives read-only access to files. Applying it strictly at the bucket level ensures the contractor cannot see or interact with any other resources inside the project.
* **Why A is incorrect:** The `Storage Admin` role grants full control (including deleting buckets and altering permissions), which violates the read-only requirement.
* **Why C is incorrect:** The primitive `Viewer` role at the project level grants read access to *all* resources across the entire project (VM configurations, database metadata, networks), violating the security scope constraint.
* **Why D is incorrect:** `Storage Object Creator` allows users to write new objects but does not grant permissions to read or view existing files.

#### Question 16
**Correct Answer:** C

* **Why C is correct:** Attaching a custom service account directly to a VM instance allows code utilizing the Google Cloud client libraries to authenticate seamlessly using Application Default Credentials (ADC). This eliminates the need to generate, manage, or store long-lived credential files or secret keys on the system.
* **Why A is incorrect:** Downloading and storing JSON service account keys introduces security risks, as keys can be leaked, hardcoded, or improperly rotated.
* **Why B is incorrect:** The default Compute Engine service account has broad editor permissions by default, which violates the principle of least privilege, and using primitive roles for service identity is discouraged.
* **Why D is incorrect:** Making a BigQuery dataset public exposes internal data to the open internet, creating a critical security violation.

#### Question 17
**Correct Answer:** D

* **Why D is correct:** Google Cloud firewall rules evaluate traffic before it hits the VM. If an ingress rule allows the traffic but the connection still times out, it is frequently because an explicit deny rule with higher priority takes precedence, or the internal OS firewall (like `iptables` or `ufw`) inside the Linux guest environment is blocking the port.
* **Why A is incorrect:** Ingress firewall rules are applied to the destination. The target parameter defines which instances *receive* the traffic, so targeting the `backend` tag is correct.
* **Why B is incorrect:** The implied egress firewall rule in every VPC network automatically allows all outbound traffic from instances unless explicitly overridden by a custom deny rule.
* **Why C is incorrect:** The source IP range parameter `10.0.1.0/24` correctly encompasses the `10.0.1.5` IP address of the `frontend-vm`.

#### Question 18
**Correct Answer:** B

* **Why B is correct:** For organizations using Google Workspace or Cloud Identity, corporate identities should be managed centrally in the directory console. Once the identity exists, you grant them specific permissions to cloud infrastructure using Google Cloud IAM.
* **Why A is incorrect:** Using personal `@gmail.com` accounts for corporate infrastructure prevents centralized access revocation, credential policy enforcement, and auditing, creating an enterprise security risk.
* **Why C is incorrect:** If Google Workspace is already implemented, creating an entirely separate identity platform creates redundant identity silos instead of utilizing single sign-on (SSO).
* **Why D is incorrect:** Service accounts are intended for programmatic workloads and machine identities, not for human users to log in to the web console.

#### Question 19
**Correct Answer:** B

* **Why B is correct:** Enabling High Availability (HA) on a Cloud SQL instance configures a primary VM instance in one zone and an automatic standby replica VM instance in a secondary zone within the same region. Data is written synchronously across both zones, allowing for automatic failover with zero data loss if the primary zone suffers an outage.
* **Why A is incorrect:** Read replicas use asynchronous replication, which can result in data loss during a sudden failure, and manual failover scripts increase recovery time objectives (RTO).
* **Why C is incorrect:** Backups are essential for disaster recovery, but relying on nightly backups means you could lose up to 24 hours of data, violating the "no data loss" requirement.
* **Why D is incorrect:** Running custom backup scripts via cron tasks on a VM introduces manual maintenance, structural single points of failure, and does not provide automated high availability.

#### Question 20
**Correct Answer:** B

* **Why B is correct:** Hypervisors can only track external hardware metrics like overall VM CPU and disk throughput. To gather internal application-level metrics (such as JVM memory pools or thread counts), you must install the Cloud Ops Agent inside the VM OS and configure it to route those internal metrics to Cloud Monitoring.
* **Why A is incorrect:** Standard hypervisor monitoring cannot inspect internal JVM processes or memory structures without a guest-level agent installed.
* **Why C is incorrect:** External uptime checks monitor external HTTP availability and network response codes, not internal application processing threads or JVM heap allocations.
* **Why D is incorrect:** Serial port logging captures boot-time outputs and system kernel messages, not real-time application resource utilization statistics.