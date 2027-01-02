# Episode 5 Show Notes: IT Infrastructure — Hardware, Software, and Cloud Computing

## Episode Summary

In this episode, Professor Matilda Reyes opens Series 2 of CPA ISC Prep by breaking down IT infrastructure — the hardware, software, and networking foundation that underlies every application and business process discussed in Series 1. We cover the on-premises hardware stack (servers, storage, networking equipment), the software stack (operating system, middleware, application software), the shift to cloud computing, and virtualization concepts including hypervisors and virtual machines.

**Gleim Study Unit:** 2.1 — IT Infrastructure
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **IT infrastructure has layered hardware:** servers, storage (including Storage Area Networks (SANs) and Network-Attached Storage (NAS)), and networking equipment
2. **The software stack has three layers:** operating system (OS) at the bottom, middleware in the middle, application software on top
3. **Middleware connects systems** — if a description says software "enables communication" or "connects" two systems, that's middleware, not the OS
4. **Cloud computing redistributes control responsibility** — it does not eliminate the client's responsibilities, it shifts some to the provider
5. **Virtualization decouples physical hardware from logical virtual machines** via a hypervisor, which changes how IT assets are inventoried and patched

## Key Concepts Explained

### The On-Premises Hardware Stack
- **Servers** — Application servers, database servers, web servers, file servers
- **Storage** — Disk arrays, Storage Area Networks (SANs) for high-performance block storage, Network-Attached Storage (NAS) for shared file access
- **Networking equipment** — Routers and switches that move data between devices
- **RAID (Redundant Array of Independent Disks)** — Spreads or duplicates data across multiple disks for fault tolerance

### The Software Stack
| Layer | Role | Example |
|-------|------|---------|
| **Operating System (OS)** | Manages hardware resources; provides platform for other software | Windows Server, Linux |
| **Middleware** | Connects and enables communication between applications/systems | Message queues, application servers, database connectivity layers |
| **Application Software** | Software end users interact with directly | ERP modules, accounting software |

### On-Premises vs. Cloud Computing
| | On-Premises | Cloud Computing |
|---|---|---|
| **Ownership of hardware** | Organization owns it | Third-party provider owns it |
| **Cost structure** | Capital expense (CapEx) | Operating expense (OpEx) |
| **Scalability** | Limited by owned capacity | On-demand scaling |
| **Physical security responsibility** | Organization | Provider |
| **Data access/governance responsibility** | Organization | Still the organization |

### Virtualization
- **Hypervisor** — Software that creates and manages virtual machines by allocating physical server resources among them
- **Type 1 (bare-metal)** — Runs directly on hardware, used in data centers/cloud environments
- **Type 2** — Runs on top of a host operating system, common for local development/testing
- **Virtual Machine (VM)** — A software-based emulation of a physical computer with its own OS and applications

## Exam Tips

- **"Connects" or "enables communication between systems" = Middleware** — not the operating system
- Cloud migration shifts *physical infrastructure* responsibility to the provider, but access management, password policy, and data retention/governance remain the customer's job
- Virtualization means one physical server failure or hypervisor vulnerability can affect many virtual workloads at once — know this as a control risk
- Distinguish Type 1 (bare-metal) from Type 2 hypervisors if a scenario names the deployment context

## MCQ Practice Themes (Gleim SU 2.1)

1. Software stack layers — operating system vs. middleware vs. application software
2. On-premises vs. cloud control implications — who is responsible for what
3. Virtualization concepts — hypervisors, virtual machines, and effect on IT asset management

## References

- [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 800-125: Guide to Security for Full Virtualization Technologies](https://csrc.nist.gov/pubs/sp/800/125/final)
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 6:** Network Fundamentals and Architecture — The OSI model, LANs/WANs/VPNs, and firewalls/intrusion detection and prevention systems (Gleim SU 2.2)
