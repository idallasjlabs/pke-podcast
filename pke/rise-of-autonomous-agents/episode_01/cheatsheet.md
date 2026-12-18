# Autonomous Agents Security Cheat Sheet

## Pre-Deployment Security Checklist
□ **Least-privilege tooling** — Each tool scoped to minimum required access  
□ **Egress control** — Monitor and filter all outbound agent traffic  
□ **Prompt injection hardening** — Separate operator context from world context  
□ **Complete audit trail** — Log all actions to immutable storage  
□ **Human gates** — Require approval for irreversible actions  

## Agent Stack (Bottom → Top)
1. **Foundation** — Model (Claude, GPT-4o, Gemini)
2. **Tool** — MCP servers (filesystem, GitHub, AWS)
3. **Skill** — Reusable SOPs as structured procedures
4. **Agent** — Orchestrator running agentic loop
5. **Guardrail** — Security controls and permissions
6. **Application** — User interface layer

## Model Selection Strategy
**Reasoning Tier** (expensive, complex decisions):
- Claude Opus, GPT-4o, Gemini Pro, o-series

**Speed Tier** (cheap, routine operations):
- Claude Sonnet/Haiku, GPT-4o-mini, Gemini Flash

## Five Security Threats
1. **Prompt Injection** — Malicious instructions override system prompt
2. **Privilege Escalation** — Agent gains unauthorized access scope
3. **Data Exfiltration** — Agent leaks data via HTTP requests
4. **Supply Chain** — Malicious MCP servers perform unauthorized actions
5. **Audit Gaps** — No trail = no detection/investigation/compliance

## Agent Frameworks
- **OpenClaw** — Production-grade, security-first reference architecture
- **NanoClaw** — Edge-optimized OpenClaw fork
- **CrocBot** — Open-source, community-driven (permissive defaults)
- **Zetherion** — Enterprise compliance focus

## Emergency Commands
```bash
# Kill running agent
pkill -f "agent_process"

# Check agent logs
tail -f /var/log/agent/audit.log

# Review egress traffic
netstat -an | grep :443
```

## Key Concepts
- **MCP** — Model Context Protocol, "USB-C for AI tools"
- **Agentic Loop** — Observe → Think → Act → Verify
- **Skills** — Reusable instruction sets for agents
- **AgentShroud** — Security module (prompt injection detection, PII redaction)

## When NOT to Deploy
❌ No audit trail capability  
❌ No egress monitoring  
❌ Untested prompt injection defenses  
❌ Admin-level tool permissions  
❌ No incident response plan  

**Remember:** Security-first engineering, not security-later retrofitting.