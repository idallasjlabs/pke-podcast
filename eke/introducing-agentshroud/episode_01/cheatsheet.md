# AgentShroud Security Proxy — Quick Reference

## What It Is
Transparent security proxy for autonomous AI agents. Agent doesn't know it exists, but all traffic flows through security inspection.

## Three Security Pipelines

### 🔵 INBOUND (User → Agent)
- Rate limiting
- Role resolution  
- Prompt injection detection
- Data redaction

### 🔴 OUTBOUND (Agent → User)
- Strip fake tool calls
- Block credential leaks
- Redact PII
- Detect encoding bypasses

### 🟡 EGRESS (Agent → External)
- Domain allowlist only
- Human approval for new domains
- Complete audit logging

## Security Roles

| Role | Access Level |
|------|-------------|
| **Owner** | Full tool access |
| **Collaborator** | Zero tools, hashed IDs, rate limited |
| **Unknown** | Blocked entirely |

## Common Security Gaps
❌ No PII redaction on output  
❌ No egress control  
❌ No audit trail  
❌ No role-based access  
❌ No prompt injection defense  

## Key Commands

**Check for encoding bypass:**
```
Look for base64 strings >24 chars that decode to printable content
```

**Domain allowlist format:**
```
api.openai.com
github.com
trusted-service.example.com
```

**PII Detection Patterns:**
- Phone: `\b\d{3}-\d{3}-\d{4}\b`
- Email: `\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b`
- SSN: `\b\d{3}-\d{2}-\d{4}\b`

## Core Philosophy
**Fail-Closed by Default**  
Block unknown → Approve needed → Allow explicitly

**Defense in Depth**  
Multiple independent layers, failure of one doesn't compromise others

**Transparent Operation**  
Agent unaware of security proxy existence

## Quick Security Audit
1. Can your agent leak PII in responses?
2. Can your agent reach any URL it wants?
3. Do you have logs of all agent actions?
4. Do all users have identical agent access?
5. Can malicious prompts hijack your agent?

If you answered "yes" to #1, #2, #4, #5 or "no" to #3, you need AgentShroud.

---
**Remember:** Autonomy without oversight = danger
**Version:** 0.8.0 (Private Beta)
**Resources:** OWASP AI Guide, NIST AI RMF

## Become a Collaborator
1. Open Telegram → search **@agentshroud_bot** → send `/start`
2. Send your registration info for approval
3. Try to break it — bypasses are the whole point