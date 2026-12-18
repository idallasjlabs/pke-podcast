---
topic: "CPA ISC — Information Systems and Controls"
episode: 5
bloom_levels: [remember, understand, apply, analyze]
prerequisites: ["Episode 4: Business Process Automation and ERP Systems"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "2.1"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 5 Curriculum: IT Infrastructure — Hardware, Software, and Cloud Computing

## Episode Overview
**Title:** "CPA ISC Episode 5: IT Infrastructure — Hardware, Software, and Cloud Computing"
**Duration:** 20-25 minutes
**Series:** ISC IT Infrastructure & Networks (Series 2 of 6, Episode 5 of 8 in this series's numbering; Episode 5 overall)
**Target Audience:** CPA candidate actively studying with Gleim CPA Review
**Gleim Study Unit:** 2.1 — IT Infrastructure
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 4: Business Process Automation and Enterprise Resource Planning (ERP) Systems — understanding of how integrated systems support business processes
- General familiarity with basic computer terms (hardware, software) is helpful but not required

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Identify the components of on-premises IT infrastructure: servers, storage, and networking equipment
- **LO2:** List the layers of the software stack: operating systems, middleware, and application software

### Understand (Comprehension)
- **LO3:** Distinguish operating systems, middleware, and application software layers and explain what each layer does
- **LO4:** Explain the shift from on-premises to cloud-based infrastructure and its control implications

### Apply (Application)
- **LO5:** Identify virtualization concepts (hypervisors, virtual machines) and their effect on IT asset management
- **LO6:** Apply infrastructure concepts to a CPA exam-style scenario distinguishing on-premises versus cloud control ownership

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "The Server Room That Disappeared"
- Brief callback to Episode 4's close on Enterprise Resource Planning (ERP) systems — now that we know how business processes are automated, where does all that actually run?
- The question every ISC candidate must answer: what physically (or virtually) hosts the applications and data we've been discussing?
- Set up the tension: a company used to own every box humming in a server room down the hall; today, that same workload might run on a server it will never see, owned by someone else, in a building it doesn't know the address of

### 2. Foundation (5-6 minutes)
**Building the On-Premises Infrastructure Stack**
- Define IT infrastructure — the combined hardware, software, and network resources that provide the platform for an organization's applications and data
- Hardware layer: servers (compute), storage (disk arrays, storage area networks (SANs), network-attached storage (NAS)), and networking equipment (routers, switches)
- Servers by function: application servers, database servers, web servers, file servers
- Storage concepts: redundancy, RAID (Redundant Array of Independent Disks), backup targets
- The software stack, bottom to top: operating system (OS) → middleware → application software
- Operating system (OS): manages hardware resources and provides the platform other software runs on (e.g., Windows Server, Linux)
- Middleware: the "glue" layer that connects applications to each other and to the OS — enables communication between disparate systems (e.g., message queues, application servers, database connectivity layers)
- Application software: the programs end users interact with directly (ERP modules, accounting software, custom applications)

### 3. Deep Dive (8-9 minutes)
**The Shift to Cloud-Based Infrastructure and Virtualization**
- Why organizations moved away from owning every server: capital expense (CapEx) versus operating expense (OpEx), scalability, maintenance burden, disaster recovery costs
- Define cloud computing — on-demand delivery of computing resources (servers, storage, applications) over the internet, typically from a third-party provider
- Control implications of the shift: physical security of hardware is no longer the client's responsibility; the auditor must now understand who controls what — this sets up the shared responsibility model (a full topic in Episode 7)
- Virtualization: the technology that allows one physical server to run multiple independent "virtual machines" (VMs)
- Hypervisor: the software layer that creates and manages virtual machines, allocating physical hardware resources among them
- Type 1 hypervisor ("bare-metal") runs directly on hardware; Type 2 hypervisor runs on top of a host operating system
- Effect on IT asset management: virtualization decouples "logical" assets (VMs, application instances) from physical assets (servers) — asset inventories must track both layers, and a single physical server failure can now affect many virtual workloads at once
- Why this matters for controls: change management, access controls, and capacity planning all shift when infrastructure is virtualized or cloud-hosted — the auditor must identify who is responsible for patching the hypervisor versus the guest OS versus the application

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through a CPA exam-style MCQ distinguishing operating system, middleware, and application software roles
- Walk through an MCQ testing whether a described control responsibility belongs to the client (on-premises) or shifts to a cloud provider
- Common wrong-answer traps: confusing "middleware" with "operating system," assuming cloud migration eliminates the client's control responsibilities entirely
- Exam tip: when a question describes software that "enables communication between two applications" or "connects the front-end to the database," think middleware

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- IT infrastructure = hardware + software stack (OS, middleware, applications) + networking
- Virtualization and cloud computing separate logical resources from physical hardware, changing how organizations manage and control IT assets
- The shift to cloud does not eliminate control responsibility — it redistributes it, which is why the shared responsibility model matters
- Preview: Episode 6 will cover network fundamentals and architecture — the OSI model, LANs/WANs/VPNs, and firewalls (Gleim Study Unit 2.2)
- Gleim MCQ call-to-action: Study Unit 2.1 MCQs focusing on infrastructure components, the software stack layers, and virtualization/cloud control implications

## Key Concepts

1. **IT Infrastructure** — The combined hardware, software, and network resources providing the platform for an organization's applications and data
2. **Server** — A computer (physical or virtual) that provides a service to other computers, such as running applications or hosting a database
3. **Storage Area Network (SAN)** — A dedicated network providing block-level data storage, typically used for high-performance, centralized storage
4. **Operating System (OS)** — Software that manages computer hardware and provides a platform on which other software runs
5. **Middleware** — Software that connects and enables communication between different applications, systems, or components
6. **Application Software** — Programs designed for end users to perform specific tasks (e.g., ERP modules, accounting systems)
7. **Cloud Computing** — On-demand delivery of computing resources (servers, storage, databases, software) over the internet from a third-party provider
8. **Virtualization** — Technology that creates a virtual (rather than physical) version of computing resources, such as servers or storage
9. **Hypervisor** — Software that creates and manages virtual machines by allocating a physical server's resources among them
10. **Virtual Machine (VM)** — A software-based emulation of a physical computer that runs an operating system and applications

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands how ERP systems integrate business processes (from Episode 4)
- Has general familiarity with terms like "server" and "software" but no formal IT infrastructure training

### Exit Level (After This Episode)
- Can identify the hardware components of on-premises infrastructure
- Can distinguish operating system, middleware, and application software layers
- Can explain why organizations shift from on-premises to cloud infrastructure
- Can identify virtualization concepts and their effect on IT asset management

### Short-Term (After Gleim SU 2.1 MCQs)
- Can answer MCQs on infrastructure components with 75%+ accuracy
- Can distinguish software stack layers on the exam
- Can identify control implications of cloud migration

## Free Reference Resources

1. **NIST SP 800-145: The NIST Definition of Cloud Computing**
   - https://csrc.nist.gov/pubs/sp/800/145/final
   - The authoritative federal definition of cloud computing, service models, and deployment models

2. **NIST SP 800-125: Guide to Security for Full Virtualization Technologies**
   - https://csrc.nist.gov/pubs/sp/800/125/final
   - Foundational guidance on hypervisors, virtual machines, and virtualization security considerations

3. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification outlining what's tested on the ISC section

4. **NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations**
   - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
   - Reference framework for infrastructure-related controls, including system and communications protection

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you list the hardware components of on-premises IT infrastructure?
- What is the difference between an operating system, middleware, and application software?
- What is the difference between on-premises infrastructure and cloud computing?

### Application Check (Apply/Analyze)
- Given a scenario describing software that connects a web application to a database, is that middleware, an OS, or application software?
- When an organization migrates a workload to the cloud, which control responsibilities move to the provider, and which stay with the client?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers on MCQs that confuse middleware with the operating system?
- Can you identify how virtualization changes IT asset management and control responsibility?

## CPA Exam MCQ Themes for Gleim SU 2.1
1. **Software stack layers** — operating system vs. middleware vs. application software
2. **On-premises vs. cloud control implications** — who is responsible for what
3. **Virtualization concepts** — hypervisors, virtual machines, and their effect on asset management
