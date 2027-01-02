# Episode 6 Cheat Sheet: Network Fundamentals and Architecture

## The OSI Model — Know Cold

| # | Layer | Function | Memory Cue |
|---|-------|----------|------------|
| 7 | Application | Interface for applications to access network services | **A**way |
| 6 | Presentation | Formatting, translation, encryption | **P**izza |
| 5 | Session | Manages sessions between devices | **S**ausage |
| 4 | Transport | End-to-end communication (TCP/UDP) | **T**hrow |
| 3 | Network | Routing, logical (IP) addressing | **N**ot |
| 2 | Data Link | Node-to-node transfer, MAC addresses | **D**o |
| 1 | Physical | Raw bit transmission | **P**lease |

> **Mnemonic (bottom to top):** "Please Do Not Throw Sausage Pizza Away" = Physical, Data Link, Network, Transport, Session, Presentation, Application

## Quick Reference

### Network Types
| Type | Scope | Key Feature |
|------|-------|-------------|
| LAN | Single building/campus | Owned/managed by one organization |
| WAN | Large geographic area | Connects multiple LANs; often uses third-party carriers |
| VPN (site-to-site) | Network-to-network | Encrypted tunnel connecting two networks |
| VPN (remote-access) | User-to-network | Encrypted tunnel for a single remote user |

### Firewall vs. IDS vs. IPS
| Device | Detects? | Blocks? | Control Type |
|--------|:--------:|:-------:|---------------|
| Firewall | Rule-based filtering | ✅ Yes (by rule) | Preventive |
| IDS | ✅ Yes | ❌ No — alerts only | Detective |
| IPS | ✅ Yes | ✅ Yes — active blocking | Preventive |

> **Memory trick:** IDS = "I Detect, Sound the alarm." IPS = "I Prevent, Stop it."

### Network Segmentation
| Concept | Definition |
|---------|-----------|
| Segmentation | Dividing a network into isolated segments |
| VLAN (Virtual Local Area Network) | Logical segmentation within a physical network |
| Benefit | Limits lateral movement; reduces attack surface of critical systems |

## OSI Layer ↔ Security Control Map (Exam-Favorite Cross-Reference)

| OSI Layer | Common Control/Concept |
|-----------|-------------------------|
| Application (7) | Application-layer attacks (SQL injection, XSS); web application firewalls |
| Presentation (6) | Encryption/decryption |
| Session (5) | Session management, session hijacking risk |
| Transport (4) | Firewall port filtering, TCP/UDP |
| Network (3) | Firewall IP filtering, routing, IP addressing |
| Data Link (2) | MAC addresses, MAC spoofing |
| Physical (1) | Cabling, physical tampering/wiretapping |

## Exam Traps to Avoid

1. **"IDS blocks traffic"** → WRONG. IDS only detects and alerts; it never blocks.
2. **"WAN and the internet are the same thing"** → WRONG. The internet is a (very large) WAN, but not all WANs are the public internet — many are private, carrier-provided connections.
3. **"A VPN alone is network segmentation"** → WRONG. A VPN secures a connection; segmentation divides a network into isolated zones. They solve different problems.
4. **"Firewalls always filter by attack signature"** → WRONG. Traditional firewalls filter by rules (IP/port); signature-based detection and automatic blocking is characteristic of an IPS.
5. **Site-to-site vs. remote-access VPN confusion** → Site-to-site = network-to-network; remote-access = single user-to-network.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| OSI | Open Systems Interconnection |
| LAN | Local Area Network |
| WAN | Wide Area Network |
| VPN | Virtual Private Network |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| VLAN | Virtual Local Area Network |
| MAC | Media Access Control |
| IP | Internet Protocol |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |

## Homework: Gleim SU 2.2 MCQ Focus Areas

1. Match a described network function to its OSI layer
2. Distinguish LAN, WAN, site-to-site VPN, and remote-access VPN by use case
3. Distinguish firewall, IDS, and IPS by detection/blocking behavior
