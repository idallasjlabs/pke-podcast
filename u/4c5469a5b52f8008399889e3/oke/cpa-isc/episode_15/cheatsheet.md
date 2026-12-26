# Episode 15 Cheat Sheet: Encryption and Data Protection

## Symmetric vs. Asymmetric Encryption — Know Cold

| | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | One shared secret key | Public key + private key (pair) |
| **Speed** | Fast | Slow |
| **Best for** | Bulk data (databases, disks) | Key exchange, signatures, identity |
| **Weakness** | Key distribution problem | Computational overhead |
| **Example** | AES | RSA |

> **Memory trick:** "SY**M**metric = **S**ame key" / "A**SYM**metric = **A** pair (two different keys)."

## HTTPS/TLS — The Classic Synthesis Point

1. Browser connects to server → **asymmetric encryption** used briefly to exchange a session key
2. Session key exchanged securely → switch to **symmetric encryption** for the rest of the session
3. Result: security of asymmetric key exchange + speed of symmetric bulk encryption

> **Exam trap:** "Does HTTPS use symmetric or asymmetric encryption?" → BOTH, at different stages.

## PKI and Digital Certificates

| Term | Definition |
|---|---|
| **PKI** | Framework managing digital certificates and public keys |
| **Digital Certificate** | Binds a public key to a verified identity |
| **Certificate Authority (CA)** | Trusted entity that issues/signs certificates |
| **Chain of Trust** | Browser/system trusts a cert because a trusted CA signed it |

## Encryption In Transit vs. At Rest

| | In Transit | At Rest |
|---|---|---|
| **Protects** | Data moving across a network | Data in storage |
| **Examples** | TLS, VPN | Full-disk encryption, database encryption, encrypted backups |

> **Memory trick:** "Transit = Traveling. Rest = Resting (stored)."
> **Exam trap:** Strong TLS everywhere + unencrypted backups = incomplete protection. Both stages must be covered.

## DLP vs. Tokenization vs. Encryption

| Technique | Function | Reversible? |
|---|---|---|
| **Encryption** | Transforms data to ciphertext | Yes, with correct key |
| **DLP** | Monitors/blocks unauthorized data exfiltration | N/A — it's a control, not a transformation |
| **Tokenization** | Substitutes sensitive data with a non-sensitive token | Only via token vault; not mathematically reversible |

## Exam Traps to Avoid

1. **"Asymmetric encryption is best for bulk data because it's more secure"** → WRONG. Symmetric is faster/better for bulk data; asymmetric is slower.
2. **"HTTPS uses only symmetric OR only asymmetric encryption"** → WRONG. It uses both, at different stages.
3. **"Encrypting data in transit is sufficient"** → WRONG. Data at rest (storage/backups) must also be encrypted.
4. **"Tokenization is just another word for encryption"** → WRONG. Tokenization substitutes a non-sensitive token; it isn't inherently mathematically reversible like encryption.
5. **"A public key must be kept secret"** → WRONG. The public key is meant to be shared freely; only the private key is secret.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| PKI | Public Key Infrastructure |
| CA | Certificate Authority |
| AES | Advanced Encryption Standard |
| RSA | Rivest–Shamir–Adleman (asymmetric algorithm) |
| TLS | Transport Layer Security |
| HTTPS | Hypertext Transfer Protocol Secure |
| VPN | Virtual Private Network |
| DLP | Data Loss Prevention |

## Homework: Gleim SU 4.3 MCQ Focus Areas

1. Match symmetric vs. asymmetric encryption to the scenario's stated priority (speed vs. key exchange/identity)
2. Explain PKI, digital certificates, and the certificate authority chain of trust
3. Classify controls as protecting data in transit vs. at rest
4. Distinguish DLP, tokenization, and encryption as complementary but distinct controls
