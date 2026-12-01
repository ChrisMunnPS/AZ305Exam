<div align="center">

# AZ-305 Exam Simulator

### Designing Microsoft Azure Infrastructure Solutions - 310 questions - 4 case studies - runs entirely in the browser

[![Live site](https://img.shields.io/badge/%E2%96%B6%20Take%20the%20exam-chrismunnps.github.io-0f766e?style=for-the-badge)](https://chrismunnps.github.io/exam-sim/az-305/)
[![Questions](https://img.shields.io/badge/questions-310-2563eb?style=for-the-badge)](#-question-bank)
[![Pass mark](https://img.shields.io/badge/pass%20mark-700%20%2F%201000-7c3aed?style=for-the-badge)](#-scoring-and-review)
[![No account](https://img.shields.io/badge/signup-not%20required-16a34a?style=for-the-badge)](#-privacy)

**Live exam: https://chrismunnps.github.io/exam-sim/az-305/**

</div>

---

## Executive summary

A free, full-length practice exam for **Exam AZ-305: Designing Microsoft Azure Infrastructure Solutions**, built from the Microsoft Learn AZ-305 learning paths. It recreates the sitting closely enough to be useful: a weighted 55-question draw, a 120-minute clock, scaled scoring against the 700 pass mark, four multi-question case studies, and twelve architecture diagrams used by thirty-one items.

The bank is **310 questions** split across the five skills-measured domains: identity, governance and monitoring; data storage; business continuity; infrastructure; and security. It deliberately over-covers the decisions architects get wrong - policy versus RBAC versus locks, service endpoints versus private endpoints, Load Balancer versus Application Gateway versus Front Door versus Traffic Manager, backup versus disaster recovery, LRS versus ZRS versus GRS versus GZRS, managed identity versus service principal, Key Vault RBAC versus access policy, and zone redundancy versus geo-redundancy.

Everything runs client-side. There is no account, no install, no server, no analytics, and no network call after the page loads - scores and review history stay in the visitor's own browser.

The same seven files power both the repository and the live site, so what you test locally is exactly what is published:

> **Live site: https://chrismunnps.github.io/exam-sim/az-305/**
> Served by GitHub Pages from the portfolio repo's `exam-sim/az-305/` folder - the same seven runtime files in this repository are the deployed build.

It is an independent study tool. It is not affiliated with, endorsed by, or connected to Microsoft.

---

## Why this one is different

**It behaves like the real exam.** Fifty-five questions drawn by domain weight (14 / 9 / 6 / 17 / 9), 131 seconds each, a running clock, flag-for-review, a question palette, and submit-on-timeout. No practice-mode shortcuts unless you ask for them.

**Explanations teach the decision.** Every item carries a rationale, a note on why each distractor fails, an exam tip, and the Microsoft Learn module and unit it came from.

**Four case studies.** Twenty-eight questions hang off shared scenarios - Contoso's global retail platform, Fabrikam's two-tenant merger, Tailwind's PCI DSS payment estate, and Woodgrove's hybrid manufacturing footprint - so you practise holding context across a case, the way the real exam does.

**Architecture you can actually see.** Twelve inline SVG diagrams cover hub and spoke, global web ingress, hybrid connectivity, multi-region design, private connectivity, a secure application, identity architecture, storage redundancy, the governance hierarchy, traffic distribution, the data platform, and Zero Trust. Every diagram item also restates the figure in prose, so it survives a broken image or a screen reader.

**Multi-answer items are all-or-nothing.** Sixteen *Select two* and *Select three* questions are graded exactly as strictly as the exam grades them.

**Nine ways to drill.** Full 55, one drill per domain, six cross-domain focus drills (architecture, security, networking, cost, governance, continuity), Quick 10, and a seven-question drill for each case.

**A spaced-review queue.** Wrong answers come back on a schedule instead of disappearing, so weak areas get revisited without re-running whole exams.

**Light and dark themes.** A top-bar switch, remembered per browser, following the OS until you choose. Printing always forces black-on-white.

**Keyboard-first.** `A`-`D` to answer, arrows to navigate, `F` to flag, plus a visible focus ring and a skip link.

**Genuinely offline.** Double-click the page and it works with the network unplugged. No bundler, no local server, no runtime dependencies.

---

## Exam at a glance

| | |
|---|---|
| **Certification** | Microsoft Certified: Azure Solutions Architect Expert |
| **Exam** | AZ-305 - Designing Microsoft Azure Infrastructure Solutions |
| **Questions in bank** | 310 (282 standalone + 28 case-study) |
| **Default attempt** | 55 questions, weighted by domain |
| **Time limit** | 131 seconds per question - 120 minutes for the default draw |
| **Passing score** | 700 / 1,000 (scaled from percentage correct) |
| **Review** | Every question after submission, with explanations and sources |
| **Prerequisites** | A browser. That is the whole list. |

---

## Question bank

| Domain | Bank | Standalone | Case items | Weight | 55-question draw | IDs |
|---|---:|---:|---:|---|---:|---|
| Design identity, governance, and monitoring solutions | 75 | 67 | 8 | 25-30% | 14 | Q1-Q69 except Q5, Q14, plus Q283, Q288-Q294 |
| Design data storage solutions | 50 | 47 | 3 | 15-20% | 9 | Q70-Q116, Q284-Q285, Q310 |
| Design business continuity solutions | 40 | 36 | 4 | 10-15% | 6 | Q117-Q152, Q302-Q303, Q308-Q309 |
| Design infrastructure solutions | 90 | 84 | 6 | 30-35% | 17 | Q5, Q14, Q153-Q234, Q286-Q287, Q304-Q307 |
| Design security solutions | 55 | 48 | 7 | 15-20% | 9 | Q235-Q282, Q295-Q301 |
| **Total** | **310** | **282** | **28** | | **55** | |

The official ranges overlap and sum to 95-120%, so the draw is allocated to keep every domain inside its published range at 55 questions. The draw is deterministic per domain, so every full attempt contains 14 / 9 / 6 / 17 / 9 questions and no domain can be starved by chance. Case-study items are counted inside their primary domain.

**Question mix:** 40 easy (12.9%) - 101 medium (32.6%) - 169 hard (54.5%) - 16 multi-answer (5.2%) - 31 diagram-based (10.0%) - 201 scenario (64.8%) - 46 architecture (14.8%) - 16 trade-off (5.2%).

### Case studies

| Case | Questions | Scenario |
|---|---|---|
| Contoso Global Retail Platform | Q283-Q289 | 25 million customers in 60 countries, three regions, inconsistent subscriptions, global low-latency storefront, regional failover, social sign-in and a read-heavy catalogue |
| Fabrikam Enterprise Merger | Q290-Q296 | Two Entra tenants, 12,000 and 1,800 users, shared applications during transition, separate help desks and security operations, central visibility without an immediate tenant merge |
| Tailwind Financial Services | Q297-Q303 | PCI DSS payment platform, FIPS 140-2 Level 3 key protection, private database paths, continuous compliance evidence, automated containment, 15-minute RPO and one-hour RTO |
| Woodgrove Global Manufacturing | Q304-Q310 | 80 sites, on-premises shop-floor systems, ERP moving to Azure across two regions, unreliable internet, private administration and branch file services |

### Diagrams

| Key | Figure | Items |
|---|---|---|
| `identity-architecture` | Entra ID, hybrid sync, Conditional Access, PIM and workload identities | 4 |
| `storage-redundancy` | LRS, ZRS, GRS and GZRS copy placement | 3 |
| `multi-region` | Primary and secondary regions, replication and failover | 3 |
| `global-web` | Global entry point, regional web tiers and failover paths | 3 |
| `secure-app` | Layered ingress, WAF, application tier, private data tier and Key Vault | 3 |
| `hybrid-connectivity` | ExpressRoute and VPN paths with redundant gateways | 3 |
| `hub-spoke` | Hub with shared firewall, gateway and DNS, peered spokes and inspection routes | 2 |
| `private-connectivity` | Private endpoint, private DNS zone and hybrid resolution | 2 |
| `governance-hierarchy` | Tenant root, management groups, subscriptions and policy inheritance | 2 |
| `traffic-distribution` | Front Door, Application Gateway, Load Balancer and Traffic Manager | 2 |
| `data-platform` | Transactional store, ingestion, lakehouse zones and serving layer | 2 |
| `zero-trust` | Identity, device, network, data and monitoring controls | 2 |

---

## Cheat sheets

Five one-page A4 sheets, written from the same course snapshot as the bank:

| Sheet | Covers |
|---|---|
| `04-CHEAT-SHEET-IDENTITY.md` | Tenant and directory design, PHS / PTA / federation, Connect Sync versus Cloud Sync, Conditional Access, PIM, management groups, policy, RBAC, locks, monitoring and cost |
| `05-CHEAT-SHEET-COMPUTE.md` | Compute selection, VM and scale-set design, App Service, Functions, AKS, messaging, backup, Site Recovery and continuity patterns |
| `06-CHEAT-SHEET-NETWORKING.md` | Hub and spoke, Virtual WAN, peering, private endpoints and DNS, VPN, ExpressRoute, load balancing and network security |
| `07-CHEAT-SHEET-DATA.md` | Storage accounts, redundancy, blob tiers and protection, Azure Files, SQL, Cosmos DB, open-source databases and the analytics platform |
| `08-CHEAT-SHEET-SECURITY.md` | Zero Trust, identity security, network controls, Key Vault and encryption, Defender for Cloud, Sentinel and operational resilience |

`09-CHEAT-SHEETS.html` bundles all five into a print pack - open it, press **Print all five sheets**, and each sheet lands on its own A4 page with no reflow.

---

## Run it locally

**The short version:** download the repository and double-click `index.html`.

```text
index.html        - page shell, theme bootstrap
exam.config.js    - pass mark, domains, weights, timer, focus drills
questions.js      - 310 compiled questions (the whole bank)
diagrams.js       - 12 inline SVG diagrams
app.js            - exam engine
styles.css        - shared theme, light + dark
az-loader.js      - data bootstrap and zero-setup fallback
```

No `npm install`. No build step. No web server. The page opens from `file://`, reads the compiled bank through a plain `<script>` tag, and starts.

> **Why not Markdown at runtime?** A double-clicked page is not allowed to `fetch` other local files - that rule applies to every `file://` URL. Compiling the Markdown into `questions.js` once is what makes the offline copy work with no setup prompt.

If you only want to check the bank without opening the UI, run `node tools\build-questions.mjs --check` from the authoring kit.

---

## Scoring and review

**Scaled score.** `round(correct / total * 1000)` - the same shape Microsoft uses in the score report. Thirty-nine out of fifty-five is a pass.

**Passing feels like passing.** Clearing 700 adds a five-second fireworks overlay to the score report. It is skipped automatically when the operating system asks for reduced motion, and never appears in print.

**Review everything.** After submitting, filter by all / incorrect / flagged / unanswered. Each item shows your answer, the correct answer, the full explanation, the distractor notes, the exam tip, and the source module.

**Section breakdown.** The score report charts all five domains, marks the 700 line on each bar, and links straight into the filtered review for that section.

**Print or save.** "Print full review" and "Print score report" produce clean paper layouts with the light palette forced, so a dark-mode session still prints readable black text.

**Resume safe.** An in-progress attempt is saved on every change. Close the tab, come back, and the clock and answers are where you left them.

---

## Privacy

Everything is local. The simulator writes four keys to `localStorage` and nothing else:

| Key | Holds |
|---|---|
| `az305-sim:attempt` | The in-progress attempt, for resume |
| `az305-sim:settings` | Draw size, timer, instant-feedback preference |
| `az305-sim:srs` | Spaced-review scheduling data |
| `az305-sim:theme` | Light or dark choice |

No cookies, no requests to third parties, no telemetry. Clearing site data for the page resets the simulator completely.

---

## Accessibility

- Full keyboard operation, including `A`-`D` answer keys and arrow navigation.
- Semantic landmarks, a skip link, and a polite live region for toasts.
- Visible focus rings and readable contrast in both themes.
- `prefers-reduced-motion` disables the fireworks and shortens transitions.
- Diagrams are hidden from assistive technology; every diagram question restates the figure in prose.

---

## Sources

Written from the five AZ-305 learning-path modules (course snapshot 2026-11): *Design identity, governance, and monitoring solutions*, *Design data storage solutions*, *Design business continuity solutions*, *Design infrastructure solutions*, and *Design security solutions*. Where a product has changed name or packaging, the kit follows the 2026-11 course text and flags the change in the explanation rather than the stem. Verify current behaviour on Microsoft Learn before the exam.
