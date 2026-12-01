# AZ-305 cheat sheet 4/5 - Data storage and data platform

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Storage account design

| Account type | Services | Performance | Use |
|---|---|---|---|
| Standard general-purpose v2 | Blob, Files, Queues, Tables | Standard | Most workloads and all access tiers |
| Premium block blobs | Block blobs | Premium | Low-latency or high-transaction blob workloads |
| Premium file shares | Azure Files | Premium | SMB or NFS file shares that need low latency |
| Premium page blobs | Page blobs | Premium | Unmanaged disks and random-read scenarios |

- A storage account sets the replication, performance and access tier defaults. Group data by region, redundancy and security requirement, not by team alone.
- Enable infrastructure encryption or customer-managed keys when the requirement is double encryption or key control.
- Use private endpoints, firewall rules and managed identities. Prefer Microsoft Entra authorisation over account keys.

## Redundancy

| Option | Copies | Failure protected | Read from secondary | Use |
|---|---|---|---|---|
| LRS | Three in one datacenter | Disk and server | No | Lowest cost, non-critical data |
| ZRS | Three across availability zones | Zone failure | No | Zone-resilient regional data |
| GRS | Six across two regions | Region failure | No by default | Regional disaster recovery |
| GZRS | Zone-resilient primary plus secondary region | Zone and region | No by default | Critical regional data |
| RA-GRS or RA-GZRS | As above | Region failure | Yes | Read access during a regional event |

- Geo-replication is asynchronous. The last sync time determines the possible data loss.
- Account failover is customer initiated and changes the secondary to primary. Plan DNS, application endpoints and re-replication.
- Choose redundancy from durability, availability, latency and regulatory requirements. Do not default every account to GRS.

## Blob storage

- Access tiers: Hot, Cool, Cold and Archive. Archive is offline and needs rehydration before reading. Early deletion and retrieval charges apply.
- Lifecycle management moves blobs between tiers and deletes them on a schedule. Use prefix and tag filters to avoid touching the wrong data.
- Versioning, soft delete, snapshots and immutable storage protect against overwrite and deletion. Immutable storage supports time-based retention and legal hold.
- Object replication copies blobs asynchronously between accounts, including across regions. Change feed tracks changes.
- Data Lake Storage Gen2 adds hierarchical namespace and POSIX ACLs so analytics engines can read the same data efficiently.

## Files, queues, tables and disks

- Azure Files supports SMB and, on premium accounts, NFS. Identity-based authentication uses AD DS, Entra Domain Services or Entra Kerberos. Port 445 must be open or traffic must use a private endpoint.
- Azure File Sync uses a sync group with one cloud endpoint and one or more server endpoints. Cloud tiering keeps hot files local and recalls cold files on demand.
- Queue storage is simple messaging; Table storage is a schemaless key-value store. Both are cheap but limited.
## Relational data

| Service | Model | Best at | Watch out |
|---|---|---|---|
| Azure SQL Database | PaaS, single or elastic pool | Cloud-native OLTP and SaaS | Some SQL Server surface area is unavailable |
| Azure SQL Managed Instance | PaaS with near-full SQL Server compatibility | Lift-and-shift into a managed VNet | Network and maintenance constraints |
| SQL Server on Azure VM | IaaS | Full control, features and OS access | You patch, back up and design availability |
| PostgreSQL or MySQL Flexible Server | PaaS | Open-source workloads | Zone and geo options vary by region |

- Azure SQL: choose DTU or vCore, provisioned or serverless. Hyperscale suits large and fast-growing databases. Elastic pools share resources across databases.
- Availability: zone-redundant configuration for zone failure, active geo-replication for readable secondaries, and auto-failover groups for endpoint-based regional failover.
- Business continuity: point-in-time restore, long-term retention, geo-restore and failover groups solve different recovery needs.

## Globally distributed data

- Cosmos DB is multi-model and globally distributed. Choose the API: NoSQL, MongoDB, Cassandra, Gremlin or Table.
- Consistency levels from strongest to weakest: strong, bounded staleness, session, consistent prefix and eventual. Session is the common default.
- Choose a partition key with high cardinality and even access. A hot partition limits throughput regardless of provisioned RU/s.
- Provisioned throughput, autoscale and serverless are billing modes. Multi-region writes reduce write latency but require conflict resolution.


## Analytics and integration

| Service | Role |
|---|---|
| Azure Data Factory | Orchestrate pipelines and copy data |
| Azure Synapse Analytics | Dedicated SQL pools, serverless SQL and Spark in one workspace |
| Azure Databricks | Collaborative Spark and lakehouse engineering |
| Microsoft Fabric | SaaS analytics with OneLake, warehouses and Power BI |
| Azure Stream Analytics | Real-time stream processing with SQL-like queries |
| Event Hubs Capture | Land streaming data in storage automatically |
| Microsoft Purview | Catalogue, lineage, classification and governance |

- Lakehouse pattern: bronze for raw data, silver for cleaned and conformed data, gold for curated business models. Store analytical data as Parquet or Delta.
- Partition large tables by date or business key. Avoid small files. Use external tables and a metastore so compute can be recreated without moving data.
- Separate transactional stores from analytical stores. Do not run reporting queries against the production OLTP database.

## Exam tips

- Redundancy and backup are different. GRS protects against a region failure; it does not recover a deleted or corrupted blob.
- Archive is cheapest to store and most expensive to read. Check rehydration time against the RTO.
- Session consistency is usually the right Cosmos DB default. Strong consistency across regions has a latency and availability cost.
- Azure SQL failover groups provide a stable listener endpoint; geo-replication alone does not.
- Choose the data store from access pattern, consistency, latency and scale, not from familiarity.
