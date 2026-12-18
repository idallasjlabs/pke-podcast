# Episode 15 Show Notes: Encryption and Data Protection

## Episode Summary

Professor Matilda Reyes goes deeper on confidentiality — the CIA triad concept introduced in Episode 13 — by explaining how encryption actually protects data. We distinguish symmetric from asymmetric encryption and their respective use cases, explain public key infrastructure (PKI) and digital certificates, classify encryption in transit vs. at rest, and distinguish data loss prevention (DLP) and tokenization from encryption itself.

**Gleim Study Unit:** 4.3 — Encryption and Data Protection
**Exam Section:** Information Systems and Controls (ISC)
**Coverage Type:** Reinforcement (builds on confidentiality concepts from Episode 13)

## Key Takeaways

1. **Symmetric encryption uses one shared key** — fast, efficient, best for bulk data (e.g., AES, full-disk/database encryption)
2. **Asymmetric encryption uses a public/private key pair** — slower, but solves the key-distribution problem; best for key exchange and identity verification (e.g., RSA)
3. **Real-world systems combine both** — HTTPS/TLS uses asymmetric encryption to exchange a symmetric session key, then switches to symmetric encryption for speed
4. **PKI and digital certificates, issued by certificate authorities, establish a chain of trust** that verifies a public key's ownership
5. **Encryption in transit and at rest are both required** — protecting one stage of the data lifecycle does not protect the other
6. **DLP and tokenization are complementary controls, not substitutes for encryption** — DLP blocks unauthorized data movement; tokenization substitutes non-exploitable tokens for sensitive data

## Key Concepts Explained

### Symmetric vs. Asymmetric Encryption
| | Symmetric Encryption | Asymmetric Encryption |
|---|---|---|
| **Key(s) used** | One shared secret key (same for encrypt/decrypt) | Public/private key pair (mathematically linked) |
| **Speed** | Fast, efficient | Slower, computationally intensive |
| **Best for** | Bulk data (databases, disk encryption) | Key exchange, digital signatures, identity verification |
| **Key challenge** | Secure key distribution | N/A — public key can be shared freely |
| **Example algorithm** | AES (Advanced Encryption Standard) | RSA |

### PKI and Digital Certificates
- **PKI (Public Key Infrastructure):** framework of policies, roles, and technology managing digital certificates and public keys
- **Digital Certificate:** binds a public key to a verified identity (person, organization, or server)
- **Certificate Authority (CA):** trusted entity that issues and digitally signs certificates
- **Chain of trust:** a browser/system trusts a certificate because it was signed by a CA it already trusts

### Encryption in Transit vs. At Rest
| | In Transit | At Rest |
|---|---|---|
| **Protects data** | While moving across a network | While stored |
| **Examples** | TLS (web traffic), VPN | Full-disk encryption, database encryption, encrypted backups |
| **Common gap** | N/A | Backups/archives left unencrypted despite strong TLS elsewhere |

### DLP vs. Tokenization vs. Encryption
| Technique | What It Does |
|---|---|
| **Encryption** | Transforms data into ciphertext, reversible with the correct key |
| **DLP (Data Loss Prevention)** | Monitors/detects/blocks unauthorized transmission or exfiltration of sensitive data |
| **Tokenization** | Replaces sensitive data with a non-sensitive token, resolvable only via a token vault; often not mathematically reversible without vault access |

## Exam Tips

- If the question emphasizes speed or bulk data volume, think **symmetric**; if it emphasizes secure key exchange or identity verification, think **asymmetric**
- HTTPS/TLS uses **both** — asymmetric for session key exchange, symmetric for the bulk session data
- A scenario with strong in-transit protection but unprotected backups/storage signals an **at-rest** gap
- Tokenization tokens have no exploitable value outside the system holding the mapping — distinguish this from encryption's key-based reversibility

## MCQ Practice Themes (Gleim SU 4.3)

1. Symmetric vs. asymmetric encryption — matching type to scenario priority (speed vs. key exchange)
2. PKI, digital certificates, and certificate authority trust mechanics
3. Encryption in transit vs. at rest classification
4. DLP vs. tokenization vs. encryption — distinguishing complementary controls

## References

- [NIST SP 800-175B: Guideline for Using Cryptographic Standards](https://csrc.nist.gov/pubs/sp/800/175/b/r1/final)
- [NIST SP 800-32: Introduction to Public Key Technology and the Federal PKI Infrastructure](https://csrc.nist.gov/pubs/sp/800/32/final)
- [NIST SP 800-57: Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [PCI Security Standards Council — Document Library (Tokenization Guidance)](https://www.pcisecuritystandards.org/document_library/)
- [AICPA CPA Exam Blueprints — ISC Discipline](https://www.aicpa-cima.com/resources/download/cpa-exam-blueprints-isc-discipline)

## Next Episode

**Episode 16:** Privacy Regulations: GDPR, CCPA, and Data Subject Rights — closing out Series 4 with EU General Data Protection Regulation (GDPR) and California Consumer Privacy Act (CCPA) requirements, data subject rights, and controller vs. processor obligations (Gleim SU 4.4)
