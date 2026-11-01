---
type: Professional Experience Evidence
title: DDoS Detection and Mitigation
description: DDoS detection, analysis, and mitigation work at ISPRIME, including attacks involving up to approximately 750,000 unique source IP addresses.
tags: [isprime, ddos, security, networking, mitigation, reliability]
generated:
  by: agent/claude-opus-5-5
  at: 2026-11-01T00:00:00Z
verified:
  - by: human/jordan-newman
    at: 2026-11-01T00:00:00Z
status: partial
owner: Jordan Newman
evidence_status: confirmed
---

# DDoS Detection and Mitigation

## Summary

At ISPRIME, Jordan built DDoS detection, analysis, and mitigation software for the production [CDN Platform](../CDN_Platform/README.md). The largest single attack he defended against involved up to approximately 750,000 unique source IP addresses. The platform continued serving customers through these attacks.

## Personal Ownership

- Jordan built the DDoS detection and mitigation software and the supporting packet and DNS analysis tools.
- Related tools include [PrimeDump](../PrimeDump/README.md) for packet-level analysis with IPFW integration, [PrimeDNSTop](../PrimeDNSTop/README.md) for DNS recursion-attack analysis, and [PrimeFlow](../PrimeFlow/README.md) for NetFlow v5 collection.

## Attack Scale and Composition

- The largest single attack involved up to approximately 750,000 unique source IP addresses.
- Jordan's own tools measured the figure during the attack.
- Across the attacks Jordan defended against, some used compromised hosts (botnets) and others used misconfigured hosts, such as reflection or amplification through open services.

## Outcome

- The platform kept serving customers through the attacks.

## Evidence Quality

- Jordan directly confirmed the figure, the unique-source-IP meaning, the tool-based measurement, the mix of compromised and misconfigured hosts, and the service outcome on 2026-11-01.
- The 750,000 figure is an upper bound for a single attack. It must not be described as the total across multiple attacks or as an estimate of botnet size.
- The mix of compromised and misconfigured hosts applies across attacks. The composition of the single largest attack is not documented, so "compromised or misconfigured hosts" is the accurate combined wording.
- Not documented yet: which tool produced the count, the attack date, the attack vector of the largest event, peak bandwidth or packet rate, and the specific mitigation mechanics. Examples of mechanics are IPFW rules, upstream filtering, BGP-based rerouting, and DNS changes.
- "Kept serving customers" is a confirmed qualitative outcome. No availability percentage or downtime measurement is documented, and it must not be expanded into a claim of zero impact for every customer.

## Resume-Ready Descriptions

- Built packet and DNS analysis systems and DDoS defenses that kept customer services online during attacks involving up to approximately 750,000 compromised or misconfigured hosts.
- Developed DDoS detection and mitigation tooling that measured and withstood a single attack from up to approximately 750,000 unique source IP addresses.

## Related Concepts

- [CDN Platform](../CDN_Platform/README.md)
- [Network Infrastructure and Datacenter Operations](../Network_Infrastructure_Experience/README.md)
- [PrimeDump](../PrimeDump/README.md)
- [PrimeDNSTop](../PrimeDNSTop/README.md)
- [PrimeBGP](../PrimeBGP/README.md)

## Open Questions

- Which tool produced the 750,000 count?
- When did the largest attack occur, and what vector did it use?
- What peak bandwidth or packet rate did the largest attack reach?
- Which mitigation mechanisms were used, and which did Jordan personally implement?
