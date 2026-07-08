# Google Cloud Associate Cloud Engineer (ACE) Practice Exam 02

## Practice Exam Set 02
**Duration:** 2 Hours  
**Number of Questions:** 20 Multiple-Choice Questions  
**Primary Source:** Google Cloud ACE Official Exam Guide (2026 Version)

---

### Question 1
You are building an environment for a new startup. You need to configure an enterprise-grade landing zone from scratch, creating a standalone organization structure and setting up a secure network. Which VPC configuration mode should you use to maintain absolute control over subnet IP address ranges?
A. Default VPC Network mode
B. Auto Mode VPC Network
C. Custom Mode VPC Network
D. Legacy Shared Subnet mode

### Question 2
Your company wants to collect and analyze telemetry data from applications deployed across multiple projects. You need to provision a centralized logging workspace and set up automated dashboard monitoring across the entire resource hierarchy using native Google Cloud tools. Which suite should you implement?
A. Datadog Enterprise integration via Cloud Workstations
B. Google Cloud Observability
C. Firebase Analytics Engine
D. Cloud Asset Inventory and Eventarc

### Question 3
The finance department needs to ensure that cloud costs do not spiral out of control. They require that if a specific project's monthly spend reaches 80% of its $10,000 budget, an automated email notification must be sent to the project leads, and an asymmetrical Pub/Sub message must be triggered to run a cost-containment function. What should you configure?
A. A custom Python cron job script that calls the Pricing API every hour.
B. A billing budget with spending thresholds at 80%, configured with email alerts and a Pub/Sub sync topic.
C. An organizational policy constraint that shuts down Compute Engine VMs on the 20th of every month.
D. A Cloud Monitoring custom metric based on billing export tables in BigQuery.

### Question 4
Your security compliance board mandates that no developer should be able to spin up resources in any region outside of Europe. You need to enforce this rule across all existing and future projects within a specific folder. What is the most effective way to accomplish this?
A. Create a custom IAM role that restricts resource creation and assign it to everyone.
B. Define an Organization Policy with the `gcp.resourceLocations` constraint at the folder level, specifying permitted European regions.
C. Write an automated gcloud bash script that runs every 5 minutes to delete non-European VMs.
D. Use Gemini Cloud Assist to continually audit and send Slack warnings to developers.

### Question 5
You are launching an application on Compute Engine that handles batch processing jobs that can be safely interrupted and resumed. To drastically reduce infrastructure spend, you want to use lower-cost instances while ensuring that if an instance is terminated by Google Cloud, it is automatically replaced. Which approach should you choose?
A. Launch a standard Compute Engine instance and set its availability policy to "Automatic Restart".
B. Create an autoscaled Managed Instance Group (MIG) using an instance template configured to use Spot VMs.
C. Deploy the application to a single custom machine type with an attached NVIDIA TPU.
D. Set up an App Engine flexible environment with manual scaling limits.

### Question 6
You are designing a high-throughput, real-time data streaming platform that must ingest millions of sensor events per second. The infrastructure must be fully managed, open-source compatible, and support native Kafka protocol interfaces without requiring you to manage underlying VMs or Zookeeper clusters. Which service should you choose?
A. Cloud Pub/Sub
B. Google Cloud Managed Service for Apache Kafka
C. Memorystore for Redis Cluster
D. Dataflow with a Cloud SQL backend

### Question 7
Your organization operates a private GKE regional cluster. Developers need to execute `kubectl` commands securely from their Cloud Workstations environments to manage Kubernetes resources. The cluster's control plane endpoint is completely private. How should you enable this connectivity?
A. Expose the GKE control plane to the public internet by disabling the private cluster setting.
B. Configure authorized networks on the GKE cluster to include the internal IP address range of the Cloud Workstations subnet.
C. Generate a static username and password for the cluster and embed it in the workstation's environment variables.
D. Use an external HTTP(S) Load Balancer to proxy traffic from the workstation to the nodes.

### Question 8
A media analytics company requires a shared file storage solution for a high-performance computing (HPC) cluster. The storage must deliver hundreds of gigabytes per second of concurrent throughput and support thousands of compute cores reading and writing to a shared POSIX-compliant filesystem simultaneously. Which product should you deploy?
A. Cloud Storage bucket with Standard storage class
B. Google Cloud Managed Lustre
C. Filestore Basic tier
D. Google Cloud NetApp Volumes (Flex tier)

### Question 9
You are deploying a web application that will serve users globally. You want to optimize the architecture by routing incoming user traffic over Google Cloud's high-speed, low-latency global fiber network from the edge location closest to the user all the way to the application backend. Which combination of services should you use?
A. Standard Service Tier and a Regional External Application Load Balancer
B. Premium Service Tier and a Global External Application Load Balancer
C. Cloud NAT combined with an Internal Application Load Balancer
D. Cloud DNS with custom static routes pointing to a single Compute Engine instance

### Question 10
You are tasked with designing a complex multi-tier cloud infrastructure architecture on Google Cloud. You want to leverage generative AI within your command-line interface to generate deployment scripts, review architecture best practices, and analyze resource dependencies in real-time. Which tool should you use?
A. Fabric FAST framework
B. Gemini CLI and Gemini Cloud Assist
C. Google Antigravity engine
D. Config Connector console mode

### Question 11
You need to implement a disaster recovery strategy for a fleet of production Compute Engine virtual machines. You must ensure that point-in-time copies of your persistent disks are taken automatically every 24 hours and retained for 30 days. The process must happen without manual intervention. What should you do?
A. Write a Python script that runs on a cron job on a management VM to execute `gcloud compute disks snapshot` daily.
B. Create a snapshot schedule with a 24-hour frequency and a 30-day retention policy, and attach the schedule to the persistent disks.
C. Build a Dataflow pipeline that reads raw disk bytes and writes them to a Coldline Cloud Storage bucket.
D. Enable VM Manager on all instances and set the backup frequency flag to true.

### Question 12
An existing custom mode VPC network has run out of available internal IP addresses in its primary application subnet (`10.0.1.0/24`) due to unexpected scaling of a GKE cluster. You need to immediately expand the available IPv4 address space for new resources without deleting the subnet or causing application downtime. What should you do?
A. Delete the subnet and recreate it with a larger block like `10.0.0.0/16`.
B. Use `gcloud compute networks subnets expand-ip-range` to increase the subnet's prefix range (e.g., to `10.0.1.0/22`).
C. Set up a second VPC network and connect them using VPC Network Peering.
D. Create a Cloud NAT gateway and attach it to the existing subnet.

### Question 13
You are managing an enterprise application on GKE that requires stateful data persistence. The pods must maintain their identity and connect to specific, persistent storage volumes even if they are rescheduled or restarted by the cluster scheduler. Which Kubernetes resource object should you deploy?
A. Deployment
B. StatefulSet
C. ReplicaSet
D. DaemonSet

### Question 14
A data engineering team notices that several large nightly BigQuery data transfer jobs and Dataflow pipelines are taking significantly longer to complete. You need to check the exact operational metrics, execution execution states, and error codes of these specific data processing tasks. Where should you look?
A. The Compute Engine VM metrics dashboard
B. The Job Status logs and execution interfaces within the Dataflow and BigQuery consoles
C. The Cloud DNS query logs page
D. The Database Center fleet dashboard

### Question 15
An application running on a managed instance group has suffered a sudden drop in throughput. You check your local dashboards, but everything appears normal. You suspect there might be a broader systemic issue or localized infrastructure outage on Google Cloud's side impacting your specific zone. Which dashboard should you review for personalized, real-time status updates?
A. Google Cloud Service Status Page (Public Status Dashboard)
B. Personalized Service Health dashboard
C. Cloud Monitoring Custom Metrics Explorer
D. Gemini Cloud Assist recommendations pane

### Question 16
Your security administration team requires that database access logs, VPC Flow Logs, and administrative audit logs be isolated into a separate, highly secure log bucket with restricted access controls. Compliance dictates that these logs must be separated immediately as they enter the logging system. What should you configure?
A. An automated Cloud function that parses logs and copies them to another bucket.
B. A Log Router with a defined inclusion filter that directs the security logs to a custom Log Bucket, while excluding or routing other logs elsewhere.
C. A local script running inside the Ops Agent on every individual VM instance.
D. A BigQuery scheduled query that runs every hour to copy records.

### Question 17
A developer needs to grant external auditors the ability to inspect IAM policies for a project. The developer attempts to edit the project's IAM policy but receives an error stating they lack permission to change permissions. Which specific predefined IAM role does the developer need to possess to view and alter IAM assignments?
A. Project Viewer (`roles/viewer`)
B. Project IAM Admin (`roles/resourcemanager.projectIamAdmin`)
C. Security Reviewer (`roles/iam.securityReviewer`)
D. Storage Object Administrator (`roles/storage.objectAdmin`)

### Question 18
You are managing an application on a Compute Engine instance that needs to upload log files to a Cloud Storage bucket. To adhere to security best practices, you want to avoid using static, downloadable service account JSON keys. How should you configure the instance?
A. Assign a dedicated Google Cloud Service Account with the `Storage Object Creator` role directly to the Compute Engine VM instance during creation or while stopped.
B. Configure the application to log in using your personal corporate administrator username and password.
C. Give the default Compute Engine service account full Project Editor permissions.
D. Mount the bucket as a public folder accessible by any anonymous internet user.

### Question 19
Your security architecture requires that only specific virtual machine instances with a validated security clearance metadata label should be allowed to send outbound traffic to a payment gateway API endpoint. Which modern Google Cloud firewall feature should you use to implement this metadata-driven rule?
A. Target Tags in traditional VPC firewall rules
B. Secure Tags referenced in Cloud Next Generation Firewall (Cloud NGFW) policies
C. Subnet IP CIDR blocks inside an egress rule
D. Cloud NAT mapping rules

### Question 20
Your company wants to implement Workforce Identity Federation to grant corporate developers access to the Google Cloud Console. The developers are managed in an external corporate identity provider (IdP). You want to ensure that access is governed by the external IdP group memberships without provisioning duplicate user directories. What is a key step in this configuration?
A. Setting up Google Cloud Directory Sync (GCDS) to import all users into Cloud Identity.
B. Creating an Identity Pool and configuring an OIDC or SAML 2.0 provider mapping that translates IdP group assertions into Google Cloud IAM attributes.
C. Generating personal API keys for every developer in the organization.
D. Provisioning an internal Active Directory domain controller on a Compute Engine VM.

---

## Answer Key and Explanations

### Question 1
**Correct Answer:** C  
**Why C is correct:** Custom Mode VPC networks grant the cloud engineer full and absolute control over the network architecture, allowing them to manually define subnets, select precise IP address CIDR blocks, and choose specific regions. This prevents accidental IP space overlaps, which is a fundamental requirement for enterprise landing zones.  
**Why A is incorrect:** There is no "Default VPC Network mode" when designing a clean, enterprise landing zone from scratch; the default network contains pre-allocated subnets in every region, which is not suitable for customized enterprise architectures.  
**Why B is incorrect:** Auto Mode VPC networks automatically create a subnet in every single Google Cloud region using pre-defined, fixed IP ranges. This can easily lead to IP address conflicts when connecting to on-premises networks or other VPCs via peering.  
**Why D is incorrect:** "Legacy Shared Subnet mode" is an inaccurate, fictional term. While Shared VPC is a valid concept, custom mode is the structural setting required to control subnet IP ranges.

### Question 2
**Correct Answer:** B  
**Why B is correct:** Google Cloud Observability (formerly Stackdriver) is the native management suite designed specifically for collecting, processing, and visualizing telemetry data, application logs, and metrics across projects. It includes Cloud Logging and Cloud Monitoring, which provide out-of-the-box dashboards.  
**Why A is incorrect:** Datadog is a third-party application monitoring provider, not a native Google Cloud tool. Cloud Workstations is a managed developer IDE environment, not a telemetry processing system.  
**Why C is incorrect:** Firebase Analytics is optimized specifically for mobile and client-side web application behavior tracking, rather than system-level cloud resource telemetry, server logs, and organizational project auditing.  
**Why D is incorrect:** Cloud Asset Inventory tracks resource metadata configurations, and Eventarc routes event streams. Neither is built to serve as a long-term logs ingestor or operational monitoring dashboard engine.

### Question 3
**Correct Answer:** B  
**Why B is correct:** Google Cloud Billing budgets allow you to set absolute or percentage-based thresholds (e.g., 80%). When spending exceeds this limit, Cloud Billing automatically triggers an email notification to billing administrators. Furthermore, linking the budget to a Pub/Sub topic sends an asynchronous programmatic message that can trigger a Cloud Run function to programmatically stop resources.  
**Why A is incorrect:** Writing a custom polling script introduces unnecessary maintenance overhead, requires security key exposure, and is highly inefficient compared to the native, real-time alerting features of Cloud Billing.  
**Why C is incorrect:** An Organization Policy constraint cannot dynamically evaluate dollar-amount spend or execute time-based VM shutdowns based on budget consumption metrics.  
**Why D is incorrect:** While billing exports to BigQuery are excellent for retrospective forensic analysis, they update with a multi-hour delay and are not intended to drive real-time budget threshold Pub/Sub alerts.

### Question 4
**Correct Answer:** B  
**Why B is correct:** The `gcp.resourceLocations` constraint within Google Cloud Organization Policies allows administrators to explicitly define a list of geographic regions where resources (like Compute Engine VMs, GKE clusters, or Cloud Storage buckets) are allowed to be created. Applying this at a folder level guarantees that all current and future projects under that folder inherit and strictly enforce the restriction.  
**Why A is incorrect:** IAM roles dictate *what* actions a user can perform (e.g., creating a VM), but they cannot natively restrict *where* (geographically) those resources are allowed to be provisioned.  
**Why C is incorrect:** A reactive script that deletes non-compliant VMs after they are created introduces security risks, wastes money during the active intervals, and represents an unstable operational model compared to proactive structural blocking.  
**Why D is incorrect:** Gemini Cloud Assist can help write policies or flag non-compliance textually, but it cannot enforce continuous automated structural blocking of unauthorized actions on its own.

### Question 5
**Correct Answer:** B  
**Why B is correct:** Spot VMs offer massive discounts (up to 60-91%) compared to standard instances, making them perfect for fault-tolerant, batch processing workloads. Wrapping Spot VMs inside an autoscaled Managed Instance Group (MIG) ensures that if an instance is reclaimed by Google Cloud due to capacity demands, the MIG infrastructure automatically provisions a replacement instance to maintain progress.  
**Why A is incorrect:** A standard VM incurs full pricing, failing the requirement to drastically minimize spend. "Automatic Restart" applies to hardware failures or maintenance events, but cannot prevent or instantly replace a Spot VM preemption for free.  
**Why C is incorrect:** Custom machine types with TPUs are specialized, high-cost resources for machine learning workloads, which dramatically increases spend instead of lowering it.  
**Why D is incorrect:** App Engine flexible environments have long scaling times, incur baseline container running costs, and are not designed for direct batch processing jobs that utilize pre-emptive block compute structures.

### Question 6
**Correct Answer:** B  
**Why B is correct:** Google Cloud Managed Service for Apache Kafka is a fully managed, serverless streaming service that provides native compatibility with the Apache Kafka APIs and client ecosystems. It handles millions of events per second without requiring the engineer to manage underlying VMs, storage disks, or Zookeeper orchestration clusters.  
**Why A is incorrect:** Cloud Pub/Sub is an elite global messaging fabric, but it uses its own proprietary Google Cloud APIs and protocols. It is not natively drop-in compatible with the open-source Apache Kafka protocol interfaces without writing a connector layer.  
**Why C is incorrect:** Memorystore for Redis Cluster is an in-memory key-value cache database. While extremely fast, it is not an open-source Kafka-compatible message streaming broker designed for high-volume historical log stream ingest.  
**Why D is incorrect:** Dataflow is a processing engine (Apache Beam) and Cloud SQL is a relational database. Neither is a native streaming message ingest broker that speaks the Kafka protocol.

### Question 7
**Correct Answer:** B  
**Why B is correct:** A private GKE cluster disables public internet access to its control plane API endpoint. To allow management tools like `kubectl` to communicate with the cluster securely, you must configure "Authorized Networks" on the GKE cluster settings, adding the internal IP CIDR block of the Cloud Workstations subnet. This permits internal routing across the VPC to reach the control plane.  
**Why A is incorrect:** Disabling the private cluster setting assigns a public IP to the control plane, exposing it to external vectors and violating the strict directive to keep the cluster's endpoint completely private.  
**Why C is incorrect:** Static usernames and basic authentication passwords are deprecated and highly insecure, and they do not resolve the underlying network routing block caused by a private control plane endpoint.  
**Why D is incorrect:** External Load Balancers route public internet traffic into the cluster. They cannot be used to bridge purely internal VPC communication to a locked-down private cluster management control plane endpoint.

### Question 8
**Correct Answer:** B  
**Why B is correct:** Google Cloud Managed Lustre is a fully managed, parallel file system service built specifically for High-Performance Computing (HPC) and AI workloads. It delivers massive parallel throughput (hundreds of GBs/sec) and sub-millisecond latencies across thousands of compute cores simultaneously over a POSIX-compliant file interface.  
**Why A is incorrect:** Cloud Storage is an object store accessed via HTTP APIs. It does not provide a native POSIX-compliant file system layer and cannot handle the simultaneous parallel file locking and sub-millisecond HPC performance required.  
**Why C is incorrect:** Filestore Basic tier is designed for standard file sharing (like NFS for web servers) and maxes out at a few gigabytes per second, making it completely inadequate for elite high-performance computing clusters.  
**Why D is incorrect:** Google Cloud NetApp Volumes Flex tier is an exceptional enterprise file storage product, but for ultra-scale parallel HPC computing needing hundreds of concurrent gigabytes per second, a parallel filesystem like Managed Lustre is the architectural standard.

### Question 9
**Correct Answer:** B  
**Why B is correct:** Google Cloud's Premium Network Service Tier routes all incoming and outgoing traffic over Google's private, high-speed global fiber-optic backbone network. Traffic enters Google's network at the edge POP closest to the user, minimizing latency. Combining this with a Global External Application Load Balancer allows seamless global Anycast routing to backend instances.  
**Why A is incorrect:** The Standard Service Tier routes traffic over the public internet transit networks instead of Google's high-speed private backbone, which results in higher latency and varying performance for global users.  
**Why C is incorrect:** Internal Application Load Balancers are restricted to routing traffic *inside* a VPC network and cannot accept or terminate external user traffic coming from the public internet.  
**Why D is incorrect:** Static DNS routing pointing to a single Compute Engine instance represents a catastrophic single point of failure, does not scale, and fails to optimize global edge network delivery.

### Question 10
**Correct Answer:** B  
**Why B is correct:** Gemini CLI and Gemini Cloud Assist represent Google Cloud's native, built-in generative AI capabilities designed for developers and engineers. They allow you to generate code, inspect cloud architecture against best practices, troubleshoot errors, and query resource dependencies directly inside your terminal or console.  
**Why A is incorrect:** Fabric FAST is a structured framework and repository of Terraform templates for enterprise landing zones, but it is a static template collection rather than a real-time generative AI engine.  
**Why C is incorrect:** "Google Antigravity" is a fictional service name and does not exist within the Google Cloud ecosystem.  
**Why D is incorrect:** Config Connector is an active reconciliation tool running inside a Kubernetes cluster to manage cloud resources; it does not feature an interactive generative AI command-line assistance portal.

### Question 11
**Correct Answer:** B  
**Why B is correct:** Compute Engine allows you to create native "Snapshot Schedules" directly attached to persistent disks. You define the frequency (every 24 hours) and the retention window (30 days), and Compute Engine automatically handles the point-in-time backup generation and lifecycle deletion without any external code or maintenance.  
**Why A is incorrect:** Relying on a custom Python script and a cron job on a VM introduces unnecessary infrastructure overhead, creates a single point of failure if the management VM crashes, and requires securing administrative keys.  
**Why C is incorrect:** Dataflow is a data streaming and batch ETL analysis tool; reading raw block storage bytes directly via a pipeline to write to Cloud Storage is an incredibly complex, slow, and non-standard method for VM backup.  
**Why D is incorrect:** VM Manager handles operating system patch compliance, software inventories, and configuration management inside the VM, but it does not orchestrate hypervisor-level Persistent Disk snapshot schedules.

### Question 12
**Correct Answer:** B  
**Why B is correct:** In a Custom Mode VPC network, you can dynamically expand the IP address range of an existing subnet using the `gcloud compute networks subnets expand-ip-range` command or the console interface. This operation is non-destructive, happens completely online, and does not cause downtime for running instances or clusters.  
**Why A is incorrect:** Deleting the subnet requires deleting every single resource currently attached to it (including all GKE nodes and pods), which causes severe, catastrophic application downtime and data loss.  
**Why C is incorrect:** Setting up a separate peered VPC network requires complex network configuration, routing tables, and does not solve the root issue of the original subnet lacking local IP address capacity for scaling pods.  
**Why D is incorrect:** Cloud NAT enables internal private instances to connect out to the internet; it has absolutely no impact on expanding the internal private IPv4 allocation pool for a local subnet.

### Question 13
**Correct Answer:** B  
**Why B is correct:** A Kubernetes `StatefulSet` is the specific workload resource object designed for applications that require state persistence and stable network identities. Unlike generic deployments, pods created by a StatefulSet maintain a sticky, predictable identity and automatically re-attach to their dedicated Persistent Volume Claims (PVCs) upon restart.  
**Why A is incorrect:** A `Deployment` treats pods as completely interchangeable and stateless. If a pod dies, it is replaced by a brand-new pod with a randomized name and no historical link to the local volume storage of the dead pod.  
**Why C is incorrect:** A `ReplicaSet` is the underlying engine that ensures a specific number of stateless pods are running; it does not possess any mechanisms for stateful identity tracking or persistent volume bindings.  
**Why D is incorrect:** A `DaemonSet` ensures that a single copy of a specific pod runs on every single node across the cluster (common for logging or monitoring agents), but it is not intended for managing stateful relational applications.

### Question 14
**Correct Answer:** B  
**Why B is correct:** Both the Dataflow and BigQuery sections of the Google Cloud Console provide dedicated, comprehensive execution interfaces. Engineers can select individual jobs to view real-time execution graphs, data processing steps, slots consumed, and explicit error logs or warning codes detailing why a task slowed down.  
**Why A is incorrect:** The Compute Engine VM metrics dashboard tracks raw hardware utilization (CPU, memory, disk active time) for virtual machines, but cannot inspect internal job metrics or execution graphs for serverless BigQuery queries or managed Dataflow streams.  
**Why C is incorrect:** Cloud DNS query logs capture network name resolution requests, which has nothing to do with data pipeline throughput, database slots, or ETL process error tracking.  
**Why D is incorrect:** Database Center focuses on managing relational database fleets (Cloud SQL, Spanner, AlloyDB) rather than tracking serverless analytical pipelines inside BigQuery or Dataflow.

### Question 15
**Correct Answer:** B  
**Why B is correct:** The Personalized Service Health dashboard provides an authenticated, customized view of the explicit Google Cloud infrastructure resources and zones your active projects are utilizing. It displays real-time alerts regarding underlying hardware disruptions, network drops, or outages directly impacting your infrastructure, which helps differentiate local code bugs from platform-wide incidents.  
**Why A is incorrect:** The public Google Cloud Service Status Page shows broad, macro-level service health across entire regions globally, but it is unauthenticated and may not immediately highlight micro-level outages or disruptions specific to your exact zone.  
**Why C is incorrect:** Cloud Monitoring Custom Metrics Explorer displays data your application pushes to it; it cannot detect an underlying, unannounced physical infrastructure hardware outage or network failure in a remote Google zone.  
**Why D is incorrect:** Gemini Cloud Assist provides structural optimization guidance, syntax help, and resource explanations, but it does not act as a real-time system outage monitoring or service incident notification dashboard.

### Question 16
**Correct Answer:** B  
**Why B is correct:** The Google Cloud Log Router operates at the ingestion layer. By defining a Log Sink with an explicit inclusion filter (e.g., `logName:"logs/cloudaudit.googleapis.com"` or firewall match strings), you can route those specific logs directly into a secure, isolated Log Bucket. Access to this bucket can be governed with strict, granular IAM roles, keeping the process native, real-time, and highly secure.  
**Why A is incorrect:** Using an intermediate Cloud Function to manually copy logs adds transactional execution costs, introduces a delay, and creates a self-managed piece of code that could fail under high log volume.  
**Why C is incorrect:** Modifying the Ops Agent on every individual VM is highly distributed, creates massive configuration management overhead, and cannot capture cloud-level infrastructure audit logs or VPC Flow Logs that are generated outside the VM operating system.  
**Why D is incorrect:** A scheduled BigQuery query runs retrospectively on a delay (e.g., hourly), meaning logs would remain mixed in the default location for an hour, violating the requirement to isolate them immediately upon entering the logging system.

### Question 17
**Correct Answer:** B  
**Why B is correct:** The Predefined role Project IAM Admin (`roles/resourcemanager.projectIamAdmin`) provides the specific, authoritative administrative permissions required to view, modify, and manage Identity and Access Management (IAM) policies at the project level, allowing the holder to assign or revoke access.  
**Why A is incorrect:** The Project Viewer role (`roles/viewer`) provides read-only visibility into resource configurations but does not grant the authority to modify IAM permissions or alter security access settings.  
**Why C is incorrect:** The Security Reviewer role (`roles/iam.securityReviewer`) allows a user to *view* IAM policies to audit security, but it does not grant write permissions to *alter* or assign roles to other users.  
**Why D is incorrect:** The Storage Object Administrator role (`roles/storage.objectAdmin`) grants full read and write control over objects inside Cloud Storage buckets, but possesses no authority over project-level IAM identity policies.

### Question 18
**Correct Answer:** B  
**Why A is correct:** The secure, modern Google Cloud standard is attaching a dedicated Google Cloud Service Account directly to the Compute Engine VM configuration. When the application on the VM uses the official Google Cloud Client Libraries, it automatically inherits the service account's identity and permissions (such as `Storage Object Creator`) seamlessly via the internal metadata server, entirely eliminating the need for downloadable JSON keys.  
**Why B is incorrect:** Hardcoding personal administrative credentials inside application configuration files is a massive security violation that exposes the company to complete compromise if the file is leaked or shared.  
**Why C is incorrect:** Granting the broad Project Editor permission to the default Compute Engine service account violates the principle of least privilege, exposing the entire cloud project to extreme risk if a single VM is breached.  
**Why D is incorrect:** Making a storage bucket entirely public allows anonymous internet users to view, steal, or delete corporate files, resulting in a severe data breach.

### Question 19
**Correct Answer:** B  
**Why B is correct:** Secure Tags used within Cloud Next Generation Firewall (Cloud NGFW) policies are structural metadata labels governed by strict IAM access controls. Unlike traditional target tags, secure tags cannot be modified by standard VM users and can be safely used across peered networks or Shared VPCs to build dynamic, metadata-driven firewall perimeters.  
**Why A is incorrect:** Traditional target tags inside standard VPC firewall rules are self-managed by VM creators and do not offer strict IAM governance, making them less secure for critical compliance boundaries like payment gateways.  
**Why C is incorrect:** Hardcoding Subnet IP CIDR blocks inside firewall rules is static, does not scale well when instances are dynamically added, and cannot isolate specific VMs *within* the same subnet based on clearance status.  
**Why D is incorrect:** Cloud NAT facilitates outbound internet mapping for internal IPs, but it does not act as an internal stateful firewall mechanism or evaluate metadata clearance labels on virtual machines.

### Question 20
**Correct Answer:** B  
**Why B is correct:** Workforce Identity Federation relies on establishing an identity pool that trusts your external identity provider (IdP). By configuring attribute mappings, you map the group assertions sent by your IdP directly to Google Cloud IAM attributes. This allows external group memberships to control cloud access dynamically without duplicating accounts.  
**Why A is incorrect:** Google Cloud Directory Sync (GCDS) synchronizes and provisions actual duplicate user objects directly inside the Cloud Identity directory, which contradicts the explicit design goal to avoid provisioning duplicate user directories.  
**Why C is incorrect:** Generating personal API keys for every developer is a major security hazard, does not scale, and fails to integrate with corporate IdP group structures for centralized governance.  
**Why D is incorrect:** Deploying an active directory domain controller on a custom VM does not establish federation with the console or map external IdP assertions natively without a massive self-managed infrastructure build.