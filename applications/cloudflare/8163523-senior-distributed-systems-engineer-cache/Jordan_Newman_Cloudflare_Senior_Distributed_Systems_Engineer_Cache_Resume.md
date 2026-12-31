# Jordan Newman

**Senior Distributed Systems Engineer | Cache, CDN, HTTP, Networking**

Marlboro, NJ | 347-739-4731 | phoem@mac.com | https://www.linkedin.com/in/jordan-newman-aa3b19b2/ | https://github.com/phoem

*Selected public repositories are available. The most significant engineering repositories are private; access is available upon request.*

## Summary

Distributed-systems and infrastructure engineer with more than 20 years designing, building, and operating production software systems. Architected a high-performance C/FreeBSD HTTP and caching data plane deployed across approximately 200 servers and supporting more than 150,000 concurrent connections within CDN infrastructure spanning approximately 3,000-4,000 servers, 10 locations, and more than 65 Gbps of peak traffic. Brings strong C proficiency, HTTP/TCP depth, asynchronous I/O, storage-efficiency, networking, production debugging, and reliability ownership; willing to work in Rust, with a merged Rust open-source contribution and current AI-assisted platform engineering.

## Technical Skills

- **Languages:** C, C++, Rust, Go, Python, TypeScript, JavaScript, Node.js, C#, Shell, Objective-C, PHP, Perl, Visual Basic
- **Distributed Systems:** High-performance data planes, concurrency, asynchronous I/O, shared memory, worker scheduling, descriptor passing, secure and resilient system design
- **HTTP and Caching:** HTTP semantics, persistent connections, chunked encoding, ETags, conditional requests, descriptor caching, gzip caching, request routing, authentication
- **Systems and Performance:** FreeBSD, Linux, `kqueue`, `sendfile()`, `SF_NODISKIO`, non-blocking I/O, GDB, Valgrind, Linux `perf`, CPU and disk-I/O analysis
- **Networking and Reliability:** TCP/IP, DNS, BGP4, CDN architecture, socket programming, packet capture, NetFlow, SNMP, DDoS mitigation, monitoring, health checks, telemetry
- **Platform Engineering:** Kubernetes, Terraform, Docker, Azure DevOps, GitHub Actions, CI/CD, deployment gates, security scanning, AI-assisted engineering
- **Data and APIs:** MySQL, SQLite, MultiValue/UniVerse, OAuth/OAuth2, web services, enterprise APIs and integrations

## Selected Cache and Distributed-Systems Highlights

- Architected and operated 24/7 hosting and CDN infrastructure spanning approximately 3,000-4,000 servers, 10 locations, multiple datacenters, and more than 65 Gbps of peak traffic.
- Designed and deployed PrimeHTTPD, a high-performance C/FreeBSD HTTP/CDN runtime, across approximately 200 production servers supporting more than 150,000 concurrent connections.
- Built event-driven connection handling, kernel-assisted zero-copy transfers, disk-I/O isolation, shared-memory worker telemetry, least-busy-worker scheduling, and open-file and compressed-content caches.
- Implemented HTTP persistent connections, chunked encoding, ETags, conditional requests, authentication, request routing, and operational configuration reloads.
- Built packet, DNS, NetFlow, health-check, monitoring, profiling, and DDoS systems to understand production behavior and continually improve reliability.
- Contributed a merged Rust Azure Key Vault provider to cachix/secretspec with multiple authentication modes, validation, tests, documentation, and maintainer-review fixes.
- Demonstrates clear technical writing, communication, and cross-team project leadership through architecture decisions, standards, documentation, mentoring, and platform support for about 12 teams.

## Selected Systems Projects

### PrimeHTTPD - High-Performance HTTP and Cache Data Plane

- Built a non-blocking server around one primary `kqueue` process, keeping latency-sensitive connection handling in the event loop while delegating blocking file and disk work to configurable I/O workers.
- Passed jobs, files, and client sockets through `sendmsg()` descriptor passing; shared worker state through `mmap()` and assigned work to the least-busy worker.
- Used `sendfile()`, `SF_NODISKIO`, `TCP_NODELAY`, `TCP_NOPUSH`, `O_NONBLOCK`, and FreeBSD HTTP accept filters to improve network and storage-I/O efficiency.
- Cached open descriptors and generated gzip content; implemented persistent connections, chunked encoding, ETags, conditional requests, authentication, wildcard/PCRE2 rewrites, and signal-driven reloads.

### Production Visibility, Security, and Reliability

- Built PrimeDump and PrimeDNSTop with libpcap for packet and DNS visibility, decoding Ethernet/IP/TCP/UDP/ICMPv6 and RFC 1035 DNS, ranking activity, detecting recursion attacks, and supporting IPFW mitigation.
- Built PrimeFlow for NetFlow v5 collection and PrimeBGP, a passive BGP4 speaker that processed route updates and maintained learned prefixes for policy-based rerouting.
- Designed production health-check and monitoring software, including `sitecheck`, `slugd`, and `php-seclogd`, for large multi-location infrastructure.
- Profiled and optimized CPU-intensive systems software with GDB, Valgrind, and Linux `perf`; diagnosed behavior across operating-system, storage, networking, and workload layers.

### Nexus - AI-Assisted Control Plane

- Design and build a local-first control plane with declarative multi-agent workflows, human approvals, default-deny tool permissions, layered knowledge, model routing, and auditable task execution.
- Built APIs, server-sent event delivery, SQLite-backed relational state, model-usage telemetry, provider health checks, and circuit breakers for observable, accountable automation.

## Professional Experience

### Advantive - Senior Development Specialist, APIs and Integrations
*Remote / Tampa Bay, FL | June 2022 - Present*

- Serve on the Architecture Team, contributing to technical decisions, engineering standards, shared libraries, platform direction, developer tooling, and documentation.
- Support about 12 teams with reusable Azure Pipelines, templates, deployment gates, and self-hosted runners that reduce manual work and enable quicker releases.
- Implement and improve Terraform, Kubernetes, Docker, CI/CD, security-scanning, and AI-assisted engineering workflows while remaining accountable for correctness and design quality.

### DDI Systems - Senior Development Specialist
*Manalapan, NJ | October 2021 - July 2022*

- Modernized legacy VB.NET components in C# and integrated Microsoft Office 365 SMTP OAuth for secure customer-facing workflows.

### ISPrime LLC - CEO
*Weehawken, NJ | March 2018 - December 2019*

- Led datacenter modernization, operational restructuring, and improvements to internally developed monitoring, security, and infrastructure platforms.

### DDI Systems - Computer Programmer
*Manalapan, NJ | April 2017 - March 2018*

- Built ERP integrations and automated order, catalog, image, SDS, SFTP, SellerCloud, Essendant, and MultiValue/UniVerse data workflows.

### Too Much Media LLC - Computer Programmer
*Morganville, NJ | January 2016 - April 2017*

- Developed real-time browser chat integrated with ticketing systems and implemented OAuth 2.0 authorization for protected sites.

### MFCXY, Inc. - Computer Programmer
*Chicago, IL | December 2014 - September 2015*

- Developed backend and Windows client features and middleware for cross-platform database migration.

### AJPM, LLC - Programmer / Owner
*New Jersey / Remote | November 2012 - December 2013*

- Built automated purchasing, inventory, repair, resale, and financial workflow software.

### ISPrime Inc. - CIO / Partner
*Weehawken, NJ | January 2001 - December 2014*

- Led major technical projects and as many as 10 employees, taking unclear problems through technical design, hands-on implementation, production operation, and long-term improvement.
- Architected and operated hosting, CDN, network, and datacenter infrastructure spanning approximately 3,000-4,000 servers, 10 locations, and more than 65 Gbps of peak traffic.
- Designed and built PrimeHTTPD and its networking core, I/O workers, scheduling protocol, shared-memory telemetry, kernel-assisted transfers, caches, authentication, routing, and HTTP features.
- Built DDoS defenses plus packet, DNS, BGP, NetFlow, monitoring, health-check, deployment, authentication, and security tooling for 24/7 production operations.
- Created technical documentation, trained most employees, mentored future technical leaders, and raised engineering standards across major projects.

### FatWallet.com - Systems Administrator
*Wisconsin / Remote | December 2000 - June 2001*

- Rebuilt production infrastructure to resolve performance and stability problems without customer-facing downtime and created automated availability and health alerting.

## Education

**Brookdale Community College** - Computer Science coursework; left during the first semester to pursue ISPrime full-time during rapid company growth.
