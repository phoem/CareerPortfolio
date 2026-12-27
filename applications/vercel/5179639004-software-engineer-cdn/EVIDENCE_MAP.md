# Evidence Map - Vercel Software Engineer, CDN

## Positioning

The Backend / Infrastructure Engineer resume is the closest canonical base. Jordan's strongest fit is direct, hands-on CDN and web-server engineering: a custom C/FreeBSD HTTP/CDN runtime, production network and edge infrastructure, caching and storage-I/O optimization, DDoS defense, traffic analysis, observability, reliability, and long-term production ownership. Go is an established listed skill, but its depth and project context are not documented and must not be overstated.

## Requirement-to-Evidence Map

| Requirement | Class | Resume evidence | Supporting OKF concept | Metric or scope | Strength | Gap or action |
|---|---|---|---|---|---|---|
| 5+ years of relevant experience | Required | More than 20 years of systems, infrastructure, and production software work | [Career Timeline](../../../knowledge/Career_Timeline/README.md); [Programming Language Experience](../../../knowledge/Programming_Language_Experience/README.md) | ISPrime 2001-2014 plus later infrastructure and platform roles | Direct | Keep dates explicit in experience |
| Comfortable in Golang | Required | Go appears in established skills lists | [Programming Language Experience](../../../knowledge/Programming_Language_Experience/README.md) | Project depth and production context are not documented | Adjacent | List Go without a proficiency claim; ask Jordan for a project or usage context |
| Familiar with cloud services such as AWS or Google Cloud | Required | Hands-on AWS, GCP, and Azure experience | [Cloud Platform Experience](../../../knowledge/Cloud_Platform_Experience/README.md) | Direct qualitative experience; service-level scope unknown | Direct | Do not invent named cloud services or deployment scale |
| Web servers and network protocols | Required | PrimeHTTPD; TCP/IP, HTTP, DNS, BGP4, NetFlow, packet analysis | [PrimeHTTPD](../../../knowledge/PrimeHTTPD/README.md); [Network Infrastructure](../../../knowledge/Network_Infrastructure_Experience/README.md) | ~200 PrimeHTTPD servers; >150,000 concurrent connections | Direct | Lead with server/runtime architecture and protocol depth |
| Deep experience scaling high-performance systems | Required | Event-driven C/FreeBSD runtime and multi-location CDN platform | [PrimeHTTPD](../../../knowledge/PrimeHTTPD/README.md); [CDN Platform](../../../knowledge/CDN_Platform/README.md) | 3,000-4,000 servers; 10 locations; >65 Gbps peak traffic | Direct | Describe proven production scale without implying current managed-cloud scale |
| Protect the platform and customers from abuse | Required | DDoS detection, analysis, and mitigation plus packet and DNS tools | [DDoS Defense](../../../knowledge/DDoS_Defense/README.md); [PrimeDump](../../../knowledge/PrimeDump/README.md); [PrimeDNSTop](../../../knowledge/PrimeDNSTop/README.md) | Kept customer services online during attacks up to ~750,000 unique source IPs | Direct | Preserve the upper-bound and qualitative outcome |
| Experiment, challenge norms, and deliver secure, reliable systems | Required | Custom runtime, kernel modules, DDoS systems, health checks, and end-to-end technical ownership | [PrimeHTTPD](../../../knowledge/PrimeHTTPD/README.md); [ISPrime Technical Leadership](../../../knowledge/ISPrime_Technical_Leadership/README.md); [Production Health Monitoring](../../../knowledge/Production_Health_Monitoring/README.md) | Long-term 24/7 production ownership | Direct | Use concrete systems instead of personality claims |
| Terraform and Kubernetes | Preferred | Current professional platform and delivery workflows | [Advantive Role](../../../knowledge/Advantive_Role/README.md); [Container Runtime Experience](../../../knowledge/Container_Runtime_Experience/README.md) | Cross-team qualitative scope | Direct for workflows; adjacent for runtime/control-plane depth | Do not claim scheduler or control-plane engineering |
| React | Preferred | Nexus React/Tailwind operations interface | [Nexus](../../../knowledge/Nexus_AI_Harness/README.md) | Implemented personal project; external adoption unknown | Direct | Keep project status explicit |
| Lua and Next.js | Preferred | None documented | - | - | Missing | Do not claim |
| Design, code, and debug production systems | Responsibility | PrimeHTTPD, CDN platform, packet/DNS tools, monitoring, deployment, and incident diagnosis | [CDN Platform](../../../knowledge/CDN_Platform/README.md); [Performance Profiling](../../../knowledge/Performance_Profiling_Experience/README.md) | 24/7 customer-facing systems | Direct | Emphasize hands-on implementation and production debugging |
| Deploying, routing, and serving across edge infrastructure | Responsibility | HTTP/CDN serving plus BGP, anycast DNS, GeoDNS, peering, and private inter-PoP fiber | [CDN Platform](../../../knowledge/CDN_Platform/README.md); [Network Infrastructure](../../../knowledge/Network_Infrastructure_Experience/README.md) | 10 CDN locations and multiple datacenters | Direct at platform level | Use "helped design and operate" for network mechanisms whose individual ownership is not documented |
| Storage, caching, and edge services | Responsibility | `sendfile()`, `SF_NODISKIO`, descriptor/gzip caches, ETags, conditional requests, disk-I/O workers | [PrimeHTTPD](../../../knowledge/PrimeHTTPD/README.md) | Production runtime on ~200 servers | Direct | Do not claim undocumented CDN content placement or invalidation architecture |
| TLS termination | Contextual responsibility | No specific TLS-termination implementation documented | - | - | Missing | Do not claim |
| Tooling, automation, availability, and reliability | Responsibility | Monitoring, health checks, deployment tooling, reusable pipelines, and operational systems | [Production Health Monitoring](../../../knowledge/Production_Health_Monitoring/README.md); [Advantive Role](../../../knowledge/Advantive_Role/README.md) | 24/7 CDN operations; current pipelines support ~12 teams | Direct | Exact availability and productivity measures are unavailable |
| Interest in petabyte and billion-request scale | Contextual signal | Proven large-scale CDN work and explicit motivation for larger edge challenges | [CDN Platform](../../../knowledge/CDN_Platform/README.md) | >65 Gbps and >150,000 concurrent connections; no petabyte/billion-request claim | Adjacent | State motivation, not experience at the posting's scale |

## Highest-Value Evidence

1. Production CDN platform spanning approximately 3,000-4,000 servers, 10 locations, and more than 65 Gbps peak traffic.
2. PrimeHTTPD deployed across approximately 200 servers and supporting more than 150,000 concurrent connections.
3. Event-driven `kqueue` networking, `sendfile()`/`SF_NODISKIO`, descriptor passing, shared-memory worker state, and caching.
4. DDoS defenses that kept customer services online during attacks involving up to approximately 750,000 unique source IP addresses.
5. BGP4, multi-provider transit, direct and exchange peering, private inter-PoP fiber, anycast DNS, GeoDNS, NetFlow, packet analysis, and DNS monitoring.
6. Current Terraform, Kubernetes, Docker, CI/CD, and React experience.

## Open Evidence Questions

- Where has Jordan used Go, what did he build, and was that code used in production?
- Which AWS, GCP, and Azure services did Jordan personally use?
- Did Jordan implement or operate TLS termination, certificate automation, or HTTPS edge routing?
- Has Jordan used Lua or Next.js in any project?
- Are request-volume, cache-hit, latency, availability, or data-served measurements available for the CDN platform?
