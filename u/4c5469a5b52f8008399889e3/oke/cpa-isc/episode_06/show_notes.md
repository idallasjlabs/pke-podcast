# Episode 6 Show Notes: Network Fundamentals and Architecture

## Episode Summary

In this episode, Professor Matilda Reyes walks through how networks move data and how they're secured. We cover the seven-layer Open Systems Interconnection (OSI) model and how security controls map to specific layers, the distinctions between Local Area Networks (LANs), Wide Area Networks (WANs), and Virtual Private Networks (VPNs), the difference between firewalls, Intrusion Detection Systems (IDS), and Intrusion Prevention Systems (IPS), and how network segmentation reduces the attack surface of critical systems.

**Gleim Study Unit:** 2.2 — Networks
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **The OSI model has seven layers:** Physical, Data Link, Network, Transport, Session, Presentation, Application — mnemonic: "Please Do Not Throw Sausage Pizza Away"
2. **Security controls map to specific OSI layers** — firewalls typically at Network/Transport, encryption at Presentation, application attacks target Application
3. **LAN, WAN, and VPN serve different purposes** — LAN is small/local, WAN connects LANs over distance, VPN provides secure (encrypted) access over a public network
4. **IDS detects and alerts (passive); IPS detects and blocks (active)** — the single most commonly tested distinction in this unit
5. **Network segmentation isolates critical systems** — limiting lateral movement and reducing attack surface even if another segment is compromised

## Key Concepts Explained

### The OSI Model — Seven Layers
| Layer # | Name | Function | Security Relevance |
|---------|------|----------|--------------------|
| 7 | Application | Interface applications use to access network services | Target of application-layer attacks (e.g., SQL injection) |
| 6 | Presentation | Formatting, translation, encryption | Encryption often applied here |
| 5 | Session | Manages sessions between devices | Session hijacking risks |
| 4 | Transport | End-to-end communication (TCP/UDP) | Firewalls often filter here (ports) |
| 3 | Network | Routing, logical addressing (IP) | Firewalls often filter here (IP addresses) |
| 2 | Data Link | Node-to-node transfer, MAC addresses | MAC spoofing risks |
| 1 | Physical | Raw bit transmission over physical media | Physical tampering/wiretapping risks |

### Network Types
| Type | Scope | Typical Use Case |
|------|-------|-------------------|
| **LAN (Local Area Network)** | Single building/campus | Office network |
| **WAN (Wide Area Network)** | Large geographic area | Connecting branch offices across cities/countries |
| **VPN (Virtual Private Network)** | Encrypted tunnel over a public network | Secure remote access; site-to-site or remote-access |

### Firewalls vs. IDS vs. IPS
| Device | Function | Control Type |
|--------|----------|---------------|
| **Firewall** | Monitors/controls traffic based on security rules | Preventive (rule-based barrier) |
| **IDS (Intrusion Detection System)** | Monitors traffic, alerts on suspicious activity | Detective (passive) |
| **IPS (Intrusion Prevention System)** | Monitors traffic, actively blocks threats | Preventive (active) |

### Network Segmentation
Dividing a network into isolated segments (via firewalls or Virtual Local Area Networks — VLANs) so a breach in one segment doesn't automatically expose the entire network. Critical systems (e.g., payment processing, financial reporting) are isolated from general user traffic to reduce attack surface and limit lateral movement.

## Exam Tips

- **"Blocked/prevented" = IPS; "flagged/alerted" = IDS** — the exam's favorite distinction in this unit
- Know the OSI layer order cold — "Please Do Not Throw Sausage Pizza Away" (Physical, Data Link, Network, Transport, Session, Presentation, Application)
- Site-to-site VPN connects two networks; remote-access VPN connects one user to a network — don't conflate them
- Signature-based automatic blocking = IPS, even if the scenario doesn't use the word "IPS" directly

## MCQ Practice Themes (Gleim SU 2.2)

1. OSI model layer identification — matching a function to its layer
2. LAN vs. WAN vs. VPN — use cases and defining characteristics
3. IDS vs. IPS vs. firewall — detection, prevention, and traffic control distinctions

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)](https://csrc.nist.gov/pubs/sp/800/94/final)
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls (SC Family)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 7:** Cloud Service and Deployment Models — IaaS, PaaS, SaaS, and the shared responsibility model (Gleim SU 2.3)
