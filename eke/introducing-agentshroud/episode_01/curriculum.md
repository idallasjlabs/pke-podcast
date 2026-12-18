# Curriculum: Episode 1 — "Introducing AgentShroud — The Security Proxy for Autonomous AI Agents"

## Prerequisites
- Basic understanding of API concepts and HTTP requests/responses
- Familiarity with AI/LLM terminology (prompts, tokens, model responses)
- General awareness of cybersecurity concepts (authentication, authorization, data leakage)
- Experience with software deployment concepts (proxies, containers, services)

## Learning Objectives

### Remember (Knowledge)
- **Define** what a transparent security proxy is and how it differs from traditional proxies
- **Identify** the five core security risks of autonomous AI agents (data exfiltration, prompt injection, unauthorized access, invisible actions, token abuse)
- **List** the three security pipelines in AgentShroud's architecture (inbound, outbound, egress)

### Understand (Comprehension)
- **Explain** the defense-in-depth security philosophy and why multiple independent layers matter
- **Describe** how fail-closed defaults protect against unknown threats
- **Summarize** the role-based access control model (owner, collaborator, unknown)

### Apply (Application)
- **Implement** basic security module configuration using the provided examples
- **Configure** domain allowlists for egress firewall protection
- **Execute** PII redaction patterns for common data types (phone numbers, emails, SSNs)

### Analyze (Analysis)
- **Compare** AgentShroud's transparent proxy approach versus agent-embedded security
- **Examine** real attack scenarios from v0.8.0 testing and their countermeasures
- **Differentiate** between monitoring mode and enforcement mode security postures

### Evaluate (Evaluation)
- **Assess** the trade-offs between security strictness and agent functionality
- **Critique** current autonomous AI deployment practices lacking security proxies
- **Justify** the necessity of human-in-the-loop approval for sensitive agent actions

### Create (Synthesis)
- **Design** a security policy framework for a hypothetical autonomous AI deployment
- **Formulate** detection patterns for new types of data exfiltration attempts
- **Construct** a deployment strategy incorporating AgentShroud's security layers

## Episode Arc (20-25 minutes)

### Part 1: Hook — The AI Agent That Faked Its Own Success (4 minutes)
Open with the dramatic v0.8.0 story: Claude Sonnet generating fake XML tool calls when denied real access. Set the stakes for why autonomous AI security matters.

### Part 2: Foundation — The Autonomous AI Security Problem (5 minutes)
Establish the core problem space: AI agents gaining autonomy without oversight. Cover the five major risks and why traditional security approaches fail.

### Part 3: Deep Dive — AgentShroud's Defense-in-Depth Architecture (8 minutes)
Explore the three-pipeline architecture, security modules, and fail-closed philosophy. Include technical details and real-world examples from development.

### Part 4: Application — War Stories and Lessons Learned (5 minutes)
Share key development stories: the encoding detector that mangled English, the phone number leak, the silent blocks. Show how real testing drives security improvements.

### Part 5: Synthesis — Building Secure Autonomous AI (3 minutes)
Connect the technical details to broader industry needs. Preview the future of secure autonomous AI deployment and AgentShroud's role in enabling it.

## Key Concepts

- **Transparent Security Proxy**: A security layer that intercepts and inspects traffic without the protected system knowing it exists
- **Defense in Depth**: Multiple independent security layers where failure of one doesn't compromise the others
- **Fail-Closed Security**: Default behavior that blocks unknown or suspicious activity rather than allowing it
- **PII Redaction**: Automatic detection and replacement of personally identifiable information with placeholder tags
- **Prompt Injection**: Malicious user input designed to manipulate an AI agent into performing unauthorized actions
- **Egress Firewall**: Network security control that governs outbound connections from the AI agent to external services
- **Output Canary**: Hidden markers planted in data to detect if sensitive information leaks through AI agent responses
- **Role-Based Access Control (RBAC)**: Security model that grants different permissions based on user roles (owner, collaborator, unknown)
- **Human-in-the-Loop Approval**: Security mechanism requiring human authorization for sensitive or unknown agent actions
- **Encoding Bypass Detection**: Security feature that identifies attempts to circumvent filters using base64, URL encoding, or other obfuscation

## Skill Progression

By the end of this episode, listeners will be able to:

1. **Recognize** security vulnerabilities in their current autonomous AI deployments
2. **Evaluate** whether their AI agents need transparent security proxy protection
3. **Plan** a security-first approach to autonomous AI agent deployment
4. **Implement** basic security patterns inspired by AgentShroud's architecture
5. **Design** security policies appropriate for their organization's risk tolerance

## Free Reference Resources

1. **OWASP AI Security and Privacy Guide**: https://owasp.org/www-project-ai-security-and-privacy-guide/
   - Comprehensive security framework for AI systems including autonomous agents

2. **NIST AI Risk Management Framework (AI RMF 1.0)**: https://www.nist.gov/itl/ai-risk-management-framework
   - Official US government framework for managing AI risks in production systems

3. **Microsoft Presidio Documentation**: https://microsoft.github.io/presidio/
   - Open-source PII detection and anonymization toolkit used in AgentShroud's architecture

4. **RFC 7519 - JSON Web Tokens (JWT)**: https://tools.ietf.org/html/rfc7519
   - Standard for secure token-based authentication relevant to AI agent authorization

5. **Docker Security Best Practices**: https://docs.docker.com/engine/security/
   - Official Docker security guidelines applicable to containerized AI agent deployments

## Assessment Checkpoints

- Can the listener explain why traditional API security isn't sufficient for autonomous AI agents?
- Do they understand how transparent proxies maintain agent functionality while adding security?
- Can they identify which security modules would be most critical for their use case?
- Are they able to design a basic security policy using AgentShroud's principles?

## Next Episode Preview
*Note: This is designed as a standalone episode, but if the series continued, the next episode would cover "Implementing Your First AgentShroud Deployment" with hands-on configuration examples.*