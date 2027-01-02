---
topic: "CPA ISC — Information Systems and Controls"
episode: 6
bloom_levels: [remember, understand, apply, analyze]
prerequisites: ["Episode 5: IT Infrastructure — Hardware, Software, and Cloud Computing"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "2.2"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 6 Curriculum: Network Fundamentals and Architecture

## Episode Overview
**Title:** "CPA ISC Episode 6: Network Fundamentals and Architecture"
**Duration:** 20-25 minutes
**Series:** ISC IT Infrastructure & Networks (Series 2 of 6, Episode 6)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 2.2 — Networks
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 5: IT Infrastructure — understanding of hardware, the software stack, and cloud computing basics
- No prior networking coursework required

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the seven layers of the Open Systems Interconnection (OSI) model
- **LO2:** Identify firewalls, intrusion detection systems (IDS), and intrusion prevention systems (IPS)

### Understand (Comprehension)
- **LO3:** Explain the OSI model layers and their relevance to network security
- **LO4:** Distinguish Local Area Networks (LANs), Wide Area Networks (WANs), and Virtual Private Networks (VPNs) and their use cases

### Apply (Application)
- **LO5:** Explain how network segmentation reduces the attack surface of critical systems
- **LO6:** Apply network security concepts to a CPA exam-style scenario identifying appropriate controls

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "How Does a Click Become Data on a Screen?"
- Brief callback to Episode 5's infrastructure discussion — now that we know what infrastructure exists, how does it actually talk to itself?
- The question every ISC candidate must answer: when a user clicks a button, what invisible journey does that request take before a response comes back?
- Set up the tension: the exam doesn't just want you to know networks exist — it wants you to know the layers a message passes through, and where security controls sit within them

### 2. Foundation (5-6 minutes)
**The OSI Model — Seven Layers**
- Define the Open Systems Interconnection (OSI) model — a conceptual framework describing how data moves through a network in seven distinct layers
- The seven layers, bottom to top: Physical, Data Link, Network, Transport, Session, Presentation, Application
- Physical layer: raw bit transmission over physical media (cables, radio signals)
- Data Link layer: node-to-node data transfer, error detection, MAC (Media Access Control) addresses
- Network layer: routing and logical addressing (IP addresses)
- Transport layer: end-to-end communication, reliability (TCP), and speed (UDP)
- Session, Presentation, and Application layers: managing sessions, formatting/encryption of data, and the interface applications use to access network services
- Why the OSI model matters for the exam: network security controls map to specific layers — firewalls often operate at Network/Transport layers; encryption often at Presentation; application-layer attacks target the top layer

### 3. Deep Dive (8-9 minutes)
**Network Types and Security Devices**
- Local Area Network (LAN): a network confined to a small geographic area (single building or campus), typically owned and managed by one organization
- Wide Area Network (WAN): a network spanning a large geographic area, often connecting multiple LANs across cities, states, or countries, frequently using third-party telecommunications carriers
- Virtual Private Network (VPN): a secure, encrypted connection (a "tunnel") created over a public network (like the internet) allowing remote access as if directly connected to a private network
- Use case comparison: LAN for an office, WAN for connecting branch offices, VPN for a remote employee securely accessing internal resources
- Firewall: a device or software that monitors and controls incoming/outgoing network traffic based on predetermined security rules — acts as a barrier between trusted and untrusted networks
- Intrusion Detection System (IDS): monitors network traffic for suspicious activity and alerts administrators — detective control, does not block traffic
- Intrusion Prevention System (IPS): monitors network traffic AND actively blocks/prevents detected threats — preventive control
- Key exam distinction: IDS detects and alerts (passive); IPS detects and blocks (active)
- Network segmentation: dividing a network into smaller, isolated segments (often using firewalls or VLANs — Virtual Local Area Networks) so that a breach in one segment doesn't automatically expose the entire network
- Why segmentation reduces attack surface: critical systems (e.g., payment processing, financial reporting systems) can be isolated from general user traffic, limiting lateral movement if an attacker compromises a less-sensitive segment

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a CPA exam-style MCQ identifying which OSI layer a described function belongs to
- Walk through an MCQ distinguishing IDS from IPS based on a scenario describing whether traffic was blocked or merely flagged
- Common wrong-answer traps: assuming IDS blocks traffic (it doesn't — that's IPS), confusing WAN with the internet generally, thinking a VPN by itself constitutes network segmentation
- Exam tip: when a question says traffic was "blocked" or "prevented," think IPS; when it says traffic was "flagged," "logged," or "an alert was generated," think IDS

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- The OSI model's seven layers give structure to how data moves and where security controls apply
- LANs, WANs, and VPNs serve different geographic and security purposes — know when each is used
- Firewalls, IDS, and IPS are distinct but complementary network security tools — detection versus prevention
- Network segmentation limits how far a breach can spread, directly reducing the attack surface of critical systems
- Preview: Episode 7 will cover cloud service and deployment models — IaaS, PaaS, SaaS, and the shared responsibility model (Gleim Study Unit 2.3)
- Gleim MCQ call-to-action: Study Unit 2.2 MCQs focusing on OSI layer identification, LAN/WAN/VPN use cases, and IDS/IPS distinctions

## Key Concepts

1. **Open Systems Interconnection (OSI) Model** — A seven-layer conceptual framework describing how data moves through a network
2. **Local Area Network (LAN)** — A network confined to a small geographic area, typically one organization's building or campus
3. **Wide Area Network (WAN)** — A network spanning a large geographic area, connecting multiple LANs
4. **Virtual Private Network (VPN)** — An encrypted tunnel over a public network enabling secure remote access to a private network
5. **Firewall** — A device/software controlling network traffic based on security rules, acting as a barrier between trusted and untrusted networks
6. **Intrusion Detection System (IDS)** — Monitors traffic for suspicious activity and alerts administrators; a detective control
7. **Intrusion Prevention System (IPS)** — Monitors traffic and actively blocks detected threats; a preventive control
8. **Network Segmentation** — Dividing a network into isolated segments to limit the spread of a breach
9. **Virtual Local Area Network (VLAN)** — A logically segmented network within a physical network, often used to implement segmentation
10. **Media Access Control (MAC) Address** — A hardware address used at the Data Link layer for node-to-node communication

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands IT infrastructure hardware/software stack and cloud basics (from Episode 5)
- No formal networking background required

### Exit Level (After This Episode)
- Can list and describe the seven OSI model layers
- Can distinguish LANs, WANs, and VPNs by use case
- Can distinguish firewalls, IDS, and IPS by function
- Can explain how network segmentation reduces attack surface

### Short-Term (After Gleim SU 2.2 MCQs)
- Can answer MCQs on OSI layer identification with 75%+ accuracy
- Can distinguish IDS (detect/alert) from IPS (detect/block) on the exam
- Can apply segmentation concepts to a scenario question

## Free Reference Resources

1. **NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy**
   - https://csrc.nist.gov/pubs/sp/800/41/r1/final
   - Authoritative guidance on firewall types, architectures, and policy design

2. **NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)**
   - https://csrc.nist.gov/pubs/sp/800/94/final
   - Foundational guidance distinguishing detection from prevention system capabilities

3. **NIST SP 800-53 Rev. 5: Security and Privacy Controls (SC family — System and Communications Protection)**
   - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
   - Reference framework for network segmentation and boundary protection controls

4. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list the seven OSI model layers in order?
- What is the difference between a LAN, a WAN, and a VPN?
- What is the difference between an IDS and an IPS?

### Application Check (Apply/Analyze)
- Given a scenario describing a device that only alerts administrators without blocking traffic, is that an IDS or an IPS?
- How does network segmentation reduce the attack surface of a payment processing system?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers on MCQs that confuse IDS with IPS?
- Can you map a described network function to the correct OSI layer?

## CPA Exam MCQ Themes for Gleim SU 2.2
1. **OSI model layer identification** — matching a function to its layer
2. **LAN vs. WAN vs. VPN** — use cases and defining characteristics
3. **IDS vs. IPS vs. firewall** — detection, prevention, and traffic control distinctions
