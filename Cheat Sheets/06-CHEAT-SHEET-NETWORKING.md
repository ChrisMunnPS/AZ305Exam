# AZ-305 cheat sheet 3/5 - Networking and connectivity

*One page. Facts snapshot 2026-11; verify current behaviour on Microsoft Learn before the exam.*

## Topology

| Pattern | Use | Key rule |
|---|---|---|
| Hub and spoke | Shared firewall, DNS, Bastion and gateways in a hub | Peering is non-transitive; spokes need routes or gateway transit |
| Virtual WAN | Many branches, sites and regions with managed routing | Secured hub for firewall and routing intent |
| Flat virtual network | Small estate or tightly coupled workloads | Watch subnet and quota limits |
| Separate VNets per environment | Isolation and delegated administration | Plan address space to avoid overlap |

- Peering connects two VNets with low latency over the Microsoft backbone. It does not transit a third VNet unless you add a gateway, firewall or route server.
- Gateway transit lets spokes use the hub VPN or ExpressRoute gateway. Allow forwarded traffic and use user-defined routes for inspection.
- Plan address space so on-premises, hub, spokes and future regions never overlap. Overlap blocks peering and hybrid connectivity.
- Azure Virtual Network Manager can group VNets and apply connectivity and security configuration at scale.

## Private access and name resolution

| Option | Traffic path | Source IP seen by service | Use |
|---|---|---|---|
| Service endpoint | Azure backbone | Virtual network private IP | Simple access to PaaS; service firewall still applies |
| Private endpoint | Private IP in your subnet | Private endpoint IP | Full private access and no public exposure |
| Private Link service | Private endpoint in consumer VNet | Consumer private IP | Publish your own service privately |

- Private endpoints need private DNS. Link the private DNS zone to every VNet that must resolve the service, including on-premises through a DNS resolver or conditional forwarder.
- Disable public network access on PaaS services when private endpoints are the design.
- Azure DNS hosts public zones. Private DNS zones resolve inside linked VNets. Azure DNS Private Resolver supports inbound and outbound forwarding for hybrid name resolution.
- Avoid hard-coded IP addresses. Use service tags, private DNS and application security groups.

## Hybrid connectivity

- VPN Gateway: route-based is preferred. Support active-active, BGP, point-to-site and VNet-to-VNet. Policy-based is legacy and less flexible.
- ExpressRoute: dedicated private connectivity through a provider. Private peering reaches VNets; Microsoft peering reaches Microsoft services. Use two circuits in diverse peering locations for resilience.
- ExpressRoute FastPath improves data-path performance for supported scenarios. Global Reach connects ExpressRoute circuits across regions.
- ExpressRoute plus VPN failover gives diverse paths. Test failover and routing preference.
- Virtual WAN combines VPN, ExpressRoute and SD-WAN into a managed hub topology.
- Latency-sensitive designs may need ExpressRoute, proximity placement, accelerated networking or local caching. Measure before committing.

## Load balancing and traffic distribution

| Service | Layer | Scope | Best at |
|---|---|---|---|
| Azure Load Balancer | Layer 4 | Regional | TCP and UDP, internal or public, HA ports |
| Application Gateway | Layer 7 | Regional | HTTP routing, TLS termination, WAF, autoscale |
| Azure Front Door | Layer 7 | Global | Anycast edge, CDN, WAF, origin failover |
| Traffic Manager | DNS | Global | Priority, weighted, performance or geographic routing |
| Azure CDN | HTTP edge | Global | Static and cacheable content |

- Front Door plus Application Gateway is a common global and regional pair. Traffic Manager chooses an endpoint by DNS; it does not proxy the data path.
- Use health probes and avoid a single load balancer in one zone. Zone-redundant front ends where the service supports them.
- Sticky sessions belong at the application layer. Prefer stateless services and external session state.

## Security and routing

- Network security groups are stateful allow or deny rules evaluated by priority on subnets and NICs. Default rules allow virtual network and Azure load balancer traffic and deny inbound internet.
- Azure Firewall is a managed stateful firewall with FQDN filtering, threat intelligence, DNAT and forced tunnelling. Premium adds IDPS and TLS inspection.
- Web Application Firewall protects HTTP workloads from OWASP, bot and custom-rule attacks. It runs on Application Gateway or Front Door.
- DDoS Protection Standard adds adaptive tuning, attack analytics and cost protection. Network DDoS Protection is the baseline.
- Azure Bastion provides browser or native-client RDP and SSH without public IPs on VMs. Choose the SKU for scale, custom ports and peering support.
- User-defined routes override system routes. Next hops include virtual appliance, virtual network gateway, internet or none. Use route server for BGP with NVAs.
- Force tunnelling sends internet-bound traffic to on-premises. It increases latency and firewall load; design the return path.

## Design checks

- Every subnet that hosts workloads needs a route plan, an NSG plan and a DNS plan.
- Every hybrid path needs redundancy, a failover test and a documented routing preference.
- Every private endpoint needs a matching private DNS zone link and a public-access decision.
- Every global endpoint needs health probes, a failover method and a cache strategy.
- Use Network Watcher, Connection Monitor and NSG flow logs to prove the design works after deployment.

## Exam tips

- Peering is not transitive. This is the most common networking design trap.
- Service endpoints keep traffic on the Azure backbone but do not give a private IP. Private endpoints do.
- Application Gateway is regional; Front Door is global. Traffic Manager is DNS-only.
- ExpressRoute does not automatically provide internet access. Add a path for general internet egress.
- Private DNS is part of the private-endpoint design, not an afterthought.
