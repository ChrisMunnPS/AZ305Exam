# AZ-305 exam blueprint - Designing Microsoft Azure Infrastructure Solutions

*Facts snapshot 2026-11. Built from the Microsoft Learn AZ-305 learning paths. Unofficial study tool; verify current behaviour on Microsoft Learn before the exam.*

## Exam facts

| Setting | Value |
|---|---|
| Exam | AZ-305: Designing Microsoft Azure Infrastructure Solutions |
| Certification | Microsoft Certified: Azure Solutions Architect Expert |
| Pass mark | **700** of 1,000 |
| Time | **120 minutes** for the default 55-question attempt (131 seconds per question) |
| Default draw | **55 questions**, weighted by domain |
| Question bank | **310 questions** - 282 standalone plus 28 case items |
| Case studies | **4**, seven questions each (Q283-Q310) |
| Diagrams | **12** inline SVG figures, used by 31 items |
| Multi-answer items | **16** (5.2%), each labelled *Select two* or *Select three* |
| Difficulty mix | 40 easy (12.9%), 101 medium (32.6%), 169 hard (54.5%) |
| Cheat sheets | **5**, one A4 page each, plus the `09-CHEAT-SHEETS.html` print pack |

The live exam is pass/fail at 700. The simulator converts your raw percentage to a 1-1,000 scale; treat it as a readiness signal, not a guarantee.

## Domains and bank counts

AZ-305 publishes five skills-measured ranges. The kit uses the **midpoints normalised to 100** for the weighted draw, so every domain is represented in a 55-question attempt.

| # | Domain | Official range | Kit weight | 55-question draw | Standalone | Case items | Bank |
|---|---|---|---|---|---|---|---|
| 1 | Design identity, governance, and monitoring solutions | 25-30% | 25% | 13 | 69 | 6 | **75** |
| 2 | Design data storage solutions | 15-20% | 17% | 9 | 47 | 3 | **50** |
| 3 | Design business continuity solutions | 10-15% | 13% | 7 | 36 | 4 | **40** |
| 4 | Design infrastructure solutions | 30-35% | 28% | 16 | 82 | 8 | **90** |
| 5 | Design security solutions | 15-20% | 17% | 10 | 48 | 7 | **55** |
| | **Total** | **95-120%** | **100%** | **55** | **282** | **28** | **310** |

The draw uses the bank counts as weights (`floor(55 x weight / 100)` plus largest-remainder allocation), so every full attempt contains 13 / 9 / 7 / 16 / 10 questions and no domain can be starved by chance.

### What each domain covers

| Domain | Content |
|---|---|
| **Identity, governance, and monitoring** | Tenant and subscription design, Microsoft Entra ID, hybrid identity with Connect Sync and Cloud Sync, PHS / PTA / federation, B2B and External ID, Entra Domain Services, Conditional Access, MFA, PIM, Identity Protection, access reviews, entitlement management, managed identities and workload identity federation, management groups, Azure Policy and initiatives, RBAC and deny assignments, resource locks, tags, subscription vending, landing zones, Azure Monitor, Log Analytics workspace design, diagnostic settings, alerts, Application Insights, Network Watcher, Defender for Cloud posture, Cost Management, budgets, reservations, savings plans and Hybrid Benefit. |
| **Data storage** | Storage account types and performance tiers, LRS / ZRS / GRS / GZRS / RA-GRS redundancy, blob access tiers and lifecycle management, versioning, soft delete, immutable storage, object replication, Data Lake Storage Gen2 and POSIX ACLs, Azure Files and Azure File Sync, queues, tables and managed disks, encryption and customer-managed keys, private endpoints and SAS, Azure SQL Database and elastic pools, SQL Managed Instance, SQL Server on Azure VM, Cosmos DB APIs and consistency levels, PostgreSQL and MySQL Flexible Server, Synapse Analytics, Databricks, Data Factory, Microsoft Fabric, Stream Analytics and Purview. |
| **Business continuity** | RTO and RPO, composite SLA, backup versus disaster recovery, Recovery Services vault and Backup vault, backup policies and retention, instant restore, soft delete, immutable vault, MARS, MABS and DPM, Azure Site Recovery, recovery plans, test / planned / unplanned failover, reprotect and commit, zone-redundant and geo-redundant services, paired regions, active-active, warm standby, pilot light and backup-and-restore patterns, and data-service replication choices. |
| **Infrastructure** | Compute selection across VMs, scale sets, App Service, Functions, Container Apps, AKS, Container Instances, Logic Apps and Batch, availability sets versus zones, proximity placement groups, dedicated hosts, Spot VMs, managed disks and Compute Gallery, App Service plans and deployment slots, Functions hosting plans, AKS node pools and workload identity, Service Bus, Event Grid, Event Hubs and Storage Queues, API Management and Azure Cache for Redis, hub-and-spoke and Virtual WAN, peering and gateway transit, service endpoints versus private endpoints, private DNS and hybrid name resolution, VPN Gateway, ExpressRoute, load balancing, Application Gateway, Front Door, Traffic Manager, CDN, NSG, Azure Firewall, WAF, DDoS Protection, Bastion, user-defined routes, Azure Arc and hybrid operations. |
| **Security** | Zero Trust, Conditional Access and authentication strengths, PIM and privileged access, Identity Protection, access reviews, entitlement management, managed identities and workload identity federation, private endpoints and DNS, NSG, Azure Firewall and Firewall Premium, WAF, DDoS Protection, Bastion and just-in-time access, Key Vault and Managed HSM, secrets, keys and certificates, soft delete and purge protection, service-side encryption, customer-managed keys and double encryption, TDE and Always Encrypted, Microsoft Purview classification and labels, Defender for Cloud CSPM and workload plans, Microsoft Sentinel SIEM and SOAR, Defender XDR, diagnostic settings, supply-chain controls and confidential computing. |

## Case studies

Four original cases, seven questions each. Every case pins its background panel above the questions for the whole set, exactly like the live exam's case-study section.

| Case | ID | Questions | Scenario | Domain split |
|---|---|---|---|---|
| 1 | `contoso-retail` | Q283-Q289 | Contoso Global Retail - 25 million customers in 60 countries, three Azure regions, inconsistent subscriptions, global low-latency storefront, regional failover, social sign-in and read-heavy catalogue | Identity 1, storage 2, infrastructure 4 |
| 2 | `fabrikam-merger` | Q290-Q296 | Fabrikam merger - two Entra tenants, 12,000 and 1,800 users, shared applications during transition, separate help desks and security operations, central visibility without an immediate tenant merge | Identity 5, security 2 |
| 3 | `tailwind-financial` | Q297-Q303 | Tailwind Financial - PCI DSS payment platform, customer-controlled keys with FIPS 140-2 Level 3 protection, private database paths, continuous compliance evidence, automated containment, 15-minute RPO and one-hour RTO | Security 5, continuity 2 |
| 4 | `woodgrove-manufacturing` | Q304-Q310 | Woodgrove Manufacturing - 80 sites, on-premises shop-floor systems, ERP moving to Azure across two regions, unreliable internet, hybrid connectivity, private administration and branch file services | Infrastructure 4, continuity 2, storage 1 |

The 28 case items are counted inside their primary domain, so the domain totals above already include them. Case drills are launched from the landing page and run only that case's seven questions.

## Diagrams

Twelve hand-authored SVGs in `exam-sim/diagrams.js`. Every key is used at least twice, so a diagram question is never a one-off.

| Key | Figure | Items |
|---|---|---|
| `hub-spoke` | Hub with shared firewall, gateway and DNS, peered spokes and inspection routes | 2 |
| `global-web` | Global entry point, regional web tiers, active-active and failover paths | 3 |
| `hybrid-connectivity` | ExpressRoute and VPN paths from on-premises into Azure with redundant gateways | 3 |
| `multi-region` | Primary and secondary regions, replication, traffic distribution and failover | 3 |
| `private-connectivity` | Private endpoint, private DNS zone and on-premises resolution path | 2 |
| `secure-app` | Layered ingress, WAF, application tier, private data tier and Key Vault | 3 |
| `identity-architecture` | Entra ID, hybrid sync, Conditional Access, PIM and workload identities | 4 |
| `storage-redundancy` | LRS, ZRS, GRS and GZRS copy placement across zones and regions | 3 |
| `governance-hierarchy` | Tenant root, management groups, subscriptions, resource groups and policy inheritance | 2 |
| `traffic-distribution` | Front Door, Application Gateway, Load Balancer and Traffic Manager roles | 2 |
| `data-platform` | Transactional store, ingestion, lakehouse zones and analytical serving layer | 2 |
| `zero-trust` | Identity, device, network, data and monitoring controls with policy enforcement | 2 |
| | **Total** | **31** |

Diagram items are ordinary bank items with a `diagram=` key in the source header; the engine renders the figure above the stem, and the stem opens with *Review the diagram* so the figure is load-bearing rather than decoration.

## Question design mix

Difficulty, style and focus tags are authored properties of each item (`level=`, `style=`, `tags=`), so the compiler can enforce the mix rather than trusting a spreadsheet.

| Dimension | Target | Actual |
|---|---|---|
| Easy recall | 10% | 40 items (12.9%) |
| Medium applied | 35% | 101 items (32.6%) |
| Hard analysis | 55% | 169 items (54.5%) |
| Scenario style | 65% | 201 items (64.8%) |
| Architecture style | 15% | 46 items (14.8%) |
| Diagram style | 10% | 31 items (10.0%) |
| Multi-answer | 5% | 16 items (5.2%) |
| Trade-off style | 5% | 16 items (5.2%) |
| Identity tag | cross-domain | 55 items |
| Governance tag | cross-domain | 51 items |
| Monitoring tag | cross-domain | 21 items |
| Cost tag | cross-domain | 26 items |
| Storage tag | cross-domain | 53 items |
| Database tag | cross-domain | 31 items |
| Continuity tag | cross-domain | 77 items |
| Networking tag | cross-domain | 87 items |
| Compute tag | cross-domain | 47 items |
| Security tag | cross-domain | 97 items |
| Architecture tag | cross-domain | 61 items |
| Hybrid tag | cross-domain | 14 items |

Every item carries exactly four options A-D, at least one `Correct:` letter, an explanation of 300+ characters that names why each distractor fails, an **Exam tip**, a unique `topic`, a unique stem, and a `Source:` line naming the module and unit it was written from.

## Scoring and review

- Raw score = `round(correct / total x 1000)`; pass at **700**. On the default draw, 39 of 55 is a pass.
- Multi-answer items are all-or-nothing: every correct letter, no extras.
- The score report breaks performance down by the five domains, marks the 700 line on each bar, and links into a filtered review (all / incorrect / flagged / unanswered).
- Review shows the correct letters, your answer, the full explanation, the distractor notes, the exam tip, and the source line.

## Attempt modes

| Mode | Questions | Time | Notes |
|---|---|---|---|
| Full exam | 55 | 120 min | Weighted 13 / 9 / 7 / 16 / 10 |
| Domain drill | 14 / 9 / 7 / 16 / 10 | 131 s per question | One domain, drawn from its bank |
| Architecture drill | 12 | 26 min | Cross-domain tag drill |
| Security design drill | 12 | 26 min | Cross-domain tag drill |
| Networking design drill | 12 | 26 min | Cross-domain tag drill |
| Cost optimisation drill | 12 | 26 min | Cross-domain tag drill |
| Governance drill | 12 | 26 min | Cross-domain tag drill |
| Continuity drill | 12 | 26 min | Cross-domain tag drill |
| Quick 10 | 10 | 22 min | All domains, weighted |
| Case drill | 7 | 16 min | One case, background pinned |
| Practice | any | clock runs | Instant feedback per question; submit whenever you like |

The timer only runs in exam mode and pauses when the tab is hidden; progress is saved to `localStorage` under `az305-sim:*`, so a refresh resumes the attempt.

## Authoring pipeline

```text
sources\sec1-identity.md        Q1-Q69
sources\sec2-storage.md         Q70-Q116
sources\sec3-continuity.md      Q117-Q152
sources\sec4-infrastructure.md  Q153-Q234
sources\sec5-security.md        Q235-Q282
sources\sec6-cases.md           Q283-Q310 + 4 CASE blocks
        |
        v  node tools\build-questions.mjs
exam-sim\questions.js           310 items + 4 cases, as window.QUESTIONS / window.CASE_STUDIES
        |
        v  powershell tools\package-standalone.ps1
        v  powershell tools\make-web-copy.ps1
publish\az-305\                 the seven runtime files only
```

The compiler refuses to write the bank unless every gate passes:

| Gate | Rule |
|---|---|
| Structure | Every item has 4 options A-D, one or more `Correct:` letters, and a `Source:` line |
| Explanation | At least 300 characters and contains `Exam tip:` |
| Multi-answer | Stem contains *Select two* or *Select three*, and the answer count matches |
| Uniqueness | `topic` unique, and the first 140 normalised stem characters unique |
| Diagrams | Every `diagram=` key exists in `diagrams.js`, all twelve keys are used, and each appears at least twice |
| Counts | 310 total, 282 standalone (69 / 47 / 36 / 82 / 48), 75 / 50 / 40 / 90 / 55 by domain, 7 per case |
| Mix | Multi-answer 4.2-5.8%, diagram 8.5-11.5%, easy/medium/hard within 3 points of 10/35/55, styles within 2.5 points of 65/15/10/5/5 |
| Tags | Every item carries at least one focus tag, and each tag has at least 12 items |
| Duplicates | No two items share the same stem-and-topic pair |

`--check` validates without writing; `--partial` allows an incomplete bank while authoring. `node tools/check-section.mjs sources/<file>` enforces the exact per-file quotas before a full compile.

## Cheat sheets

| File | Topic |
|---|---|
| `04-CHEAT-SHEET-IDENTITY.md` | Tenant and directory design, PHS / PTA / federation, Connect Sync versus Cloud Sync, Conditional Access, PIM, management groups, policy, RBAC, locks, monitoring and cost |
| `05-CHEAT-SHEET-COMPUTE.md` | Compute selection, VM and scale-set design, App Service, Functions, AKS, messaging, backup, Site Recovery and continuity patterns |
| `06-CHEAT-SHEET-NETWORKING.md` | Hub and spoke, Virtual WAN, peering, private endpoints and DNS, VPN, ExpressRoute, load balancing and network security |
| `07-CHEAT-SHEET-DATA.md` | Storage accounts, redundancy, blob tiers and protection, Azure Files, SQL, Cosmos DB, open-source databases and the analytics platform |
| `08-CHEAT-SHEET-SECURITY.md` | Zero Trust, identity security, network controls, Key Vault and encryption, Defender for Cloud, Sentinel and operational resilience |
| `09-CHEAT-SHEETS.html` | All five as one A4 print pack (`node tools\build-cheat-sheets.mjs`) |

## Confusion pairs covered explicitly

The bank, cheat sheets and diagrams deliberately test the pairs candidates most often mix up:

- Azure Policy versus RBAC versus resource locks
- Service endpoint versus private endpoint
- Load Balancer versus Application Gateway versus Front Door versus Traffic Manager
- Backup versus disaster recovery
- LRS versus ZRS versus GRS versus GZRS
- Managed identity versus service principal versus workload identity federation
- Key Vault RBAC versus access policy
- Azure Firewall versus NSG versus WAF
- Connect Sync versus Cloud Sync
- PHS versus PTA versus federation
- Availability set versus availability zone versus scale set
- Cosmos DB consistency levels
- DTU versus vCore and provisioned versus serverless
- Reservations versus savings plans
- Azure Blueprints versus template specs
- Zone redundancy versus geo-redundancy
- Warm standby versus pilot light versus backup and restore

## Sources

All facts were taken from the Microsoft Learn AZ-305 learning paths (course snapshot 2026-11): *Design identity, governance, and monitoring solutions*, *Design data storage solutions*, *Design business continuity solutions*, *Design infrastructure solutions*, and *Design security solutions*. Where a product has changed name or packaging, the kit follows the 2026-11 course text and flags the change in the explanation rather than the stem.
