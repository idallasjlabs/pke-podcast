# Episode 7 Cheat Sheet: Cloud Service and Deployment Models

## IaaS / PaaS / SaaS Responsibility Split — Know Cold

| Layer | IaaS | PaaS | SaaS |
|-------|:----:|:----:|:----:|
| Data & user access | **Customer** | **Customer** | **Customer** |
| Applications | Customer | Customer | Provider |
| Middleware/runtime | Customer | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Virtualization/hypervisor | Provider | Provider | Provider |
| Physical hardware/data center | Provider | Provider | Provider |

> **Memory trick:** "I Plan, So..." — **I**aaS = customer manages the most; **P**aaS = middle ground; **S**aaS = customer manages the least (but never nothing — data & access are ALWAYS the customer's job).

## Deployment Models Quick Reference

| Model | Who Owns It | Who Shares It | Analogy |
|-------|-------------|----------------|---------|
| Public | Third-party provider | Many customers (multi-tenant) | Renting an apartment in a large building |
| Private | One organization (can be third-party hosted) | No one else | Owning a standalone house |
| Hybrid | Mix of public + private | Orchestrated combination | Owning a house + renting storage units as needed |
| Community | Group of organizations | Orgs with common concerns only | A gated community with shared amenities |

## The Shared Responsibility Model — The One Rule to Memorize

| Phrase | Who | Includes |
|--------|-----|----------|
| **"Security OF the cloud"** | Provider (always) | Physical data centers, host infrastructure, hypervisor, increasingly the platform |
| **"Security IN the cloud"** | Customer (always) | Data, access management, configuration — even under SaaS |

## Multi-Tenant Risk Considerations

| Risk | Description |
|------|-------------|
| Data isolation/segregation | Provider must prevent cross-tenant data/workload access |
| "Noisy neighbor" | One tenant's resource usage degrades performance for others |
| Subservice organizations | Provider may rely on another vendor — layered responsibility, addressed via SOC reports |

## Exam Traps to Avoid

1. **"SaaS means the provider handles everything"** → WRONG. Data and access management remain the customer's job under every service model.
2. **"Private cloud must be on-premises"** → WRONG. Private cloud can be third-party hosted; "private" means dedicated, not co-located.
3. **"Community cloud is the same as private cloud"** → WRONG. Community = shared among multiple organizations with common concerns; private = dedicated to one organization.
4. **"Deployment model tells you what's delivered"** → WRONG. Service models (IaaS/PaaS/SaaS) describe what's delivered; deployment models (public/private/hybrid/community) describe ownership/sharing.
5. **"A password/access failure is the provider's fault under SaaS"** → WRONG. Access management failures are "security IN the cloud" — always the customer's responsibility.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| IaaS | Infrastructure as a Service |
| PaaS | Platform as a Service |
| SaaS | Software as a Service |
| SOC | Service Organization Control (report) |
| NIST | National Institute of Standards and Technology |

## Homework: Gleim SU 2.3 MCQ Focus Areas

1. Identify which service model (IaaS/PaaS/SaaS) a scenario describes
2. Distinguish the four deployment models, especially private vs. community
3. Apply the shared responsibility model to assign a control failure to provider or customer
