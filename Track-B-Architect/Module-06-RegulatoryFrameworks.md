# Module 06 — Regulatory Frameworks for AI Security | Track B

**Module duration:** 90 minutes  
**Format:** Presentation + structured gap assessment exercise  
**Audience:** Security architects, compliance leads, risk managers

---

## Learning Objective

By the end of this module, participants will be able to map Microsoft AI agent deployments against four regulatory frameworks (EU AI Act, DORA, NIST AI RMF, ISO 42001), identify compliance obligations that apply to their organization's agent deployments, and translate those obligations into concrete technical controls already available in the Microsoft security stack. Participants in regulated financial institutions will additionally be able to scope the action plan required by the ECB/SSM supervisory letter of 7 July 2026 (SSM-2026-0301).

---

## Module Agenda

| Time | Activity | Type |
|------|----------|------|
| 20 min | Four frameworks, one Microsoft stack: EU AI Act + DORA + NIST AI RMF + ISO 42001 | Presentation |
| 15 min | Mapping Microsoft controls to regulatory obligations | Presentation |
| 45 min | Gap assessment: classify your agent deployments against each framework | Exercise |
| 10 min | Prioritization and remediation roadmap draft | Discussion |

---

## Core Content

1. **EU AI Act — risk classification determines your obligations:** The Act classifies AI systems into four tiers: *Unacceptable risk* (prohibited — biometric surveillance, social scoring), *High risk* (Annex III — HR, law enforcement, critical infrastructure, education), *Limited risk* (chatbots, emotion recognition — transparency obligations only), and *Minimal risk* (spam filters, AI in games). Most Microsoft 365 Copilot agent deployments fall into *Limited risk* (transparency obligations) unless they are used in Annex III contexts. Consequences: up to €15M or 3% of global annual turnover for non-compliance with the obligations of high-risk systems, and up to €35M or 7% for prohibited practices (Article 99).

2. **NIST AI RMF — four functions, continuous cycle:** The AI Risk Management Framework structures AI risk across GOVERN (policies, roles, culture), MAP (context and risk identification), MEASURE (quantification and monitoring), and MANAGE (treatment and response). Unlike the EU AI Act (compliance-based), NIST AI RMF is a voluntary framework focused on operationalization. For Microsoft environments: GOVERN maps to Track B Module 02 (agent governance), MAP maps to Track B Module 01 (agent discovery), MEASURE maps to Track C KQL Library (detection metrics), MANAGE maps to Track C Module 05 (incident response).

3. **ISO 42001 — AI Management System Standard (2023):** The first international standard for AI management systems. Structured like ISO 27001 but focused on AI risk. Key clauses: Clause 4 (organizational context — AI system inventory), Clause 6 (planning — AI risk assessment and treatment), Clause 8 (operation — AI impact assessment), Clause 9 (performance evaluation — monitoring and measurement), Clause 10 (improvement). Certification is possible; many enterprise customers will require it from AI service providers by 2027.

4. **DORA — Digital Operational Resilience Act (Regulation EU 2022/2554):** Mandatory for all EU financial entities (banks, payment institutions, investment firms, insurance). DORA establishes binding requirements for ICT risk management, incident reporting, resilience testing, and third-party ICT provider oversight. AI-enabled threats do not introduce new DORA obligations but dramatically raise the stakes on existing ones: the ECB/SSM supervisory letter of **7 July 2026** (SSM-2026-0301, Claudia Buch) explicitly invokes DORA as the binding framework for its action plan requirement. Banks must submit a concrete AI-enabled threat response plan to their Joint Supervisory Team (JST) by **31 October 2026**. Key DORA articles for agent deployments: Art. 5 (ICT risk management governance — management body accountability), Art. 8 (ICT asset identification and classification — includes agent runtimes and MCP servers), Art. 9 (protection of ICT systems — least privilege, zero-trust for service accounts/APIs), Art. 10 (detection — monitoring of anomalous activities), Art. 11 (ICT response and recovery), Art. 28-30 (third-party ICT provider risk management — applies to every external model API and MCP server). **The Gap Assessment produced in Track B Modules 01–07 is the technical foundation for the ECB-required action plan.**

5. **How the frameworks overlap and where they diverge:**

   | Obligation | EU AI Act | DORA | NIST AI RMF | ISO 42001 |
   |-----------|-----------|------|-------------|-----------|
   | AI / ICT inventory | Art. 49 (registration of high-risk systems) | Art. 8 | GOVERN-1.6 | Annex A.4 |
   | Risk assessment | Article 9 (high-risk systems) | Art. 6 | MAP-5.1 / MEASURE-3.1 | Clause 6.1 / 8.2 |
   | Human oversight | Article 14 | Art. 5 (governance) | GOVERN-3.2 / MAP-3.5 | Annex A.9 |
   | Transparency to users | Article 50 | — | MEASURE-2.8 | Annex A.8 |
   | Incident logging | Article 12 | Art. 10 / Art. 19 | MANAGE-4.3 | Clause 9.1 |
   | Third-party risk | Article 25 | Art. 28-30 | GOVERN-6.1 | Clause 8.1 / Annex A.10 |
   | Resilience testing | — | Art. 24-26 (TLPT in Art. 26) | MEASURE-2.7 | Clause 9.1 |

6. **Microsoft controls that satisfy regulatory obligations directly:**

   | Obligation | Microsoft Control | Where configured |
   |-----------|-----------------|------------------|
   | AI / ICT inventory (all frameworks) | Defender AI Agent Inventory + Agent 365 Registry | Defender XDR → AI Agents |
   | Compliance assessment (EU AI Act, ISO 42001, NIST AI RMF) | **Microsoft Purview Compliance Manager** — premium templates for all 3 frameworks | Purview compliance portal → Compliance Manager |
   | Human oversight (EU Act Art. 14, DORA Art. 5, NIST MAP-3.5) | Admin approval of published agents (Requests) + Tiered Autonomy | Module 02 of this track |
   | Transparency to users (EU Act Art. 50) | Copilot Studio — agent identity disclosure | Agent Builder settings |
   | Incident logging (EU Act Art. 12, DORA Art. 10/19, ISO 9.1) | Microsoft Purview Audit | Purview compliance portal |
   | Risk assessment documentation (ISO 6.1, DORA Art. 6) | Gap Assessment Template (this repo) — doubles as ECB action plan foundation | Track B Templates |
   | Third-party risk (EU Act Art. 25, DORA Art. 28-30) | Power Platform DLP + MCP server audit (AgentsInfo.McpServers) | Module 07 of this track |
   | Detection of anomalous ICT activity (DORA Art. 10) | KQL P01–P05 + Sentinel analytics rules + Defender XDR | Track C KQL Library + Module 05 |
   | Resilience testing (DORA Art. 24-25 TLPT) | Track C Module 06 red team exercises (JadePuffer chain simulation) | Track C Module 06 |

   > **Key tool:** Microsoft Purview Compliance Manager has official premium templates for EU AI Act, ISO/IEC 42001:2023, and NIST AI RMF 1.0, applicable to M365 Copilot, Copilot Studio, Security Copilot, Microsoft Foundry, and ChatGPT Enterprise interactions. Use it as the starting point for any formal compliance assessment against these three frameworks.

---

## ECB/SSM Supervisory Letter — Action Plan Requirement for Financial Institutions

> **Applies to:** Significant institutions supervised by the ECB under the Single Supervisory Mechanism (SSM). Similar requirements are emerging from national supervisors across the EU, UK (PRA/FCA), and international equivalents (FSOC, APRA).

On **7 July 2026**, ECB Chair Claudia Buch issued supervisory letter **SSM-2026-0301** to the CEO of every significant institution, requiring:

1. A comprehensive **action plan** addressing AI-enabled cybersecurity threats, submitted to the Joint Supervisory Team (JST) by **31 October 2026**
2. The action plan must cover six focus areas (Annex 1 of the letter):
   - **Attack surface protection**: ICT asset inventory including third-party software and open-source components; minimisation of internet-facing exposure — maps to **Module 01** (Discover) and **Module 07** (Vendor Risk)
   - **Vulnerability and patch management at scale**: AI-accelerated vulnerability discovery compresses the exploitation window; AI-assisted scanning tools require governance before deployment — maps to **Module 07** point 4 (open source AI platform hardening, CVE-2025-3248)
   - **Monitoring, detection, and AI-enabled defensive capabilities**: strengthened log monitoring, network traffic analysis, and AI-native detection tools — maps to **Module 05** (Detect & Respond) and **KQL Library P01–P05**
   - **Governance, supply chain assurance, and awareness**: management body accountability; third-party ICT provider preparedness — maps to **Module 02** (Govern) and **Module 07** (Vendor Risk)
   - **Defence-in-depth and zero-trust**: zero-trust for users, devices, applications, APIs, and **service accounts** — maps to **Module 03** (Secure Access, CA for agents as service accounts)
   - **Operational resilience**: ransomware and high-speed attack scenario exercises — maps to **Track C Module 06** (JadePuffer chain simulation) and **KQL P05-Q8**

**The Gap Assessment Template produced across Track B Modules 01–07 is the technical foundation for the ECB-required action plan.** Completing this track gives a bank a structured, evidence-based document ready for JST submission, with KQL-validated findings, control gaps, owners, and a 90-day remediation roadmap.

The letter also references the **ESRB warning on systemic cyber risks stemming from frontier AI models** (published the same day) and notes that **post-quantum cryptography** will be addressed in a separate ECB letter.

---

## EU AI Act — What Applies to Microsoft Agent Deployments

### Risk classification decision tree

```mermaid
flowchart TD
    Q1{"Biometric surveillance, social scoring<br/>or subliminal manipulation?"}
    Q1 -- "Yes" --> P["PROHIBITED<br/>Do not deploy"]
    Q1 -- "No" --> Q2{"Used in an Annex III domain?<br/>critical infrastructure, education admission or grading,<br/>employment decisions, essential public services,<br/>law enforcement and justice, democratic processes"}
    Q2 -- "Yes" --> H["HIGH RISK (Annex III)<br/>Full compliance obligations"]
    Q2 -- "No" --> Q3{"Does it interact with humans, and could<br/>users mistake it for a human?"}
    Q3 -- "Yes" --> L["LIMITED RISK<br/>Transparency disclosure required"]
    Q3 -- "No" --> M["MINIMAL RISK<br/>No specific AI Act obligations"]

    classDef stop fill:#d13438,stroke:#333,color:#fff
    classDef high fill:#FF8C00,stroke:#333,color:#24292f
    classDef mid fill:#e6f2fb,stroke:#0078D4,color:#24292f
    classDef low fill:#107C10,stroke:#333,color:#fff
    class P stop
    class H high
    class L mid
    class M low
```

Read it top to bottom; the first question that matches decides the tier.


### High-risk obligations (if Annex III applies)

| Article | Obligation | Microsoft control |
|---------|-----------|------------------|
| Art. 9 | Risk management system documentation | Gap Assessment Template + ISO 42001 process |
| Art. 10 | Data governance — training data quality | Microsoft Foundry data lineage |
| Art. 11 | Technical documentation | Agent 365 Registry + architecture docs |
| Art. 12 | Record keeping (logs, audit trail) | Purview Audit (retention 1–10 years) |
| Art. 13 | Transparency and information to deployers: the provider supplies instructions for use so that deployers can interpret the output (a provider obligation; disclosure to users is Art. 50) | Agent 365 Registry + provider documentation |
| Art. 14 | Human oversight — must be able to override | Tiered Autonomy + Logic App revocation |
| Art. 17 | Quality management system | ISO 42001 management system |

---

## OWASP AI Exchange — GUARD Model Mapping

The OWASP AI Exchange (owaspai.org) is the most comprehensive open-source technical reference for AI security, feeding directly into ISO/IEC 27090, ISO/IEC 27091, and the EU AI Act. Its **GUARD operational model** (Govern, Understand, Adapt, Reduce, Demonstrate) is a practitioner framework complementary to NIST AI RMF — where NIST describes what to do, GUARD describes how an organization operationalizes it. The table below maps GUARD to Agent Zero controls and to NIST AI RMF functions.

| GUARD Step | What it means | Agent Zero implementation | NIST AI RMF mapping |
|-----------|--------------|--------------------------|---------------------|
| **Govern** | Establish AI program oversight, policies, roles, compliance checking, security education | Track B Module 02 (governance model, Entra Agent ID ownership, lifecycle policy) + Track A all modules (executive decision framework) | GOVERN-1.4, GOVERN-2.1 |
| **Understand** | Threat model per use case, identify applicable threats via decision tree, distinguish organizational vs. supplier responsibilities | Track B Module 01 (agent discovery) + Gap Assessment Template (Domain risk scores) + MAESTRO 7-layer analysis | MAP-1.1, MAP-4.2 |
| **Adapt** | Extend existing security programs to include AI-specific threats, integrate AI security testing, enhance supply chain management | Track B Modules 03-07 (CA for agents, DLP, detection, vendor risk) extending existing IAM/DLP/SOC programs | MEASURE-2.7, GOVERN-6.1 |
| **Reduce** | Minimize sensitive data exposure, limit unwanted model behavior impact, manage privileges, apply human oversight | Purview DLP + SharePoint AM (data) + Tiered Autonomy + Logic App revocation (behavior) + APIM allow-list (channels) | MANAGE-1.3, MANAGE-2.4 |
| **Demonstrate** | Provide transparency through testing, document risk assessments, show compliance evidence, communicate control effectiveness | Gap Assessment Template (evidence base) + KQL P01-P05 (measurable detection coverage) + Purview Compliance Manager templates | MEASURE-1.2, MEASURE-2.8 |

**Key OWASP AI Exchange concepts adopted in this repo:**

- **Lethal Trifecta** (Track A Module 04): three conditions that must coexist for agent-mediated exfiltration — attacker-controlled input + access to sensitive data + outbound channel. Removing any one leg collapses the risk.
- **Decision tree for threat applicability**: the OWASP AI Exchange provides 6 questions to determine which threat categories apply to a given agent deployment (Is the model GenAI with untrusted input? Does the system insert augmentation data? Does the model trigger actions?). Use this as a complement to the EU AI Act risk classification tree in this module.
- **Agentic AI "four key properties"** (Action, Autonomy, Complexity, Multi-system): maps directly to why MAESTRO and Agent Zero cover 7 domains rather than a single control domain.

Reference: OWASP AI Exchange, owaspai.org — CC0 1.0 (no copyright restrictions).

---

## Autonomous systems and the regulatory gap: what no framework covers yet

The four frameworks in this module (EU AI Act, DORA, NIST AI RMF, ISO 42001) were calibrated for human-operated AI systems and human decision timelines. They remain applicable to autonomous agents, but three concrete gaps appear when the system acts without continuous supervision. Each one is an actionable item for the compliance program, not a theoretical discussion.

**1. The incident taxonomy does not distinguish who decided.** DORA Art. 19, NIS2, and EU AI Act Art. 73 all require reporting significant incidents, but none defines a field for the degree of autonomy involved. Without that field, an incident where an agent executed an action outside its scope is recorded identically to a human configuration error, and the organization loses the one metric that shows whether its autonomy model is correctly calibrated. Practical step: extend the internal incident taxonomy with a three-value field.

| Value | Definition | What it triggers |
|-------|-----------|------------------|
| Human-directed | A person explicitly instructed the action | Standard incident response |
| Agent-initiated, in scope | The agent decided autonomously, within its autonomy tier and approved permissions | Incident response + review of the tier design |
| Agent-initiated, out of scope | The agent acted beyond what was authorized, through injection, drift, or scope error | Incident response + governance review + kill switch evaluation |

The third value is the only one that should escalate to governance review rather than incident response alone. If your current taxonomy does not distinguish it, those cases are being closed as configuration failures.

**2. Cross-border liability follows the organization, not the agent.** An agent acting on systems in another jurisdiction creates obligations for the organization that deployed it, regardless of whether the action was intended or whether an operator was present. In international law this is articulated as a duty of due diligence: whoever operates from your jurisdiction answers for foreseeable transboundary harm. The operational reading for an architect: the geographic reach of an agent's tools is a compliance decision, not just a technical one. Document in the governance registry (Module 02) which jurisdictions each agent can reach through its connectors and MCP servers, and treat any expansion of that reach as a change requiring legal review, not just technical approval.

**3. Autonomous defensive tooling has the same profile as offensive tooling.** An autonomous pentesting or red teaming agent is technically indistinguishable from an autonomous attacker: it enumerates, exploits, and moves laterally, with credentials and extended network access. The precedent public policy literature cites explicitly is Cobalt Strike, a legitimate pentesting tool whose pirated versions became a standard instrument of organized crime, forcing its creator to actively manage access and coordinate with law enforcement. Requirements before deploying any offensive security agent, whether built in-house or from a vendor: written authorization with explicit scope (network ranges, systems included and excluded, time window), a tested kill switch with measured RTO (Module 02, point 10), and logging of every action with the same retention applied to an incident. Track C Module 06 applies this rule in its red team exercises.

**Assurance case: the format regulation will ask for next.** Critical industries (aerospace, nuclear) have required an *assurance case* for decades: a structured argument, backed by evidence, supporting the claim that a system is safe enough to operate. AI public policy is moving toward requiring the same for high-risk autonomous systems, including pre-deployment authorization conditioned on that documentation. The Gap Assessment in this track already has the structure of an incomplete assurance case: it contains the claim (this agent can operate), the evidence (KQL findings, validated configuration, verified controls), and the gaps (what is missing). What it lacks to formally be one is the explicit argument connecting evidence to claim. When closing the Gap Assessment, write one paragraph per domain answering a single question: why is this evidence sufficient to support the claim that this risk is controlled. That paragraph is exactly what an auditor or supervisor will ask for, and it is what is missing from most AI compliance files today.

Reference: HACCA report (2026), Section 6 (Guardrails for HACCA Development and Deployment) and Section 7 (Key Recommendations).

---

## NIST AI RMF — Mapping to This Repository

| RMF Function | Core Activity | Repo Coverage |
|-------------|--------------|---------------|
| **GOVERN** | Policies, roles, accountability | Track B Module 02 — governance model |
| **MAP** | Identify AI context, use cases, risks | Track B Module 01 — agent discovery |
| **MEASURE** | Quantify and monitor risk | Track C KQL Library — detection metrics |
| **MANAGE** | Treat risk, respond to incidents | Track C Module 05 — detect & respond |

**Specific NIST AI RMF subcategories covered by this repo:**

- `GOVERN-1.4` — The risk management process is established through transparent policies, procedures and controls ← Module 02 governance model
- `MAP-3.5` — Processes for human oversight are defined, assessed and documented ← Tiered Autonomy + Module 05 Logic App
- `MANAGE-2.4` — Mechanisms to supersede, disengage or deactivate an AI system ← Module 02 kill switch + Module 05 Logic App
- `GOVERN-1.6` — Mechanisms are in place to inventory AI systems ← Module 01 AgentsInfo KQL
- `MAP-5.1` — Likelihood and magnitude of each identified impact ← Gap Assessment Template Domain risk scores
- `MEASURE-2.4` — Functionality and behavior of the AI system are monitored in production ← P05 analytics rules + behavioral baselines
- `MANAGE-4.3` — Incidents and errors are tracked, responded to and documented ← Module 05 playbook + Purview Audit

**Gaps not yet covered by this repo:**
- AI impact assessments for high-risk deployments (AIIA): the AI RMF has no single subcategory for it, and EU AI Act Article 27 (fundamental rights impact assessment) is the closest obligation
- `GOVERN-6.1` — Policies for third-party AI risk (→ Module 07 of this track)
- `MEASURE-2.11` — Fairness and bias evaluation (outside scope of security focus)

---

## ISO 42001 — Implementation Checklist

Use this checklist as a pre-audit readiness assessment. Each item maps to a clause and a repo artifact.

| Clause | Requirement | Repo Artifact | Status |
|--------|-------------|---------------|--------|
| 4.3 | AI system inventory scope defined | Module 01 — agent discovery | ☐ |
| 6.1 | AI risk assessment process documented | Gap Assessment Template | ☐ |
| 6.2 | AI objectives with measurable targets | Domain risk scores in Gap Assessment | ☐ |
| 8.3 | AI impact assessment for significant changes | Gap Assessment — Domain 01 | ☐ |
| 8.4 | Measures to address AI risks | Track C Module 03-04 controls | ☐ |
| 8.6 | Third-party AI system controls | Module 07 — Vendor Risk (this track) | ☐ |
| 9.1 | Monitoring, measurement, and evaluation | Track C KQL Library + analytics rules | ☐ |
| 9.2 | Internal audit of AI management system | Gap Assessment — annual re-run | ☐ |
| 10.1 | Nonconformity and corrective action | Incident Response Playbook (Track C) | ☐ |

---

## Lab Exercise — Classify Your Agent Deployments

For each agent in your Agent 365 Registry (use P01-Q1 output from Module 01):

**Step 0 — DORA scoping (financial institutions only):**
```
Is your organization a significant institution supervised by ECB/SSM?  ☐ Yes  ☐ No
ECB action plan deadline: 31 October 2026
JST contact: ________________
Gap Assessment sections that map to action plan focus areas:
  Attack surface (Module 01 + 07):     ☐ complete  ☐ gap
  Detection (Module 05 + KQL P01-P05): ☐ complete  ☐ gap
  Governance + supply chain (Module 02 + 07): ☐ complete  ☐ gap
  Zero-trust / service accounts (Module 03): ☐ complete  ☐ gap
  Resilience exercises (Track C Module 06):  ☐ complete  ☐ gap
```

**Step 1 — EU AI Act classification:**
```
Agent name: ________________
Use case: ________________
Risk tier: ☐ Prohibited ☐ High risk ☐ Limited risk ☐ Minimal risk
Annex III domain (if high risk): ________________
Compliance gap: ________________
```

**Step 2 — NIST AI RMF coverage:**
```
GOVERN gap: ________________
MAP gap: ________________
MEASURE gap: ________________
MANAGE gap: ________________
```

**Step 3 — ISO 42001 readiness (0-10 scale per clause):**

| Clause | Score | Gap |
|--------|-------|-----|
| 4.3 Inventory | /10 | |
| 6.1 Risk assessment | /10 | |
| 8.4 Risk controls | /10 | |
| 9.1 Monitoring | /10 | |

---

## Closing Questions

- If your organization deploys a Copilot Studio agent used for employee performance evaluation, what EU AI Act tier applies and what are the three most urgent compliance obligations?
- Which NIST AI RMF function is most mature in your current deployment? Which is the largest gap?
- An auditor asks for evidence that your AI systems have human override capability. What Microsoft artifacts would you produce?

---

## Connection to Module 07

Regulatory frameworks require third-party AI risk management (EU AI Act Art. 25, NIST GOVERN-6.1, ISO 42001 Clause 8.1 and Annex A.10). The next module covers how to evaluate vendors and MCP server providers before connecting them to your agent environment.

→ [Module 07 — Vendor & Third-Party AI Risk](./Module-07-VendorRisk.md)
