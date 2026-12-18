# **Task 1: Architecture & Component Design**

![Deployment Pipeline](assets/AWS%20IoT%20Greengrass%20POS%20Deployment%20%26%20CICD%20Pipeline.png)

### **1. Software Components Running on the POS Terminals (Offline-First)**
Every physical POS terminal runs Linux and AWS IoT Greengrass Nucleus, which acts as the local runtime managing these modular applications (components):
- **POS Checkout App (Custom Greengrass Component):** The main application cashiers use to scan items, calculate totals, and generate receipts. Running it as a Greengrass component allows AWS to deploy updates, start/stop it, and monitor its health remotely.
- **Local Database (SQLite):** A lightweight, embedded database stored directly on the terminal's disk. It caches the latest product catalog and prices so checkout works instantaneously with zero internet, and saves completed offline sales locally.
- **Sync / Stream Manager (AWS-Provided Component):** Acts as a reliable local "outbox" queue. Whenever a sale is completed, the POS app writes it to Stream Manager; if the internet is down, messages persist on disk (using Greengrass's Disk Spooler) and are automatically sent in batches to AWS once connectivity returns.
- **Optional Supporting Components:** Greengrass Log Manager (buffers logs locally and forwards them to CloudWatch when online) and Token Exchange Service (handles temporary IAM credentials for downloading S3 artifacts).

### **2. AWS Resources & Greengrass Concepts Used at Scale**
To manage hundreds or thousands of POS terminals without manually SSH-ing into any store, the middle and right sections of the diagram use these cloud services:
- **AWS IoT Core:** The secure cloud switchboard that authenticates every terminal via X.509 device certificates over mutual TLS (Port 8883) and provides MQTT message routing.
- **AWS IoT Things & Thing Groups:** Each POS terminal is registered as an IoT Thing (like `pos-terminal-01`). Thing Groups organize the fleet into logical deployment rings (e.g., `canary-stores`, `region-west`, `all-stores`) so updates can be rolled out gradually instead of to every terminal at once.
- **Greengrass Cloud Service (Components & Recipes):** Stores versioned component recipes (YAML/JSON files defining dependencies, lifecycle commands, and artifact URIs) and orchestrates deployments using AWS IoT Jobs. If a terminal is offline, the job remains queued until it reconnects.
- **Amazon S3 / Amazon ECR:** Secure, versioned storage for your compiled POS app binaries, scripts, configs, and Docker container images. Terminals pull updates over HTTPS (Port 443).
- **AWS IoT Rules Engine & Lambda / ECS:** IoT Rules filter incoming sales messages using SQL-like queries and route them directly to serverless backend compute (AWS Lambda or ECS) for processing and validation.
- **Amazon CloudWatch:** Collects device logs, health metrics, and deployment statuses from across the fleet and triggers alerts via SNS/email when something breaks.

### **3. Central Cloud Database / Datastore**
In the diagram, we list Amazon DynamoDB / Amazon Aurora so you can pick the best fit for your justification:
- **Recommended Choice:** **Amazon DynamoDB** (with Amazon Aurora PostgreSQL noted as a valid relational alternative).
- **Why DynamoDB fits well:** When 500 stores suddenly reconnect after an internet outage, thousands of queued offline sales hit the cloud at once. DynamoDB scales horizontally on demand with single-digit millisecond latency, handles bursty event-driven writes easily, and supports idempotency keys (using a unique `transaction_id` generated on the POS so retries never create duplicate sales).
- **(Alternative — Aurora PostgreSQL):** A strong choice if your retail platform requires complex relational joins across orders, inventory, customers, and financial accounting with strict ACID transactions.

---

# **Task 2: CI / Build & Package Stage**

![Retail Platform Architecture](assets/AWS%20IoT%20Greengrass%20POS%20Retail%20Platform%20Architecture.png)

Every code change to the POS application moves through an automated pipeline before touching any store terminal:
- **Source & Trigger (GitHub / GitLab):** A merge or tag push to the `main` branch triggers the CI pipeline via webhook.
- **CI Pipeline (AWS CodePipeline / GitHub Actions):** Compiles the code, runs automated unit/integration tests, and executes security/dependency scans.
- **Package & Version:** Assigns a Semantic Version (e.g., `1.0.2`) and updates the Greengrass Recipe YAML file containing the lifecycle commands, dependencies, and artifact URI.
- **Artifact Storage (Amazon S3 / ECR):** Uploads immutable, versioned binaries or container images to S3/ECR so every terminal downloads the exact same tested build.

### **2. Greengrass Deployment Orchestration**
- **Component Registration (AWS IoT Greengrass):** Registers the new recipe version (e.g., `com.example.SimplePOS v1.0.2`) in the Greengrass cloud registry without pushing it to devices yet.
- **Deployment Target (AWS IoT Jobs / Thing Groups):** Creates a continuous deployment targeting specific Thing Groups (not individual devices). This keeps rollout logic centralized and repeatable.

### **3. Staged Rollout Strategy & Automated Rollback**
Instead of pushing an update to all stores at once, the deployment uses progressive rings:
- **Ring 1 — Canary Stores (5%):** Deploys to a small `canary-stores` group first. Automated monitoring checks crash rates, local database errors, and deployment success status over a bake period.
- **Ring 2 — Regional Stores (25%):** If Ring 1 stays healthy, the pipeline promotes the deployment to a larger regional group.
- **Ring 3 — All Stores (100%):** Once regional health checks pass, the update rolls out to the remaining fleet.
- **Automated Rollback:** Greengrass automatically saves a local configuration snapshot (`rollback_snapshot.tlog`) before applying any update. If the deployment fails or crosses the abort threshold in AWS IoT Jobs, Greengrass halts the rollout and rolls affected terminals back to the previous working version.

### **4. Handling Offline POS Devices**
Stores that lose internet during a deployment window are handled automatically without breaking checkout:
- **Queued Jobs:** AWS IoT Jobs holds the pending deployment in a queue for any unreachable terminal while the POS continues running its current version locally.
- **Automatic Catch-Up:** As soon as the terminal reconnects, it receives the queued job over MQTT (8883), pulls the versioned artifact over HTTPS (443), applies the update, and reports `SUCCEEDED` back to AWS.

---

# **Task 3: Security & Operations Baseline**

### **1. Foundational Security Controls**
Because physical POS terminals sit inside public retail stores and handle sensitive sales data, security needs to cover the device itself, its identity, and all network communication:
- **Device Identity & Mutual TLS (mTLS):**
  - Each POS terminal receives a unique X.509 device certificate and private key (stored securely on the device, ideally backed by a TPM / hardware security module so the key cannot be copied).
  - All communication with AWS IoT Core uses TLS 1.2+ with mTLS over port 8883—no long-lived AWS IAM access keys live on the terminal.
- **Least-Privilege Access (IAM & IoT Policies):**
  - Attach a tight AWS IoT Policy to each certificate so a terminal can only publish/subscribe to its own MQTT topics (e.g., `pos/${iot:Connection.Thing.ThingName}/*`).
  - Use the Greengrass Token Exchange Service to issue short-lived, temporary AWS credentials scoped strictly to the specific S3 bucket/ECR repo containing component artifacts.
- **Data & Software Protection (At Rest & In Transit):**
  - Full-disk encryption (e.g., LUKS on Linux) to protect offline SQLite sales databases, customer receipts, and local logs if a terminal is physically stolen.
  - Code-signed artifacts: Sign Greengrass component packages/recipes so terminals only install verified software from your CI/CD pipeline.
- **OS & Network Hardening:**
  - Run Greengrass components under a dedicated non-root user (`ggc_user`, which you saw created during your EC2 lab).
  - Close all unnecessary inbound firewall ports (no open SSH to the public internet) and use AWS Systems Manager (SSM) or a bastion VPN if remote debugging is ever required.
  - Keep OS packages and Greengrass Nucleus patched via automated maintenance windows.

### **2. Five Most Critical Fleet Metrics & Alerts**
As the primary operations engineer, you want alerts that catch broken checkouts, silent offline data loss, and failed updates before store managers have to call support:

| # | Metric / Alert | Why It Matters | Example Alert Threshold |
| :--- | :--- | :--- | :--- |
| **1** | **Device Connectivity / Heartbeat Status** | Detects stores that have gone offline or crashed unexpectedly. | Terminal offline / missing heartbeat for > 15 min during store hours (or > 5% of fleet offline simultaneously). |
| **2** | **Offline Sync Queue Backlog & Age** | If a store reconnects but queued offline sales aren't draining, you risk losing revenue data or running out of disk space. | Queue older than 2 hours after reconnect, or > 500 pending transactions per terminal. |
| **3** | **Deployment Failure / Rollback Rate** | Catches bad software releases during your Canary (5%) or Regional (25%) rollout rings before they hit all stores. | Deployment failure rate > 2% within a Thing Group, or any automatic rollback event. |
| **4** | **System Health (CPU, Memory & Disk Usage)** | Physical POS hardware has limited resources; a full disk stops both SQLite writes and Greengrass updates. | Disk usage > 85% or memory/CPU sustained > 90% for 10 min. |
| **5** | **Certificate Expiration & Auth / TLS Failures** | An expired or revoked X.509 certificate locks a terminal out of AWS IoT Core and stops all remote updates and syncs. | Certificate expiring within 30 days, or sudden spike in 403 / TLS handshake failures in IoT Core logs. |

### **3. How to Collect This Data (Telemetry & Alerting Pipeline)**
You don't need to invent a custom monitoring agent—Greengrass already provides built-in components for this:
1. **System & Application Metrics:** Deploy the AWS IoT Greengrass CloudWatch Metrics component (or a lightweight telemetry agent like OpenTelemetry / Telegraf) on each terminal to publish CPU, memory, disk, and custom POS app metrics (like `offline_queue_size` and `sales_synced_count`).
2. **Application & Greengrass Logs:** Deploy the Greengrass Log Manager component to automatically buffer `/greengrass/v2/logs/*.log` and your POS app logs locally (so nothing is lost during an outage) and stream them to Amazon CloudWatch Logs when online.
3. **Fleet & Deployment Events:** AWS IoT Core and Fleet Status Service (FSS) automatically emit device connection events, deployment status updates (`SUCCEEDED` / `FAILED`), and certificate audit findings (via AWS IoT Device Defender) straight into CloudWatch.
4. **Alerting & Routing:** Configure Amazon CloudWatch Alarms on the 5 metrics above and route notifications through Amazon SNS to PagerDuty, Slack, or email (critical P1 for widespread outages or rollback spikes; lower priority P2/P3 for a single terminal approaching 85% disk).

---
