# Episode 5 Cheat Sheet: IT Infrastructure — Hardware, Software, and Cloud Computing

## The Software Stack — Know Cold

| Layer | Role | Memory Cue |
|-------|------|-----------|
| Operating System (OS) | Manages hardware resources; platform for other software | **Manages** |
| Middleware | Connects/enables communication between applications | **Connects** |
| Application Software | What the end user directly interacts with | **Uses** |

> **Memory trick:** Bottom to top — "Hardware Owns Machines Aggressively" → **H**ardware, **O**S, **M**iddleware, **A**pplication. If a question says "connects" or "translates between systems," it's Middleware — not the OS.

## On-Premises Hardware Components

| Component | Examples |
|-----------|----------|
| Servers | Application, database, web, file servers |
| Storage | Disk arrays, Storage Area Network (SAN), Network-Attached Storage (NAS) |
| Networking equipment | Routers, switches |
| Redundancy | RAID (Redundant Array of Independent Disks) |

## Quick Reference

### On-Premises vs. Cloud — Who Owns What?
| Responsibility | On-Premises | Cloud |
|----------------|-------------|-------|
| Physical hardware & data center | Organization | Provider |
| Cost model | CapEx (upfront) | OpEx (subscription/usage) |
| Scaling | Manual, capacity-limited | On-demand |
| Access management | Organization | Organization (still!) |
| Data retention/governance policy | Organization | Organization (still!) |

### Virtualization Building Blocks
| Term | Definition |
|------|-----------|
| Virtualization | Creates a software-based version of a computing resource (e.g., a server) |
| Hypervisor | Software that creates/manages virtual machines, allocating physical resources |
| Type 1 Hypervisor | Runs directly on hardware ("bare-metal") — data centers, cloud |
| Type 2 Hypervisor | Runs on top of a host OS — local development/testing |
| Virtual Machine (VM) | Software emulation of a computer, with its own OS and apps |

### IaaS/PaaS/SaaS Responsibility Preview (Full Detail in Episode 7)
| Layer | On-Premises | IaaS | PaaS | SaaS |
|-------|:-----------:|:----:|:----:|:----:|
| Application/data | Customer | Customer | Customer | Provider |
| Middleware/runtime | Customer | Customer | Provider | Provider |
| Operating system | Customer | Customer | Provider | Provider |
| Virtualization/hypervisor | Customer | Provider | Provider | Provider |
| Physical hardware/data center | Customer | Provider | Provider | Provider |

## Exam Traps to Avoid

1. **"Software that connects two applications" → OS** → WRONG. That's middleware.
2. **"Cloud migration removes all client control responsibility"** → WRONG. Physical/infrastructure responsibility shifts, but access management and data governance remain the client's job.
3. **"One physical server = one workload"** → WRONG (post-virtualization). One physical server can host many independent VMs.
4. **Type 1 and Type 2 hypervisors are interchangeable in context** → WRONG. Type 1 = bare-metal/data center; Type 2 = runs atop a host OS.
5. **RAID is a backup strategy** → Misleading. RAID provides fault tolerance/redundancy across disks; it is not a substitute for backups (see Episode 8).

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| OS | Operating System |
| SAN | Storage Area Network |
| NAS | Network-Attached Storage |
| RAID | Redundant Array of Independent Disks |
| CapEx | Capital Expense |
| OpEx | Operating Expense |
| VM | Virtual Machine |
| IaaS | Infrastructure as a Service |
| PaaS | Platform as a Service |
| SaaS | Software as a Service |

## Homework: Gleim SU 2.1 MCQ Focus Areas

1. Distinguish operating system, middleware, and application software layers
2. Identify which control responsibilities shift to a cloud provider vs. stay with the client
3. Apply virtualization concepts (hypervisors, VMs) to IT asset management scenarios
