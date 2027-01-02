# Episode 7 Show Notes: Cloud Service and Deployment Models

## Episode Summary

In this reinforcement episode, Professor Matilda Reyes builds on the cloud computing basics from Episode 5 to go deep on the three cloud service models (Infrastructure as a Service, Platform as a Service, Software as a Service), the four cloud deployment models (public, private, hybrid, community), the shared responsibility model, and control considerations unique to multi-tenant cloud environments.

**Gleim Study Unit:** 2.3 — Cloud Computing Models
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **IaaS, PaaS, SaaS represent a spectrum of increasing provider responsibility** — but customer responsibility for data and access management never fully disappears, even under SaaS
2. **Deployment models (public/private/hybrid/community) describe ownership and sharing**, not what's delivered — a different axis from the service models
3. **Private cloud ≠ community cloud** — private is dedicated to one organization (even if third-party hosted); community is shared among organizations with common concerns
4. **The shared responsibility model rule:** "security OF the cloud" = provider's job; "security IN the cloud" = always the customer's job
5. **Multi-tenant environments** introduce data isolation/segregation risk and "noisy neighbor" performance risk, both requiring specific control consideration

## Key Concepts Explained

### Cloud Service Models
| Model | Provider Manages | Customer Manages |
|-------|-------------------|-------------------|
| **IaaS** | Virtualized compute, storage, networking | OS, middleware, applications, data |
| **PaaS** | Infrastructure + OS/runtime environment | Applications, data |
| **SaaS** | Entire stack, including the application | Data, user access |

### Cloud Deployment Models
| Model | Ownership/Sharing | Example |
|-------|--------------------|---------|
| **Public** | Third-party owned, multi-tenant, open to any customer | General-purpose commercial cloud platform |
| **Private** | Dedicated to one organization (on-prem or third-party hosted) | Company-dedicated cloud environment |
| **Hybrid** | Combination of public + private, orchestrated together | Sensitive data in private cloud, burst capacity in public cloud |
| **Community** | Shared among organizations with common concerns (e.g., regulatory) | Shared healthcare-sector or government-sector cloud |

### The Shared Responsibility Model
- **Security OF the cloud** (always the provider): physical data centers, host infrastructure, hypervisor, and (increasingly, up the stack) the platform
- **Security IN the cloud** (always the customer): data, access management, configuration choices — regardless of service model
- Responsibility split shifts with service model, but customer "IN the cloud" responsibility never reaches zero, even under SaaS

### Multi-Tenant Environment Considerations
- **Data isolation/segregation** — provider must guarantee one tenant's data/workloads are never accessible to another
- **"Noisy neighbor" risk** — one tenant's resource usage can affect performance for others sharing the same physical hardware
- **Subservice organizations** — a provider may itself rely on another vendor (e.g., a SaaS provider built on a public IaaS platform), creating layered responsibility chains addressed via SOC reports (Study Unit 5)

## Exam Tips

- SaaS does NOT eliminate all customer responsibility — data and access management remain the customer's job
- Memorize: "security OF the cloud" (provider) vs. "security IN the cloud" (customer) — this exact phrasing appears in exam-style questions
- Private cloud can be third-party hosted — "private" refers to dedicated use, not physical location
- Service models (IaaS/PaaS/SaaS) answer "what is delivered"; deployment models (public/private/hybrid/community) answer "who owns/shares it" — don't conflate the two axes

## MCQ Practice Themes (Gleim SU 2.3)

1. Service model identification — IaaS vs. PaaS vs. SaaS based on scenario description
2. Deployment model distinctions — public vs. private vs. hybrid vs. community
3. Shared responsibility model application — assigning responsibility for a described control failure

## References

- [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 800-144: Guidelines on Security and Privacy in Public Cloud Computing](https://csrc.nist.gov/pubs/sp/800/144/final)
- [AICPA SOC for Service Organizations Resources](https://www.aicpa.org/resources/landing/soc-for-service-organizations)
- [AICPA CPA Exam Blueprints — ISC](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)

## Next Episode

**Episode 8:** Business Continuity and Disaster Recovery Planning — BCP vs. DRP, recovery time objective (RTO) and recovery point objective (RPO) calculations, and backup strategies (Gleim SU 2.4)
