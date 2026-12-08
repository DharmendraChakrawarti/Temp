# DC Music Observability: Monitoring, Logging & Alerting

## Beginner-Friendly Learning and DevOps Interview Guide

This guide explains the monitoring architecture used by the **DC Music
application on AWS EKS** in simple language. It covers the purpose of
each tool, how data moves through the system, why particular
configuration choices were made, how to troubleshoot incidents, and how
to explain the design in interviews.

> **Important:** This is an explanation of the architecture described in
> the project notes. Before applying it to a real cluster, verify the
> actual Helm chart versions, values, Kubernetes labels, metric names,
> alert expressions, and storage configuration in the repository.

------------------------------------------------------------------------

# 1. The big picture: Why do we need observability?

Imagine DC Music is running in an EKS cluster. A user opens the website,
logs in, and tries to play a song. Suddenly, the application becomes
slow because the backend cannot connect to the RDS database.

As a DevOps engineer, you need to answer four questions:

1.  Is the application healthy?
2.  What exactly is failing?
3.  When should the team be notified?
4.  Where can the engineer investigate the problem?

One tool cannot answer all these questions. We combine **metrics, logs,
alerting, and visualization**.

  -------------------------------------------------------------------------------
  Signal / tool           What it does            Example
  ----------------------- ----------------------- -------------------------------
  Prometheus              Collects and stores     CPU is 90%; HTTP error rate is
                          metrics                 8%

  Loki                    Collects, stores, and   `Communications link failure`
                          searches logs           

  Grafana                 Displays metrics and    Shows latency and errors on a
                          logs in dashboards      timeline

  Alertmanager            Groups, deduplicates,   Sends one useful incident
                          silences, and routes    notification
                          alerts                  

  Slack                   Notifies the            Message in `#dcmusic-alerts`
                          engineering team        
  -------------------------------------------------------------------------------

A simple way to remember:

-   **Prometheus:** What is happening?
-   **Loki:** What do the application logs say?
-   **Grafana:** Where can I see and investigate the information?
-   **Alertmanager:** How should alerts be managed and routed?
-   **Slack:** Where does the team receive the notification?

Metrics and logs complement each other. Metrics show patterns and
trends; logs provide detailed event messages and stack traces.

------------------------------------------------------------------------

# 2. Complete architecture and data flow

The DC Music application runs inside Kubernetes on AWS EKS. The
observability system has two main collection paths.

## 2.1 Metrics path

``` text
Spring Boot Backend ── /actuator/prometheus ──┐
Node Exporter ────────────────────────────────┤
kube-state-metrics ──────────────────────────┤
Promtail / Alloy metrics ────────────────────┘
                         |
                         v
                    Prometheus
                         |
                  Prometheus Rules
                         |
                         v
                    Alertmanager
                         |
                         v
                 Slack #dcmusic-alerts
```

Prometheus generally uses a **pull model**. It periodically connects to
configured targets and fetches their metrics.

## 2.2 Logs path

``` text
Backend / Frontend containers
          |
          | stdout / stderr
          v
containerd writes container log files on the node
          |
          v
Promtail (legacy) or Grafana Alloy (recommended)
          |
          | HTTP push
          v
         Loki
          |
          | LogQL queries
          v
        Grafana
```

Loki can also evaluate log-based alert rules using its Ruler and send
alerts to Alertmanager.

## 2.3 Where Grafana fits

Grafana is primarily the visualization and investigation layer. It
connects to data sources such as:

-   Prometheus for metrics
-   Loki for logs
-   Alertmanager for alert information and management

Grafana does not need to sit between Prometheus and Alertmanager. In the
architecture described here, Prometheus and Loki Ruler can send alerts
directly to Alertmanager.

------------------------------------------------------------------------

# 3. Metrics: How Prometheus monitors the system

Prometheus is an open-source monitoring and time-series database system.
A time series is a sequence of measurements recorded over time.

For example:

``` text
time       backend_cpu_usage
10:00      35%
10:01      42%
10:02      90%
10:03      92%
```

Prometheus can collect metrics from the application, Kubernetes, and
worker nodes.

## 3.1 Spring Boot Actuator and Micrometer

The DC Music backend is a Spring Boot application. Spring Boot Actuator
exposes operational endpoints, and Micrometer provides the metrics
instrumentation.

The Prometheus endpoint may look like:

``` text
http://backend-service:8080/actuator/prometheus
```

Example metrics include:

``` text
http_server_requests_seconds_count
jvm_memory_used_bytes
hikaricp_connections_active
```

These can tell us about HTTP requests, JVM memory, and database
connection-pool usage.

A typical application configuration might include:

``` properties
management.endpoints.web.exposure.include=health,info,prometheus,metrics
management.endpoint.prometheus.enabled=true
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

Only expose operational endpoints to trusted internal systems. Do not
expose sensitive Actuator endpoints publicly without appropriate
security.

## 3.2 The other metric collectors

  -----------------------------------------------------------------------
  Component                           What it monitors
  ----------------------------------- -----------------------------------
  Spring Boot Actuator + Micrometer   Application, HTTP, JVM, and
                                      database-pool metrics

  Node Exporter                       Linux node CPU, memory, disk, and
                                      network

  kube-state-metrics                  Kubernetes object state, such as
                                      Deployment replicas and Pod
                                      readiness

  Prometheus                          Scrapes and stores the metrics
  -----------------------------------------------------------------------

Remember the difference:

-   **Node Exporter** reports the worker node's operating-system
    resource usage.
-   **kube-state-metrics** reports the state of Kubernetes objects.
-   **Actuator/Micrometer** reports how the application is performing.

## 3.3 What is the Prometheus Operator?

The Prometheus Operator manages Prometheus resources in Kubernetes. It
uses Kubernetes custom resources to describe monitoring configuration.

For example, instead of manually maintaining every scrape target, we can
create a `ServiceMonitor`.

## 3.4 What is a ServiceMonitor?

A ServiceMonitor tells the Prometheus Operator which Kubernetes Services
to discover and scrape.

Example simplified manifest:

``` yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcmusic-backend-monitor
  namespace: dcmusic
spec:
  selector:
    matchLabels:
      app: backend
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 30s
```

The important flow is:

1.  The backend Pod runs.
2.  A Kubernetes Service selects the backend Pod.
3.  The ServiceMonitor selects that Service using labels.
4.  The Prometheus Operator discovers the ServiceMonitor.
5.  Prometheus scrapes the metrics endpoint at the configured interval.

The labels and port names in this example must match the real Service in
the cluster.

## 3.5 Cross-namespace discovery

In this project, Prometheus runs in the `monitoring` namespace, while
the backend and its ServiceMonitor run in `dcmusic`.

The `kube-prometheus-stack` values can configure which ServiceMonitors
and PrometheusRules are selected. Settings such as these can allow
broader discovery:

``` yaml
serviceMonitorSelectorNilUsesHelmValues: false
serviceMonitorSelector: {}
serviceMonitorNamespaceSelector: {}

ruleSelectorNilUsesHelmValues: false
ruleSelector: {}
ruleNamespaceSelector: {}
```

An empty selector can mean "select all" within the namespaces permitted
by the corresponding namespace selector. This is powerful, so use labels
and namespace boundaries deliberately in a shared or production cluster.

------------------------------------------------------------------------

# 4. Logs: How Loki works

Metrics may tell us that the backend is failing, but they usually do not
show the complete Java stack trace or exact database error.

That is why we collect logs.

Imagine the backend prints:

``` text
ERROR: Communications link failure
Unable to connect to MySQL database
```

## 4.1 Log collection flow

1.  The backend and frontend write logs to `stdout` or `stderr`.
2.  The container runtime (`containerd` on the EKS nodes described in
    this project) writes container log files on the node.
3.  A log collector reads those files.
4.  The collector attaches Kubernetes metadata such as namespace, Pod,
    and container.
5.  The collector pushes log entries to Loki.
6.  Grafana queries Loki and displays matching log lines.

## 4.2 What is a DaemonSet?

A DaemonSet ensures that a copy of a Pod runs on every eligible
Kubernetes node.

For example:

  EKS node   Log collector
  ---------- ----------------------
  Node 1     Alloy / Promtail Pod
  Node 2     Alloy / Promtail Pod

Why use a DaemonSet? Each node has its own container log files. Running
a collector on each eligible node lets it read logs from containers on
that node.

A DaemonSet may need tolerations so it can run on nodes with certain
taints. For example, a `NoSchedule` toleration can allow the collector
to run on nodes that would otherwise reject it. Tolerations should match
the cluster's actual taints.

## 4.3 What is CRI parsing?

Kubernetes container logs use a runtime log format. With containerd, the
collector needs to understand the CRI format.

A Promtail pipeline could use:

``` yaml
pipelineStages:
  - cri: {}
```

This parses the CRI timestamp, stream, and log message instead of
leaving the runtime prefix attached to the message.

**Promtail lifecycle note:** Promtail reached end of life on March 2,
2026. For a new or maintained deployment, use Grafana Alloy and plan a
migration from Promtail. Alloy can collect Kubernetes logs and send them
to Loki.

## 4.4 What is Loki?

Loki is a log aggregation system from Grafana Labs.

A key design difference is:

-   Elasticsearch commonly builds an inverted full-text index over
    document contents.
-   Loki primarily indexes log labels and stores the log lines in
    compressed chunks.

Example Loki labels:

``` text
namespace="dcmusic"
pod="backend-123"
container="backend"
```

A LogQL query can search for errors:

``` logql
{namespace="dcmusic", container="backend"} |= "ERROR"
```

Meaning: show log lines from the DC Music backend container that contain
the text `ERROR`.

Avoid adding highly variable values such as request IDs or user IDs as
Loki labels. High-cardinality labels can make Loki expensive and
difficult to operate.

## 4.5 What is SingleBinary mode?

Loki has different deployment modes.

-   **SingleBinary:** several Loki components run together in one
    process or Pod.
-   **Distributed:** read, write, and backend components run separately
    and can scale independently.

For a small learning cluster, SingleBinary is often easier because it
uses fewer Pods and less operational overhead.

The project describes a SingleBinary Loki deployment with filesystem
storage and a seven-day retention target. That is suitable as a lab
starting point, not a durable production design.

------------------------------------------------------------------------

# 5. Resource sizing: Why t3.medium?

The project notes describe changing the EKS worker nodes from `t3.small`
to `t3.medium`.

  Specification     t3.small   t3.medium
  --------------- ---------- -----------
  vCPU                     2           2
  Memory               2 GiB       4 GiB

The main improvement is memory. The cluster may run:

-   DC Music frontend and backend
-   Prometheus
-   Grafana
-   Loki
-   Alertmanager
-   Alloy or Promtail
-   Node Exporter
-   kube-state-metrics
-   Argo CD and other Kubernetes components

All these consume CPU, memory, and Pod IP addresses.

## 5.1 Requests and limits

Kubernetes resource requests and limits have different jobs.

-   **Request:** the amount Kubernetes uses when deciding where to
    schedule a Pod.
-   **Limit:** the maximum resource usage enforced for the container.

Example:

``` yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 750m
    memory: 768Mi
```

Meaning:

-   `250m` CPU = 0.25 CPU core requested.
-   `750m` CPU = 0.75 CPU core limit.
-   `256Mi` = memory request.
-   `768Mi` = memory limit.

If a container exceeds its memory limit, it may be terminated with
`OOMKilled`.

If a container tries to use more CPU than its limit, it is throttled.
CPU limit breaches do not normally kill the container.

## 5.2 Important capacity distinction

Two `t3.medium` nodes provide 4 vCPUs and 8 GiB of raw capacity in
total. That does **not** mean all of that capacity is available to
application Pods. The operating system, kubelet, Kubernetes system Pods,
DaemonSets, and reserved resources consume capacity.

Pod capacity also depends on the actual EKS VPC CNI configuration,
instance networking limits, and settings such as prefix delegation or
custom networking. Do not rely on a fixed Pod-count estimate without
checking the actual node configuration.

Useful commands:

``` bash
kubectl get nodes -o wide
kubectl describe node <node-name>
kubectl top nodes
kubectl top pods -A
kubectl get pods -A -o wide
```

The `kubectl top` commands require a functioning Metrics Server.

------------------------------------------------------------------------

# 6. Storage: emptyDir, PVC, EBS, and S3

Storage is an important design decision for monitoring systems because
metrics and logs need somewhere to live.

## 6.1 What is emptyDir?

`emptyDir` is temporary storage associated with a Pod.

Example:

``` yaml
volumes:
  - name: loki-storage
    emptyDir: {}
```

Kubernetes creates the directory when the Pod is assigned to a node. The
data remains available while that Pod exists, but it is lost when the
Pod is removed and recreated.

That makes `emptyDir` useful for disposable labs, but risky for data
that must survive Pod or node replacement.

## 6.2 What is a PVC?

PVC means PersistentVolumeClaim. It is a Kubernetes request for
persistent storage.

A simplified storage flow is:

``` text
Loki Pod
   |
   v
PVC (PersistentVolumeClaim)
   |
   v
Persistent Volume
   |
   v
EBS Volume
```

The EBS CSI driver allows Kubernetes to provision and attach AWS EBS
volumes.

If the cluster has no suitable StorageClass or CSI provisioner, a PVC
may remain in `Pending`.

## 6.3 Recommended production direction

A common design is:

-   Prometheus: persistent block storage such as an EBS volume for its
    time-series database.
-   Loki: object storage such as Amazon S3 for durable log chunks and
    index data, with suitable local storage for working state such as
    WAL.
-   S3 bucket: encryption, access control, lifecycle policies, and
    retention configured deliberately.

The exact Loki storage configuration depends on the Loki version and
chart. Do not simply change `object_store: filesystem` to `s3` without
configuring the bucket, IAM access, schema, and required Loki
components.

------------------------------------------------------------------------

# 7. Alerting: How the system detects problems

Collecting metrics and logs is not enough. We need rules that identify
unhealthy conditions.

## 7.1 Prometheus alert rules

Prometheus alerting rules evaluate PromQL expressions.

Example:

``` yaml
groups:
  - name: dcmusic-alerts
    rules:
      - alert: HighMemoryUsage
        expr: |
          container_memory_working_set_bytes
          /
          container_spec_memory_limit_bytes > 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
```

Understand the fields:

  Field           Meaning
  --------------- -------------------------------------------------------
  `alert`         Alert name
  `expr`          PromQL condition
  `for`           How long the condition must remain true before firing
  `labels`        Metadata such as severity
  `annotations`   Human-readable description

If the expression remains true for five minutes, the alert becomes
firing.

The sample expression is illustrative. In a real cluster, filter out
containers without a meaningful memory limit and verify the metric
labels to avoid division by zero or misleading results.

## 7.2 Prometheus alerts described in the DC Music guide

The guide describes 12 Prometheus alert rules:

  -----------------------------------------------------------------------
  Alert                               What it detects
  ----------------------------------- -----------------------------------
  DCMusicBackendDown                  No available backend replicas or
                                      backend scrape target is down

  DCMusicFrontendDown                 No available frontend replicas

  HighErrorRate                       HTTP 5xx rate exceeds the threshold

  HighResponseLatency                 P95 response latency is too high

  DBConnectionPoolExhausted           HikariCP connection pool is close
                                      to exhaustion

  HighPodCPU                          Pod CPU usage is high relative to
                                      its limit

  HighMemoryUsage                     Pod memory usage is high relative
                                      to its limit

  PodCrashLooping                     Pod containers restart repeatedly

  ContainerOOMKilled                  Container was terminated due to
                                      memory exhaustion

  PodNotReady                         Pod remains unready

  LokiDown                            Loki is unavailable

  PromtailDown                        One or more log collector Pods are
                                      unavailable
  -----------------------------------------------------------------------

The actual PromQL, metric names, label selectors, and alert durations
must be checked against the deployed versions and real metrics.

## 7.3 Loki LogQL alerts

Loki can evaluate log queries and create alerts through its Ruler.

The project describes four log-based alerts:

  Alert                         What it detects
  ----------------------------- ----------------------------------------
  BackendHighErrorLogs          High rate of backend error log lines
  BackendExceptionSpike         Spike in severe Java exceptions
  DatabaseConnectionLogErrors   Repeated database connection failures
  FrontendNginx5xxLogs          Nginx 5xx responses such as 502 or 504

Example LogQL query:

``` logql
sum(
  rate(
    {namespace="dcmusic", container="backend"}
    |= "ERROR" [5m]
  )
) > 0.1
```

In simple English: calculate the rate of matching backend error log
lines over a five-minute range and compare it with the threshold.

Metrics and logs catch different situations:

-   A high HTTP 5xx rate is visible in metrics.
-   A background scheduler exception might appear in logs without
    generating an HTTP 5xx response.
-   A database connectivity message can reveal the exact failure that a
    metric alone cannot explain.

------------------------------------------------------------------------

# 8. Alertmanager: Managing and routing alerts

Prometheus and Loki can generate alerts. Alertmanager manages how those
alerts are delivered.

Think of Alertmanager as the alert traffic controller.

## 8.1 Grouping

If several Pods produce related alerts, Alertmanager can group them into
one notification instead of sending many separate messages.

Example grouping labels:

``` yaml
group_by:
  - alertname
  - namespace
  - severity
```

## 8.2 Deduplication

If the same alert is received repeatedly, Alertmanager identifies
duplicates and manages notifications so the team is not flooded with
identical messages.

## 8.3 Inhibition

Suppose the whole backend is down. You may also receive warnings about
high latency and unready Pods.

Those warnings may be consequences of the backend outage. An inhibition
rule can suppress related lower-severity alerts while the critical
backend-down alert is firing.

## 8.4 Silencing

A silence suppresses matching alerts for a specified time. This is
useful during planned maintenance.

## 8.5 Watchdog and InfoInhibitor

Some monitoring configurations include a `Watchdog` alert that
continuously fires as a heartbeat. It can be used by an external
monitoring service to verify that the alert pipeline is alive.

If the team does not want this heartbeat in its normal Slack channel,
configure routing to a null receiver or another appropriate destination.

Always verify the actual alert names and routing tree in the installed
chart.

------------------------------------------------------------------------

# 9. Slack webhook: Secure notification delivery

A Slack incoming webhook is a URL that allows an application to post a
message to a configured Slack channel.

Example notification:

``` text
DCMusicBackendDown
Severity: CRITICAL
Namespace: dcmusic

Backend has zero available replicas.
Please investigate the DC Music backend.
```

The webhook URL is a secret. Anyone who obtains it may be able to post
to the configured channel.

## 9.1 Secret flow described by the project

``` text
Jenkins Secret Text Credential
          |
          v
Jenkins Pipeline
          |
          | SLACK_WEBHOOK_URL
          v
monitoring/install.sh
          |
          v
Kubernetes Secret
          |
          v
Alertmanager mounted secret file
          |
          v
Slack
```

The project describes:

-   Jenkins credential ID: `slack-webhook-url`
-   Environment variable: `SLACK_WEBHOOK_URL`
-   Kubernetes Secret: `alertmanager-slack-secret`
-   Mounted file: `slack-api-url`
-   Alertmanager configuration: `api_url_file`

Never commit the webhook URL into Git or print it in Jenkins logs.

For a production setup, consider AWS Secrets Manager as the central
secret store. Use controlled IAM access to deliver the secret to the
cluster. Kubernetes Secrets should also be protected with encryption at
rest and restrictive RBAC.

A placeholder webhook URL may help a chart bootstrap, but it does not
mean notifications are configured successfully. Test the real
integration before relying on it.

------------------------------------------------------------------------

# 10. Grafana: Datasources, dashboards, and sidecars

Grafana is the user interface for exploring the monitoring data.

## 10.1 Datasources

A datasource tells Grafana where to retrieve data.

  Datasource     Used for
  -------------- ----------------------------------
  Prometheus     Metrics and PromQL queries
  Loki           Logs and LogQL queries
  Alertmanager   Alert information and management

The project uses explicit datasource UIDs such as:

``` text
prometheus
loki
alertmanager
```

Dashboards refer to these UIDs. Keeping them stable helps dashboards
continue working after a cluster rebuild, provided the datasource
configuration uses the same UIDs.

## 10.2 What is a Grafana sidecar?

A sidecar is an additional container running in the same Pod as the main
application container.

The Grafana dashboard sidecar can watch Kubernetes ConfigMaps for a
label such as:

``` yaml
labels:
  grafana_dashboard: "1"
```

When it finds a matching ConfigMap, it makes the dashboard JSON
available to Grafana.

This means dashboards can be managed as code in Git rather than imported
manually through the Grafana UI.

## 10.3 Example dashboard content

The DC Music application dashboard described in the project contains
panels for:

-   HTTP request rate
-   P50, P95, and P99 latency
-   HTTP 5xx error rate
-   JVM heap and thread metrics
-   Pod CPU and memory
-   Error and warning log rate
-   Live Pod logs from Loki

The logs dashboard contains panels for:

-   Total log lines
-   Error and exception counts
-   Log volume by container
-   Filtered log streams
-   Errors, exceptions, and timeouts

------------------------------------------------------------------------

# 11. Important application metrics

## 11.1 Four Golden Signals

The Four Golden Signals are widely used to understand service health.

1.  **Latency:** How long does a request take?
2.  **Traffic:** How many requests are being handled?
3.  **Errors:** How many requests fail?
4.  **Saturation:** How close is the system to using all available
    resources?

These signals give a useful starting point for monitoring an
application.

## 11.2 P95 latency

Suppose 100 requests are made to the application.

P95 latency is the value at or below which 95% of those requests
complete. It helps identify slow user experiences that an average can
hide.

The project enables histogram buckets for HTTP request duration:

``` properties
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

Prometheus can then calculate a percentile using a query such as:

``` promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_server_requests_seconds_bucket[5m])
  )
)
```

The exact labels and metric name must match the metrics exposed by the
deployed Spring Boot/Micrometer version.

Why use histogram buckets? Precomputed client-side percentiles from
separate Pods cannot generally be combined into an accurate overall
percentile. Histogram buckets can be aggregated across replicas before
calculating the quantile.

## 11.3 HikariCP

HikariCP is a JDBC connection pool commonly used by Spring Boot
applications.

Instead of creating a new database connection for every request, the
application reuses connections from a pool.

If all connections are busy, new requests may have to wait. This can
increase response latency or cause connection-acquisition timeouts.

Useful metrics include active, idle, maximum, and pending connections,
depending on the instrumentation and version.

## 11.4 OOMKilled

OOM means Out Of Memory.

If a container exceeds its memory limit, Kubernetes may report:

``` text
Reason: OOMKilled
Exit Code: 137
```

Investigate:

-   Container memory limits
-   JVM heap settings
-   Memory leaks
-   Application memory usage
-   Pod restart history

Exit code 137 alone does not prove an OOM kill; check the container's
termination reason.

------------------------------------------------------------------------

# 12. What does monitoring/install.sh do?

The project describes `monitoring/install.sh` as an automation script
that installs and configures the monitoring stack.

Its general workflow is:

1.  Add and update the Helm repositories.
2.  Create the `monitoring` namespace.
3.  Create or update the Slack Kubernetes Secret.
4.  Install or upgrade Prometheus using `kube-prometheus-stack`.
5.  Apply Prometheus alert rules.
6.  Apply the Loki alert-rules ConfigMap.
7.  Install or upgrade Loki.
8.  Install or upgrade the log collector.
9.  Create Grafana dashboard ConfigMaps.
10. Ensure Grafana discovers the dashboards.

## 12.1 What does idempotent mean?

Idempotent means that running the same automation more than once should
not create duplicate resources or cause unwanted changes.

For example, this command can fail if the namespace already exists:

``` bash
kubectl create namespace monitoring
```

A create-or-update pattern is:

``` bash
kubectl create namespace monitoring \
  --dry-run=client -o yaml | kubectl apply -f -
```

Helm also provides:

``` bash
helm upgrade --install
```

It installs a release if it does not exist, or upgrades it if it already
exists.

A script is not automatically idempotent just because it uses Helm.
Every command and secret-handling step should be safe to repeat.

------------------------------------------------------------------------

# 13. Real incident: How to troubleshoot a slow backend

Imagine a user reports:

> "The DC Music application is very slow."

A DevOps engineer should investigate systematically rather than
immediately restarting Pods.

## Step 1: Check Slack

Look for alerts such as:

-   `HighResponseLatency`
-   `HighErrorRate`
-   `DBConnectionPoolExhausted`
-   `HighPodCPU`
-   `HighMemoryUsage`

## Step 2: Open Grafana

Check:

-   HTTP request rate
-   P95/P99 response latency
-   5xx error rate
-   Backend Pod CPU and memory
-   JVM heap and thread usage
-   HikariCP connection-pool metrics

## Step 3: Check Prometheus

Use PromQL to inspect the relevant metric over the incident time window.

For example:

``` promql
rate(http_server_requests_seconds_count[5m])
```

This gives the per-second request rate over the five-minute range,
subject to the actual metric labels.

## Step 4: Search Loki

Use a query such as:

``` logql
{namespace="dcmusic", container="backend"} |= "ERROR"
```

Look for messages around the same time as the latency increase.

## Step 5: Identify the root cause

Suppose the logs show:

``` text
Communications link failure
Unable to acquire JDBC Connection
HikariPool - Connection is not available
```

This suggests a database connectivity or connection-pool problem.

Investigate:

-   RDS availability
-   Security group rules
-   Network connectivity
-   Database connection limits
-   Application database configuration
-   Connection leaks or slow SQL queries

## Step 6: Fix and verify

After applying the approved fix:

1.  Confirm backend Pods become ready.
2.  Check that database connections recover.
3.  Verify response latency and error rate return to normal.
4.  Check that the alert resolves.
5.  Review the incident and consider preventive improvements.

This is the purpose of observability: collect useful information, detect
problems, find the cause, and verify recovery.

------------------------------------------------------------------------

# 14. Interview questions and model answers

## Q1. Explain your observability architecture on AWS EKS.

**Answer:**

"Our DC Music application runs on AWS EKS. We use Prometheus to collect
application, Kubernetes, and node metrics. Spring Boot exposes
Micrometer metrics through the Actuator Prometheus endpoint, which
Prometheus discovers using a ServiceMonitor. We use a node-level log
collector to collect container logs and send them to Loki. Grafana
connects to Prometheus and Loki for dashboards and log investigation.
Prometheus alert rules and Loki Ruler can send alerts to Alertmanager,
which groups and routes notifications to Slack. We protect the Slack
webhook using a secret rather than committing it to Git."

## Q2. Why did you choose Loki instead of ELK?

**Answer:**

"Elasticsearch commonly indexes full document text, which can require
significant memory and storage. Loki primarily indexes log labels and
stores compressed log chunks. This can be a simpler and more
resource-efficient choice for a small Kubernetes environment, and it
integrates well with Grafana. The right choice still depends on search
requirements, scale, retention, and operational needs."

## Q3. Why use Loki SingleBinary mode?

**Answer:**

"SingleBinary runs several Loki components together, so it is easier to
operate and needs fewer Pods. It is suitable for a small learning
environment. For larger workloads, distributed mode allows read, write,
and backend components to scale independently."

## Q4. How does Prometheus discover a ServiceMonitor in another namespace?

**Answer:**

"The Prometheus Operator watches ServiceMonitor resources according to
the Prometheus selectors and namespace selectors. We configure those
selectors so Prometheus can discover the ServiceMonitor in the `dcmusic`
namespace even though Prometheus runs in `monitoring`. The
ServiceMonitor then selects the backend Service using labels and defines
the metrics path and port."

## Q5. How do you store Slack webhook credentials securely?

**Answer:**

"We do not commit the webhook URL to Git. In the described pipeline, it
is stored as a Jenkins Secret Text credential, injected into the
installation script, and created as a Kubernetes Secret for
Alertmanager. For a more centralized production design, we can use AWS
Secrets Manager with controlled IAM access. We also restrict Kubernetes
Secret access and protect Jenkins logs from exposing credentials."

## Q6. How do you prevent alert fatigue?

**Answer:**

"We use grouping, deduplication, inhibition, silences, and appropriate
alert durations. Grouping combines related alerts into fewer
notifications. Inhibition suppresses lower-priority alerts when a
related critical alert is active. Silences suppress planned maintenance
alerts. The `for` duration helps avoid alerts caused by short-lived
spikes."

## Q7. How does Loki generate alerts?

**Answer:**

"Loki Ruler evaluates LogQL alert rules at configured intervals. When a
rule condition is met, Loki sends the alert to Alertmanager.
Alertmanager then applies its routing and grouping configuration and
sends the notification to Slack."

## Q8. Why use histogram_quantile for P95 latency?

**Answer:**

"Average latency can hide slow requests. Histograms expose buckets that
can be aggregated across multiple application replicas. Prometheus uses
`histogram_quantile` to calculate a percentile from those aggregated
buckets. Client-side percentiles from individual Pods cannot generally
be combined accurately."

## Q9. Why upgrade from t3.small to t3.medium?

**Answer:**

"Both instance types have two vCPUs, but t3.medium has twice the memory.
The monitoring stack, application Pods, and Kubernetes system components
all consume memory. The additional memory provides more scheduling
headroom and reduces the risk of memory pressure, although actual sizing
should be based on observed usage."

## Q10. Why use emptyDir, and what would you use in production?

**Answer:**

"`emptyDir` is temporary storage associated with a Pod. It is simple for
a lab, but its data is lost when the Pod is removed. For persistent
Prometheus data, I would use an appropriate persistent volume such as
EBS through the EBS CSI driver. For Loki, I would configure durable
object storage such as S3, with the required schema, IAM permissions,
and retention settings."

## Q11. Why does the log collector use a DaemonSet?

**Answer:**

"A DaemonSet ensures that a collector Pod runs on every eligible node.
Since container log files exist on each node, a node-level collector can
read logs from containers running there and forward them to Loki."

## Q12. What is the difference between PromQL and LogQL?

**Answer:**

"PromQL is used to query Prometheus metrics, such as CPU usage, request
rate, and latency. LogQL is used to query and analyze log lines stored
in Loki, such as application errors and database exceptions."

## Q13. How do you prevent Helm from creating a ServiceMonitor before its CRD exists?

**Answer:**

"We can use a Helm template capability check for the
`monitoring.coreos.com/v1` API. If the ServiceMonitor CRD is not
available, the chart can skip rendering that resource. We must then
ensure the monitoring stack is installed and the application chart is
upgraded when the CRD becomes available."

## Q14. How do you monitor the monitoring stack itself?

**Answer:**

"We monitor Prometheus targets and the health of components such as Loki
and the log collector. Kubernetes metrics can show whether the Loki
StatefulSet has ready replicas or whether a collector DaemonSet has
unavailable Pods. We also monitor ingestion errors and alert delivery so
we know if the observability pipeline itself is unhealthy."

## Q15. How would you debug a slow or failing backend?

**Answer:**

"First, I check Slack and Alertmanager for relevant alerts. Then I open
Grafana and correlate request rate, error rate, latency, CPU, memory,
and database connection metrics. Next, I query Loki for backend errors
at the same time. Once I identify the likely cause, such as database
connectivity or resource exhaustion, I investigate the relevant AWS,
Kubernetes, or application configuration, apply an approved fix, and
verify recovery."

------------------------------------------------------------------------

# 15. Important production checks and improvements

The architecture is a useful learning design, but these checks are
important before describing it as production-ready.

1.  **Use Grafana Alloy for new deployments.** Promtail reached end of
    life on March 2, 2026. Plan a migration if the repository still
    deploys Promtail.
2.  **Use durable storage.** `emptyDir` is not suitable for metrics or
    logs that must survive Pod or node replacement.
3.  **Verify chart configuration.** Loki chart values and storage
    configuration can change between versions. Pin chart versions and
    validate values before deployment.
4.  **Verify actual metrics.** Alert expressions must use metric names
    and labels that really exist in the deployed application and
    exporters.
5.  **Protect secrets.** Do not commit webhook URLs, passwords, or
    tokens. Restrict access to Jenkins credentials and Kubernetes
    Secrets.
6.  **Check resource capacity.** Account for system Pods, DaemonSets,
    requests, limits, and actual VPC CNI Pod capacity.
7.  **Test alert delivery.** Confirm firing, grouping, inhibition,
    silencing, and resolved notifications work.
8.  **Protect Grafana and Actuator.** Restrict access to dashboards and
    application management endpoints.
9.  **Set retention deliberately.** Decide how long metrics and logs
    must be kept, and confirm storage capacity and cost.
10. **Test recovery.** Verify what happens when a node, Pod, storage
    volume, or monitoring component is replaced.

------------------------------------------------------------------------

# 16. Learning order

Learn the stack in this order. Build and test each part before moving to
the next.

-   [ ] **Prometheus basics:** metrics, scrape targets, pull model, and
    PromQL.
-   [ ] **Node Exporter and kube-state-metrics:** monitor EC2 nodes and
    Kubernetes object states.
-   [ ] **Micrometer and ServiceMonitor:** connect the Spring Boot
    backend to Prometheus.
-   [ ] **Grafana:** configure datasources and build dashboards.
-   [ ] **Loki and Alloy:** collect, store, and query Kubernetes logs.
-   [ ] **Alerting and Alertmanager:** create rules, route alerts, and
    configure Slack.
-   [ ] **Production storage and security:** EBS, S3, IAM, retention,
    and secret management.
-   [ ] **Incident troubleshooting:** investigate an application failure
    end to end.

## Final summary

``` text
Prometheus  = Metrics
Loki        = Logs
Grafana     = Dashboards and investigation
Alertmanager = Alert grouping and routing
Slack       = Team notifications
Alloy       = Telemetry collection and forwarding
```

The most important thing is to understand the complete journey:

**Application → Metrics and Logs → Prometheus and Loki → Grafana for
investigation → Alertmanager → Slack notification.**

If you can explain this flow and troubleshoot one real incident, you
understand the core of Kubernetes observability---not just the names of
the tools.
