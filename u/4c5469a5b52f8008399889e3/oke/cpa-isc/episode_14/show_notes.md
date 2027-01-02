# Episode 14 Show Notes: Access Controls and Identity Management

## Episode Summary

Professor Matilda Reyes walks through the mechanics of proving identity and controlling access. We distinguish authentication from authorization, break down the three multi-factor authentication (MFA) factor categories with a focus on what actually qualifies as MFA versus a false two-step scheme, apply the principle of least privilege to access provisioning, and explain single sign-on (SSO) and federated identity management — including the risk-concentration trade-off the exam expects you to recognize.

**Gleim Study Unit:** 4.2 — Access Controls and Identity Management
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Authentication proves identity ("who are you"); authorization determines permissions ("what can you do")** — these are sequential but distinct processes
2. **Genuine MFA requires two or more independent factor categories** — knowledge, possession, inherence — not two prompts from the same category
3. **Least privilege means minimum necessary access**, enforced via role-based access control (RBAC) and periodic access recertification
4. **Least privilege and segregation of duties work together** to prevent toxic combinations of access
5. **SSO and federated identity improve usability but concentrate risk** into a single credential — a strong argument for pairing them with MFA

## Key Concepts Explained

### Authentication vs. Authorization
| | Authentication | Authorization |
|---|---|---|
| **Question answered** | "Who are you?" | "What can you do?" |
| **Occurs** | First, at login | After authentication succeeds |
| **Examples** | Password, biometric scan, smart card | File permissions, transaction approval limits |

### MFA Factor Categories
| Factor Category | Description | Examples |
|---|---|---|
| Knowledge ("something you know") | Information only the user should know | Password, PIN, security question |
| Possession ("something you have") | Physical item the user holds | Authenticator app, hardware token, smart card |
| Inherence ("something you are") | Biometric characteristic | Fingerprint, facial recognition, iris scan |

**Key rule:** True MFA combines factors from at least two different categories. Two knowledge factors (e.g., password + security question) is NOT MFA — it's two-step verification of the same factor type.

### Principle of Least Privilege
- Grant only the minimum access necessary for a user's job function
- Enforced through role-based access control (RBAC) — access tied to role, not individually assigned
- Requires periodic access review/recertification, and prompt deprovisioning on role change or termination
- Works with segregation of duties to prevent toxic combinations (excess access enabling both execution and concealment of fraud)

### SSO vs. Federated Identity Management
| | Single Sign-On (SSO) | Federated Identity Management |
|---|---|---|
| **Scope** | Within one organization's system ecosystem | Across separate organizations/security domains |
| **Mechanism** | One authentication event grants access to multiple internal systems | Trust relationship allows credentials from one domain to authenticate in another |
| **Risk trade-off** | Concentrates risk in one credential | Concentrates risk across a broader trust boundary |
| **Common mitigation** | Strong MFA | Strong MFA + trust agreement scoping |

## Exam Tips

- If a scenario describes proving identity, that's authentication; if it describes what a verified user can access or do, that's authorization
- Check whether a "two-step" login uses genuinely different factor categories before calling it MFA
- Watch for scenarios describing retained access after a role change — that's a least-privilege/recertification failure, often paired with a segregation-of-duties concern
- SSO/federation questions often test the trade-off: better usability and centralized control vs. concentrated risk in a single credential

## MCQ Practice Themes (Gleim SU 4.2)

1. Authentication vs. authorization identification in a scenario
2. Genuine MFA vs. same-factor two-step verification
3. Least privilege / access provisioning and recertification scenarios
4. SSO and federated identity concepts and their risk trade-offs

## References

- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Lifecycle Management](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [NIST SP 800-53: Security and Privacy Controls (Access Control family)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CISA Multi-Factor Authentication Guidance](https://www.cisa.gov/MFA)
- [NIST SP 800-63C: Digital Identity Guidelines — Federation and Assertions](https://pages.nist.gov/800-63-3/sp800-63c.html)
- [AICPA CPA Exam Blueprints — ISC Discipline](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline)

## Next Episode

**Episode 15:** Encryption and Data Protection — Symmetric vs. asymmetric encryption, public key infrastructure (PKI), encryption in transit vs. at rest, and data loss prevention/tokenization (Gleim SU 4.3)
