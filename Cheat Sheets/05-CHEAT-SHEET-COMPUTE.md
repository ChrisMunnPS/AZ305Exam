# AZ-305 cheat sheet 2/5 - Compute and business continuity

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Choose the compute model

| Workload | Service | Why |
|---|---|---|
| Lift-and-shift server, custom OS or legacy app | Azure Virtual Machines | Full control of OS, disk and network |
| Stateless web tier at scale | Virtual Machine Scale Sets | Autoscale, zones, flexible orchestration |
| Web app or API without OS management | Azure App Service | Slots, autoscale, TLS and deployment integration |
| Event-driven code with scale to zero | Azure Functions | Triggers, bindings and consumption billing |
| Microservices in containers | Azure Container Apps | KEDA scaling, revisions, Dapr integration |
| Kubernetes control and portability | Azure Kubernetes Service | Node pools, ingress, policy and GitOps |
| Simple container without orchestration | Azure Container Instances | Fast, isolated burst workloads |
| Integration workflow | Azure Logic Apps | Connectors, approvals and long-running orchestration |

- App Service plan is the unit of compute. Scale up changes the plan; scale out adds instances. Deployment slots enable warm swap and rollback.
- Functions hosting: Consumption scales to zero and has a timeout; Premium adds pre-warmed instances and virtual network integration; Dedicated runs on an App Service plan.
- AKS separates the control plane from node pools. Use cluster autoscaler for nodes and horizontal pod autoscaler for pods. Workload identity replaces pod secrets.
- Service Bus for reliable queues and topics, Event Grid for reactive events, Event Hubs for high-volume streaming, and Storage Queues for simple cheap messaging.

## Virtual machine and scale design

- Availability set: fault domains and update domains inside one datacenter. Availability zone: separate physical datacenters in a region. Use at least two zones for a zone-redundant design.
- A regional deployment with two or more zones can reach a higher SLA than a single VM. Composite SLA is the product of the dependencies.
- Proximity placement group keeps VMs close for low latency. Dedicated host gives physical-server isolation and licence control.
- Spot VMs use spare capacity and can be evicted. Do not put stateful or single-instance production workloads on Spot.
- Managed disks: Standard HDD, Standard SSD, Premium SSD, Premium SSD v2 and Ultra. Shared disks support clustered workloads.
- Use Compute Gallery for image versioning and replication. Extensions and cloud-init handle post-deployment configuration.
- Azure Arc projects on-premises and other-cloud servers into Azure for policy, monitoring and extensions.

## Application and integration architecture

- App Service: enable health check, autoscale rules, access restrictions, private endpoint and managed identity. Use staging slots and swap with warm-up.
- API Management provides a gateway, policies, products, subscriptions and developer portal. Choose the tier for VNet and availability requirements.
- Azure Cache for Redis: use for session state and read-heavy caching; choose clustering and geo-replication only when the requirement demands it.
- Containers: scan images, sign them, use a private registry, and avoid latest tags in production.
- Design for idempotency and retries. Use exponential backoff and a dead-letter queue for poison messages.

## Continuity vocabulary

| Term | Meaning | Design consequence |
|---|---|---|
| RTO | Maximum acceptable downtime | Drives warm standby, automation and runbooks |
| RPO | Maximum acceptable data loss | Drives replication frequency and backup schedule |
| SLA | Service commitment | Composite SLA multiplies across dependencies |
| Backup | Point-in-time restore copy | Recovers from corruption and deletion |
| Disaster recovery | Keeping the service available or restoring it in another region | Recovers from a regional outage |

## Azure Backup

- Recovery Services vault for IaaS VMs, Azure Files, SQL Server in Azure and on-premises agents. Backup vault for newer workloads such as blobs, disks, AKS and PostgreSQL.
- A backup policy defines schedule and retention. Use instant restore for fast disk recovery and vault tiering for long retention.
- Soft delete and immutable vault protect backups from ransomware and accidental deletion. Enable both for critical data.
- MARS backs up files and folders from Windows servers. MABS or DPM backs up application-aware workloads at scale.
- Azure Backup is not disaster recovery. A restored VM still needs a region, network and identity plan.

## Azure Site Recovery and multi-region design

- Site Recovery replicates VMs and physical servers to a secondary region or site. A recovery plan groups machines and orders start-up, scripts and manual steps.
- Test failover runs in an isolated network and does not affect replication. Planned failover has no data loss; unplanned failover has an RPO.
- After failover, reprotect to resume replication back to the primary region. Commit or roll back when the failover is final.
- Patterns: active-active for near-zero RTO, active-passive warm standby for fast recovery, pilot light for low cost, and backup and restore for the lowest cost and highest RTO.
- Use paired regions where available, but do not assume every service fails over automatically. Know which services are zone-redundant, geo-redundant or customer-managed failover.
- Data services: Azure SQL auto-failover groups, Cosmos DB multi-region writes, storage GRS or GZRS, and PostgreSQL or MySQL read replicas each have different RPO and failover behaviour.

## Exam tips

- Start from RTO and RPO, then choose the pattern and service. Do not start from the product.
- Backup protects data; Site Recovery protects service availability. Most critical designs need both.
- Test failover is not a production failover and does not stop replication.
- Zone redundancy protects against a datacenter failure; geo-redundancy protects against a regional failure. They solve different problems.
- Automation and runbooks are part of the RTO. A design that needs manual rebuilds is not a warm standby.
