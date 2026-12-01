# AZ-305 cheat sheet 5/5 - Security and operations

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Zero Trust

| Principle | Design action |
|---|---|
| Verify explicitly | Authenticate and authorise every request with identity, device, location and risk signals |
| Use least privilege | Just-in-time roles, scoped RBAC, managed identities and minimal network paths |
| Assume breach | Segment, encrypt, monitor, and plan containment and recovery |

- Security is layered: identity, network, data, application and compute. A control in one layer does not compensate for a missing control in another.
- Prefer platform controls and managed identities over custom code and stored secrets.

## Identity security

- Conditional Access combines signals with controls. Common controls: require MFA, require a compliant or hybrid-joined device, require an approved client app, block legacy authentication.
- Use report-only mode, named locations, authentication strengths and session controls. Exclude break-glass accounts and monitor them.
- PIM: eligible role assignments, approval, MFA, time-bound activation and access reviews. Separate admin accounts from daily user accounts.
- Identity Protection: user and sign-in risk detections, risk policies, and risky workload identities. Investigate before automating a block.
- Entitlement management: access packages, approval workflows and automatic expiry for internal and external users.
- Workload identities: managed identity for Azure-hosted workloads, workload identity federation for Kubernetes and external workloads. Avoid client secrets.

## Network security

- Private endpoints place a private IP in your subnet and remove the need for public exposure. Pair every private endpoint with the correct private DNS zone.
- Service endpoints keep traffic on the Azure backbone but the service still sees a virtual network source. They are not a substitute for private endpoints when public access must be disabled.
- NSGs filter subnet and NIC traffic. Azure Firewall provides central FQDN filtering, threat intelligence, DNAT and forced tunnelling. Premium adds IDPS and TLS inspection.
- WAF on Application Gateway or Front Door protects HTTP workloads. DDoS Protection Standard protects public endpoints.
- Azure Bastion removes public RDP and SSH exposure. Just-in-time VM access opens management ports only for an approved window.
- Inspect east-west and outbound traffic through a hub firewall. Use user-defined routes and a route server for BGP with network virtual appliances.

## Keys, secrets and encryption

| Item | Service | Design note |
|---|---|---|
| Secrets and connection strings | Key Vault secrets | Reference from app configuration; never commit to code |
| Encryption keys | Key Vault keys or Managed HSM | Choose HSM-backed keys when the requirement demands it |
| Certificates | Key Vault certificates | Automate renewal and rotation |
| Disk and data encryption | Platform-managed or customer-managed keys | CMK adds control and operational responsibility |

- Key Vault authorisation: Azure RBAC or the legacy access-policy model. Pick one and be consistent.
- Enable soft delete and purge protection. Without purge protection a deleted vault or key can be lost permanently.
- Use private endpoints and disable public access for production vaults. Restrict who can purge and who can rotate.
- Encryption in transit uses TLS. Encryption at rest uses service-side encryption; CMK and double encryption add layers. TDE protects SQL data at rest; Always Encrypted protects sensitive columns from the database engine.
- Purview classifies data, applies sensitivity labels, and supports DLP, retention and eDiscovery.

## Threat protection and response

- Defender for Cloud: CSPM gives secure score, recommendations and regulatory compliance. CWPP plans protect servers, containers, storage, SQL, App Service, Key Vault, DNS and Resource Manager.
- Use continuous export to send recommendations and alerts to Log Analytics or an event hub.
- Microsoft Sentinel is the SIEM and SOAR layer: data connectors, analytics rules, incidents, automation playbooks and workbooks.
- Ingest identity, endpoint, network and cloud logs. Tune analytics rules to reduce noise. Automate containment only after the rule is proven.
- Azure Monitor diagnostic settings, the activity log and resource logs provide the evidence trail. Set retention to match regulatory and investigation needs.
- Defender XDR correlates signals across identities, endpoints, email and cloud apps.

## Operations and resilience

- Use Azure Policy for configuration guardrails and Defender for Cloud for posture. Policy does not replace monitoring.
- Monitor service health, resource health and planned maintenance. Subscribe to service health alerts.
- Automate deployment with infrastructure as code. Store templates in source control and use what-if and staged environments.
- Test restore, failover and incident response. A control that has never been tested is an assumption.
- Separate production, non-production and sandbox subscriptions. Use management groups to apply different policy baselines.

## Exam tips

- Key Vault RBAC versus access policy is a common design choice; do not mix models on one vault.
- A managed identity is the default answer for Azure-to-Azure authentication.
- Private endpoint without private DNS is an incomplete design.
- Defender for Cloud assesses posture and protects workloads; Sentinel detects and responds across the estate.
- The strongest control is the one that removes the exposure, not the one that alerts on it.
