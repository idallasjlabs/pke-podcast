# Episode 14 Cheat Sheet: Access Controls and Identity Management

## Authentication vs. Authorization — Know Cold

| | Authentication | Authorization |
|---|---|---|
| **Answers** | "Who are you?" | "What can you do?" |
| **Timing** | Happens first | Happens after authentication succeeds |
| **Example** | Entering a password | Being denied access to a restricted file |

> **Memory trick:** "AuthN" = i**N**dentity (Authentication). "AuthZ" = a**Z** in "authoriZation" for aZZ the things you can do.

## MFA Factor Categories

| Category | Nickname | Examples |
|---|---|---|
| Knowledge | Something you **know** | Password, PIN, security question |
| Possession | Something you **have** | Authenticator app, hardware token, smart card |
| Inherence | Something you **are** | Fingerprint, face scan, iris scan |

> **MFA Rule:** Requires factors from **2+ different categories**. Password + security question = NOT MFA (both knowledge). Password + authenticator app code = TRUE MFA (knowledge + possession).

## Least Privilege Quick Reference

| Concept | Definition |
|---|---|
| **Least Privilege** | Minimum access necessary to perform the job — nothing more |
| **RBAC (Role-Based Access Control)** | Access assigned by role, not individually |
| **Access Recertification** | Periodic review to confirm access is still needed |
| **Toxic Combination** | Access that lets one person both execute AND conceal fraud |

## SSO vs. Federated Identity

| | SSO | Federated Identity |
|---|---|---|
| **Scope** | One organization's systems | Across separate organizations |
| **Risk** | Concentrates risk in one credential | Concentrates risk across trust boundary |
| **Fix** | Pair with strong MFA | Pair with strong MFA + scoped trust |

> **Memory trick:** SSO = "one key, many doors, same building." Federation = "one key, many buildings, because the buildings agreed to trust each other's locks."

## Exam Traps to Avoid

1. **"Password + security question = MFA"** → WRONG. Same factor category (knowledge) twice ≠ MFA.
2. **"Authentication and authorization are the same thing"** → WRONG. Authentication = identity; Authorization = permissions.
3. **"SSO is purely a security improvement"** → WRONG. It's a usability win but concentrates risk into one credential.
4. **"Retained access after a promotion is fine if the person is trustworthy"** → WRONG. It's a least-privilege/recertification failure regardless of trust.
5. **"Federated identity and SSO are the same thing"** → WRONG. SSO = within one org; federation = across organizational/trust boundaries.

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| MFA | Multi-Factor Authentication |
| RBAC | Role-Based Access Control |
| SSO | Single Sign-On |
| SAML | Security Assertion Markup Language |
| OAuth | Open Authorization |
| PIN | Personal Identification Number |

## Homework: Gleim SU 4.2 MCQ Focus Areas

1. Distinguish authentication from authorization in scenario questions
2. Identify genuine MFA vs. same-factor two-step verification
3. Apply least privilege / RBAC / recertification concepts to access-provisioning scenarios
4. Recognize SSO and federated identity concepts and their risk trade-offs
