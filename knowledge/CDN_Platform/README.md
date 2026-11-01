---
type: Infrastructure Platform
title: CDN Platform
description: Production hosting and content-delivery platform spanning thousands of servers, multiple locations, and custom systems software.
tags: [cdn, distributed-systems, infrastructure, freebsd, networking, reliability]
generated:
  by: human/jordan-newman
  at: 2026-08-02T00:00:00Z
status: partial
owner: Jordan Newman
evidence_status: confirmed
deployment: Approximately 3,000-4,000 servers, 10 CDN locations, multiple datacenters, and more than 65 Gbps peak traffic.
---

# CDN Platform

## Summary

Jordan Newman architected and operated a production hosting and content-delivery platform spanning approximately 3,000-4,000 servers, 10 CDN locations, multiple datacenters, and more than 65 Gbps of peak traffic.

## Personal Ownership

Jordan built the custom HTTP/CDN serving software and substantial supporting infrastructure software, and held architectural and operational responsibility for the platform.

## Confirmed Components

- [PrimeHTTPD](/PrimeHTTPD/README.md), a high-performance FreeBSD HTTP/CDN server;
- [VirtualDir](/VirtualDir/README.md), a FreeBSD kernel pathname-virtualization module;
- [PrimeDump](/PrimeDump/README.md), packet-analysis tooling;
- [PrimeDNSTop](/PrimeDNSTop/README.md), DNS-monitoring tooling;
- [DDoS detection and mitigation software](/DDoS_Defense/README.md);
- monitoring, telemetry, authentication, security, deployment, and infrastructure-management systems.
- Personally developed health-check and monitoring systems including `sitecheck`, `slugd`, and `php-seclogd`.

## Production Context

- approximately 3,000-4,000 servers across the broader infrastructure;
- approximately 10 CDN locations;
- more than 65 Gbps peak traffic;
- approximately 200 PrimeHTTPD production servers;
- more than 150,000 concurrent PrimeHTTPD connections;
- 24/7 customer-facing production workloads.

## Network and Traffic Steering

- The platform used BGP with multiple upstream transit providers.
- Points of presence were interconnected through privately lit dark fiber.
- The network maintained direct peering relationships and peering through internet exchanges.
- CDN traffic steering used anycast DNS and GeoDNS during different periods.

## Evidence Quality

- Infrastructure counts and location counts are estimates and must remain approximate in downstream artifacts.
- Peak traffic exceeding 65 Gbps and more than 150,000 concurrent PrimeHTTPD connections are confirmed resume-safe scale statements.
- Personal ownership is confirmed separately from the platform-wide scale claims.
- The network and DNS traffic-steering mechanisms were directly confirmed by Jordan on 2026-08-02 as platform-level capabilities. Individual policy ownership, software ownership, automation, and failover behavior remain open.
- Jordan directly confirmed personal authorship and production use of numerous health-check and monitoring systems on 2026-08-02; the deployment footprint and interaction with traffic steering remain open.

## Open Questions

- exact CDN caching and content-placement architecture;
- content replication and invalidation workflow;
- exact division of traffic steering between anycast DNS and GeoDNS, including selection algorithms, health inputs, failover, and operational ownership;
- deployment and rollback design;
- per-location topology and capacity;
- exact PrimeHTTPD CDN features and request lifecycle.
