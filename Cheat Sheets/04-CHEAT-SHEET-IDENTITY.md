# AZ-305 cheat sheet 1/5 - Identity, governance and monitoring

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Tenant and directory choices

| Need | Design | Watch out |
|---|---|---|
| One organisation, one directory | Single Microsoft Entra tenant | A subscription trusts exactly one tenant |
| Merger or partner collaboration | B2B guest access, cross-tenant access settings | Guests authenticate in their home tenant |
| Consumer sign-up and custom branding | Microsoft Entra External ID | Separate from workforce tenant policy |
| Legacy LDAP, Kerberos or domain join without domain controllers | Microsoft Entra Domain Services | Managed domain; no domain admin or schema changes |

- A tenant is the identity security boundary. Subscriptions are billing and scale boundaries inside it.
- Moving a subscription to another tenant breaks role assignments, managed identities and some resource links.
- Design least-privilege administration with administrative units for delegated user management.

## Authentication and hybrid identity

| Method | Password checked | Survives an on-premises outage | Pick it when |
|---|---|---|---|
| Password hash sync (PHS) | Entra ID | Yes | Simplest resilient sign-in; enables leaked-credential detection |
| Pass-through authentication (PTA) | On-premises agents | No | Passwords must never be stored in the cloud |
| Federation with AD FS | AD FS farm | No | Third-party MFA, smart cards, or strict on-premises authentication |

- Connect Sync handles complex transformations, multiple forests, and password, group and device writeback. Cloud Sync is a lightweight provisioning agent for simple multi-forest sync and password writeback.
- Seamless SSO uses the AZUREADSSOACC computer account. Password writeback is required before SSPR can change an on-premises password.
- Prefer PHS plus SSPR and Conditional Access unless a requirement explicitly forces PTA or federation.

## Access policy

- Conditional Access is the policy engine: evaluate user, group, device, location, application and risk, then require MFA, a compliant device, an approved client app, or block.
- Use report-only mode to measure impact before enforcing a policy.
- PIM makes privileged roles eligible and time-bound, with approval, MFA and access reviews.
- Identity Protection supplies user and sign-in risk; pair risk policies with Conditional Access rather than relying on risk alone.
- Workload identities: use a managed identity or workload identity federation. Avoid stored client secrets.

## Governance hierarchy

| Control | Scope | Purpose | It does not |
|---|---|---|---|
| Management group | Tenant root and below | Group subscriptions for inherited policy and RBAC | Bill or isolate resources |
| Subscription | One billing and quota boundary | Scale, cost and separation | Isolate users by itself |
| Resource group | Lifecycle container | Deploy, tag, lock and scope RBAC | Let a resource belong to two groups |
| Azure Policy | Management group to resource | Enforce or audit configuration | Grant permissions |
| RBAC | Management group to resource | Grant actions on control plane | Enforce resource settings |
| Resource lock | Subscription to resource | Block delete or changes | Stop data-plane operations |

- Management groups support six levels below the root. Keep the hierarchy shallow and map it to business units, environments or regulatory boundaries.
- Policy effects: Deny, Audit, Append, Modify, DeployIfNotExists, AuditIfNotExists and Disabled. Use initiatives for a baseline and exemptions with expiry for exceptions.
- Policy evaluates new and existing resources; remediation tasks fix non-compliant existing resources where the effect supports it.
- RBAC is additive except for deny assignments. Use built-in roles before writing custom role definitions.
- Locks are CanNotDelete or ReadOnly. A ReadOnly lock blocks updates as well as deletes.
- Tags are not inherited by default. Use a Modify policy to inherit and enforce required tags for chargeback.
- Azure Blueprints is retired. Use template specs, deployment stacks and landing-zone accelerators for repeatable environments.

## Monitoring design

- Azure Monitor has metrics (numeric time series), logs (Log Analytics), the activity log (control-plane events) and alerts.
- Diagnostic settings send resource logs and metrics to a Log Analytics workspace, storage account, event hub or partner solution.
- Centralise platform and security logs in a workspace; give application teams their own workspace only when data residency or access separation requires it.
- Use metric alerts for fast signals, log alerts for queries, and activity-log alerts for service health and administrative changes.
- Application Insights for distributed tracing, availability tests and dependency maps. Container Insights and VM Insights for workloads.
- Network Watcher, Connection Monitor, NSG flow logs and Traffic Analytics cover connectivity and traffic visibility.
- Defender for Cloud provides secure score, recommendations, regulatory compliance and workload protection plans. Continuous export feeds SIEM or long-term storage.

## Cost and service limits

- Cost Management: budgets, alerts, cost analysis, exports and showback by tag or subscription.
- Reservations suit steady, predictable usage for one to three years. Savings plans are more flexible across compute. Hybrid Benefit applies existing Windows Server and SQL Server licences.
- Spot VMs are cheap but evictable. Autoscale and right-sizing beat over-provisioning.
- Lifecycle management moves blobs to cooler tiers; watch early-deletion charges and retrieval costs.

## Exam tips

- Policy controls configuration; RBAC controls actions; locks protect lifecycle. Do not mix them up.
- The broadest governance scope is the management group, not the subscription.
- A managed identity removes secrets; a service principal still needs a credential unless it uses federation.
- Design monitoring before deployment: workspace, diagnostic settings, alerts and retention are architecture decisions.
