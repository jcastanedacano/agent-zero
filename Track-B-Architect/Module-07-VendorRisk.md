# Module 07 — Vendor & Third-Party AI Risk | Track B

**Module duration:** 90 minutes  
**Format:** Presentation + vendor evaluation exercise  
**Audience:** Security architects, procurement leads, risk managers

---

## Learning Objective

By the end of this module, participants will be able to evaluate third-party AI vendors and MCP server providers using a structured security checklist, use KQL to audit which external AI endpoints their agents already connect to, and document third-party AI risk in the format required by EU AI Act Article 25 and NIST AI RMF GOVERN-6.1.

---

## Module Agenda

| Time | Activity | Type |
|------|----------|------|
| 15 min | The third-party AI attack surface: MCP servers, plugins, model APIs, AI-as-a-service | Presentation |
| 15 min | Vendor evaluation framework: 5 areas, 22 questions | Presentation |
| 50 min | Lab: audit existing external AI connections in your tenant + score one vendor | Exercise |
| 10 min | Remediation roadmap for vendor gaps | Discussion |

---

## Core Content

1. **Third-party AI risk is supply chain risk:** Every MCP server your agent connects to, every external model API it calls, and every AI plugin it loads is a potential supply chain entry point. The attack surface is wider than traditional software supply chain because: (a) AI model weights can be backdoored before delivery; (b) MCP server tools can be updated remotely without your knowledge; (c) model responses can be manipulated if the provider is compromised. MITRE ATLAS `AML.T0051` (prompt injection via third-party content) and `AML.T0040` (model extraction) are both supply chain vectors.

2. **Azure API Management as MCP server gateway — the enforcement architecture:** Identifying and assessing MCP servers (point 1, Area D checklist) is necessary but not sufficient without a network enforcement point. The Microsoft-recommended architecture places approved MCP servers **behind Azure API Management (APIM)**: APIM acts as the single entry point for all MCP tool invocations, enforcing: (a) allow-list policy — only MCP servers registered in APIM can be reached by agents, all others are blocked at the network layer; (b) rate limiting per agent identity — preventing a single agent from flooding a tool; (c) authentication enforcement — agents must present a valid token before APIM forwards the request to the MCP server; (d) request/response logging — every tool call is logged in APIM for audit. Learn does not document that APIM log as a `CloudAppEvents` source: it documents `ExecuteToolByGateway` for MCP invocations routed through the Agent 365 Tooling Gateway, and lists tool activity observability for an APIM gateway connected to Agent 365 only on the AI Gateway tier (not on API Management v2 tiers). Without APIM (or an equivalent API gateway), MCP server allow/block decisions exist only as governance policies — an agent can bypass them by connecting directly to an MCP endpoint if it knows the URL. APIM makes the allow-list a technical enforcement boundary, not just a policy statement. Configuration path: Azure API Management → APIs → MCP servers → Create MCP server → Expose an existing MCP server (or Expose a REST API as an MCP server), then apply `validate-jwt` policy + rate limit + logging in the MCP server's policies. APIM only governs the traffic that is sent to it: each existing agent tool or MCP client must be re-pointed manually to the APIM MCP server URL (Foundry does not rewrite existing tool endpoints), and blocking direct connections to the original servers takes a separate network control.

   ```mermaid
   flowchart TB
       AG["Agent"]
       GW["Azure API Management<br/>single entry point for MCP tools<br/>allow-list, token check (validate-jwt)<br/>rate limit per agent identity, logging"]
       BYP["Without a gateway, an agent that<br/>knows the URL connects directly:<br/>allow and block exist only as policy"]
       MCP["Approved MCP server<br/>registered in APIM"]
       BLK["Other MCP servers<br/>blocked at the network layer"]
       LOG["Every tool call is logged in APIM<br/>ExecuteToolByGateway in CloudAppEvents<br/>is documented for the Agent 365<br/>Tooling Gateway, not for APIM logs"]
       AG -- "every MCP tool call" --> GW
       AG -. "no gateway" .-> BYP
       GW -- "registered and authenticated" --> MCP
       GW -. "not registered" .-> BLK
       GW --> LOG
       classDef blue fill:#0078D4,stroke:#333,color:#fff
       classDef purple fill:#5E2750,stroke:#333,color:#fff
       classDef green fill:#107C10,stroke:#333,color:#fff
       classDef orange fill:#FF8C00,stroke:#333,color:#24292f
       class AG,MCP,LOG blue
       class GW,BLK green
       class BYP orange
   ```

   **How to read it.** Every agent call to an MCP server goes through the gateway, which allows only registered servers, checks the token, rate-limits per agent identity and logs the call. The orange box is the case without it: the allow-list is then only a governance statement that an agent can bypass by connecting directly. The gateway is what turns the allow-list into a technical boundary.

3. **The MCP server risk profile:** When an agent connects to an MCP server, it declares tools it can invoke at runtime. Those tools execute in the context of the agent's identity — with the agent's permissions. A malicious or compromised MCP server can: inject instructions into tool responses (indirect prompt injection / XPIA), exfiltrate data through tool return values, escalate privilege through tool chain abuse. Microsoft's own documentation warns: *"When you connect to non-Microsoft MCP servers, you do so at your own risk. MCP implementations are vulnerable to attacks, cascading failures, and loss of human oversight."* The `AgentsInfo.McpServers` field in Defender Advanced Hunting is your inventory of connected external MCP servers. If it's not empty and the server isn't internal, it needs a vendor assessment.

   > **Microsoft MCP certification path:** Microsoft requires third-party MCP servers to undergo certification through the Power Platform connector certification program before being made available to all users (Learn now labels this the legacy process, usable until the end of 2026, and describes a newer Partner Center submission process in preview). Certification is not the only route into the Microsoft 365 admin center **Agents** > **Tools** registry: it also holds approved custom MCP servers, including your organization's own bring-your-own (BYO) servers registered with Agent 365 (preview, admin approval required) and servers discovered from a connected Azure AI Gateway or LiteLLM gateway (preview), and IT admins can allow or block registered servers at the tenant level. An MCP server connected directly to an agent outside those governed paths bypasses this control, because Learn states that blocking does not revoke direct access to the server's endpoint. Reference: [Microsoft MCP server certification](https://learn.microsoft.com/microsoft-copilot-studio/mcp-server-certification) (legacy process), [Microsoft MCP server certification overview](https://learn.microsoft.com/mcp-servers/mcp-certification) (preview), [Bring your own (BYO) MCP server](https://learn.microsoft.com/microsoft-agent-365/admin/manage-byo-mcp-server).

4. **Open source AI development platforms as attack surface:** Beyond commercial MCP servers and model APIs, organizations increasingly run open source AI agent platforms — Langflow, Flowise, n8n, Dify, LangGraph — often on internet-accessible infrastructure without hardening. CVE-2025-3248 (Langflow, unauthenticated RCE) demonstrated that AI development platforms left internet-exposed are high-value attack entry points: they provide direct code execution in an environment that already has credentials, model access, and data connections configured. The JadePuffer ransomware campaign (Sysdig, 2026) used this exact entry point to launch a fully autonomous multi-stage attack. Hardening requirements for open source AI platforms: disable unauthenticated endpoints, require MFA for all administrative access, apply network segmentation (no public internet exposure without WAF), treat them as critical infrastructure in the vulnerability management program, and include them in the vendor assessment process even if self-hosted. Add a row to the AI-as-a-service vendor categories table for this risk tier.

5. **Model layer controls for Microsoft Foundry deployments:** When agents use models deployed in Microsoft Foundry, the model layer itself has security controls independent of identity and network: (a) **Prompt shields** — detect jailbreak attempts and indirect prompt injection before the model processes the input; (b) **Content filters** — block harmful outputs across hate, violence, self-harm, and sexual categories with configurable severity thresholds; (c) **Groundedness detection** — flag model responses that are not grounded in the provided context (hallucination detection); (d) **Protected material detection** — identify model outputs that reproduce copyrighted content. These are configured in Microsoft Foundry → project → Build → Guardrails and assigned to each model deployment or agent. For vendor assessment: require documentation of equivalent controls from any external model provider (Area B of the 22-question checklist).

6. **Model API risk — what you don't control:** When your agent calls an external model API (non-Microsoft), you don't control the model weights, the inference infrastructure, the logging policy, or the data retention. Key questions: Does the provider log your prompts? Does the provider use your data for training? Is the model's safety training documented? Has the model been independently red-teamed? For Microsoft environments: Azure OpenAI and Microsoft Foundry are the approved paths — external model APIs require explicit approval and security assessment.

   > **Coverage update (preview, re-checked December 2026):** Purview now supports a data connector for **Anthropic Claude (Enterprise)**, alongside Copilot, Copilot Studio, and ChatGPT Enterprise. Once configured, Claude interactions appear as another monitored AI application in Activity Explorer — who used it, when, and what content was involved — with audit, data classification, DSPM for AI reports, Insider Risk Management, Communication Compliance, eDiscovery, retention and Compliance Manager. Purview DLP and sensitivity labels are not supported for this connector, and it requires pay-as-you-go billing. This narrows, but does not close, the "what you don't control" gap above: it gives visibility into the interaction (prompt/response content, timing, user), not into the provider's training data use or model weight security, which remain contractual and Area B checklist questions. If Claude Enterprise is a vendor under evaluation, enabling this connector before go-live turns Area A (Data Security & Privacy) from a paper assessment into one with actual telemetry. Reference: [Use Microsoft Purview to manage data security & compliance for Anthropic Claude (Enterprise)](https://learn.microsoft.com/purview/ai-claude-enterprise), Microsoft Learn.

7. **AI-as-a-service vendor categories and their risk profiles:**

   | Vendor type | Examples | Risk profile | Key concern |
   |------------|---------|-------------|------------|
   | Foundation model API | OpenAI, Anthropic, Cohere | High — data leaves tenant | Prompt logging, data retention |
   | MCP server provider | Zapier, Composio, custom | High — tool execution in agent context | Tool injection, credential exposure |
   | AI plugin provider | Copilot plugins, Teams apps | Medium — runs in M365 context | Permission scope, data access |
   | AI-enhanced SaaS | Salesforce AI, ServiceNow AI | Medium — embedded AI in existing tool | Existing vendor review + AI addendum |
   | On-prem / self-hosted | Ollama, LM Studio | Low cloud risk — endpoint risk instead | Endpoint security, no audit trail |
   | **Open source AI platform** | **Langflow, Flowise, n8n, Dify** | **Critical — RCE if internet-exposed** | **CVE-2025-3248 class vulns, unauthenticated access** |

8. **Regulatory requirements for third-party AI:**
   - **EU AI Act Art. 25:** Importers and distributors of high-risk AI systems must verify supplier compliance documentation. For operators (organizations using AI): contractual obligations must require providers to maintain compliance.
   - **NIST AI RMF GOVERN-6.1:** Organizational policies require AI risk management of third-party entities.
   - **ISO 42001 Clause 8.1 and Annex A.10:** Externally provided AI systems and components must be controlled. Documented requirements must be communicated to external providers.
   - **CIS Controls v8.1 Control 2 (Software Asset Inventory) + AI-BOM:** Agent software stacks — orchestration frameworks, MCP clients/servers, SDKs, LLM clients, tool dependencies — are software assets requiring versioned inventory. A change in a SaaS model or a local library dependency can alter agent decision-making; rigorous tracking of these components is required (CIS Controls AI Agent Companion Guide, 2026, Control 2 — Agent Applicability). The industry standard artifact for this inventory is the **AI Bill of Materials (AI-BOM)** — a machine-readable manifest (JSON or SPDX format) that lists: (a) base model name and version, including quantization or fine-tune applied; (b) training dataset provenance and known data licenses; (c) fine-tuning lineage (what data was used, by whom, and when); (d) orchestration framework and version; (e) MCP servers and tool plugins with their version hashes. An AI-BOM is the AI equivalent of an SBOM (Software BOM) and satisfies the same regulatory intent. Under EU AI Act Article 11 (technical documentation) and NIST AI RMF MAP-4.1, providers of high-risk AI systems must document system components — an AI-BOM is the concrete artifact that satisfies this requirement. Practical step: require AI-BOM delivery as a contract term in Area B of the 22-question checklist (question B4 — training data provenance). For internal deployments on Microsoft Foundry, the Model Card available in the Azure AI Model Catalog serves as a partial AI-BOM; supplement it with your fine-tuning documentation.
   - **CIS Controls v8.1 Control 15 (Service Provider Management):** Every external MCP server, foundation model API, and AI-as-a-service provider is a service provider under CIS 15. The 22-question framework in this module (Areas A–E) satisfies the structured assessment requirement. CIS 15.2 requires establishing a process to monitor and validate service provider security controls — map Area D questions to this ongoing monitoring obligation.

9. **Availability attacks — Denial-of-Wallet and sponge examples:** Supply chain controls protect the integrity of the model and the data, but there is a class of attack that targets the operating budget and service availability instead. A **sponge example** is an input engineered to maximize inference compute cost: prompts that activate maximum attention paths in the transformer, reasoning chains the model expands indefinitely, or recursive structures that exploit the context window. The result is extreme latency and token consumption far above expectations. A **Denial-of-Wallet** escalates this into a sustained attack: an external actor floods a paid API endpoint (Azure OpenAI billed per token) with high-cost sponge examples, exhausting the monthly budget before a cost alert fires. The difference from a traditional DoS is that the service does not go down — it keeps responding, but accumulated cost can reach tens of thousands of dollars within hours. Applicable controls: (a) **APIM rate limiting per identity** — the tokens-per-minute (TPM) limit configured in Azure APIM per agent identity prevents a single agent or external caller from consuming disproportionate quota; (b) **Azure Cost Management alerts** — real-time alerts when Azure OpenAI consumption exceeds 50% and 80% of the monthly budget; configure in Azure Cost Management + Billing → Cost alerts → Add a budget alert per service; (c) **Input length pre-filter** — Prompt Shield and APIM policies can reject inputs exceeding a token count threshold before they reach the model; (d) **Deployment quotas** — in Microsoft Foundry → deployment settings, configure TPM quotas per deployment to isolate consumption across production, development, and third-party agents. APIM rate limiting (point 2 of this module) is the primary control; cost alerts are the detective control for when rate limiting is not enough. Reference: CLLMSE §1.6 — Availability Attacks; OWASP LLM Top 10 2025 — LLM10 Unbounded Consumption.

10. **KYC for agent identities — the control the supply chain does not have yet:** KYC (Know Your Customer) protocols at cloud providers, financial institutions, and model APIs are designed to verify people. The primary check is a valid payment method; enterprise accounts add a business registration or tax identifier. None of those controls answers the three relevant questions when the party transacting is an agent: who is the responsible human operator, is the agent still operating in that operator's interest, and has the agent been altered since it was registered. This gap matters for two opposite reasons and both apply to your organization. As external risk: it is the vector by which a malicious actor acquires compute, inference capacity, and services with no possible attribution. As your own obligation: it is the emerging regulatory requirement you will have to meet once your own agents start consuming third-party services autonomously.

    **What can be implemented today in the Microsoft stack:**

    - **Operator attestation via Entra Agent ID + sponsor** (Module 02, point 7): every agent identity has an assigned responsible human, and Lifecycle Workflows guarantees that assignment never falls vacant when the sponsor leaves the organization. This is the functional equivalent of the deployer verification that agent KYC will require.
    - **Per-agent attribution on every external call:** APIM with `validate-jwt` and a distinct subscription key per agent identity. An API key shared across agents destroys attribution in both directions: you cannot tell which agent made the call, nor revoke one without cutting off all of them. This is the most common misconfiguration when several agents consume the same external provider.
    - **Detection of anomalous resource acquisition:** an Azure Cost Management budget per deployment with alerting on relative deviation, not just an absolute threshold. An agent that doubles its compute consumption in 24 hours with no workload change is the signal; an absolute threshold misses it if the budget is generous. This complements point 9 (Denial-of-Wallet), which covers the same control from the external attack perspective.
    - **No payment instruments in the hands of the agent:** no agent should hold credentials that let it complete a purchase or a financial transaction autonomously. Any procurement flow must route through tier 3 of Tiered Autonomy, with prior human approval. This is an architecture decision, not a configuration option, and it belongs in the governance registry in writing.

    **Model weight security as a vendor question:** for proprietary models, the weights are the asset whose theft transfers full capability to a third party without needing to replicate the training. The industry reference practice is a tiered security model calibrated against adversaries of increasing sophistication, from the opportunistic criminal to the highest-capability state operation: isolated weight storage, confidential computing to protect them during use, zero-trust architecture with hardware-enforced controls, insider threat programs with behavioral monitoring, and data-center-level upload limits (frontier weights are measured in terabytes, which makes the egress limit an effective control that extends exfiltration from days to months). For your vendor assessment this translates into one question and one consequence: ask for the documented weight security posture, and understand that if you use an open-weight or self-hosted model that responsibility transfers entirely to your organization, with no exception or nuance.

    Reference: HACCA report (2026), Recommendation V, "Strengthen model, compute, and financial access controls" and "Model Weight Security"; CIS Controls v8.1 Control 15; DORA Art. 28-30.

11. **Per-user licensing changes the vendor question from "how many agents" to "how many people":** Microsoft Agent 365 licenses by user, not by deployed agent — deploying another agent adds no incremental license cost, and the platform activates in a tenant once at least one user holds a qualifying license. This has a direct governance consequence that a per-agent licensing conversation misses: **licensing cost scales with people, but risk scales with agents.** An organization can be fully licensed and still have an ungoverned agent sprawl, because the license was never the constraint. The practical implication for this module's vendor evaluation: do not treat "how is this licensed" as a procurement-only question — ask every vendor, including internal platform teams, what specifically changes as agent count grows if the license does not. If the answer is nothing (no per-agent review trigger, no scaling control), that is a governance gap independent of the license itself, and it belongs in the Gap Assessment alongside the 22-question vendor scorecard. Distinguish this from **delegated (on-behalf-of) agents**, whose access rides entirely on the invoking user's existing license and Conditional Access policy, versus **autonomous agents**, which authenticate with their own identity and therefore need their own sponsor, lifecycle, and access review regardless of how the platform itself is licensed — the licensing model does not remove the governance requirements from Module 02.

---

## Vendor Evaluation Framework — 5 Areas, 22 Questions

Use this checklist before connecting any external AI vendor to your agent environment.

### Area A — Data Security & Privacy

| # | Question | Pass criterion |
|---|----------|----------------|
| A1 | Does the vendor log inference requests (prompts + responses)? | Log retention ≤ 30 days or opt-out available |
| A2 | Is your data used to train or fine-tune the vendor's models? | Contractual prohibition on training use |
| A3 | Does the vendor process data in your region? | Data residency matches your compliance requirements |
| A4 | What is the vendor's data breach notification SLA? | ≤ 72 hours (GDPR requirement) |

### Area B — Model Security

| # | Question | Pass criterion |
|---|----------|----------------|
| B1 | Has the model been independently red-teamed? | Published red team report or third-party attestation |
| B2 | Does the vendor have documented safety training and alignment process? | Published model card or safety documentation |
| B3 | Can the model be fine-tuned by other customers on your data? | No cross-customer fine-tuning |
| B4 | Is the model supply chain (training data provenance) documented? | Data lineage report available (AI-BOM delivered as a contract term — see point 8) |
| B5 | What is the provider's documented security posture for model weights? | Isolated weight storage, access logging, insider threat program, data-center egress limits. For open-weight or self-hosted models this responsibility transfers entirely to your organization — score as Fail unless *you* implement it |

### Area C — Access & Identity

| # | Question | Pass criterion |
|---|----------|----------------|
| C1 | How does the vendor authenticate API calls? | API key scoped per customer, or Entra-based auth |
| C2 | Does the vendor support key rotation without service interruption? | Key rotation < 4h downtime |
| C3 | Is access logging available for all API calls? | Per-call audit log exportable to your SIEM |
| C4 | Can access be revoked instantly (kill switch)? | Access removed < 5 minutes (identity disabled, credentials removed; tokens already issued expire within their lifetime) |
| C5 | Can the provider verify and revoke identity at the individual agent level, or only via a shared tenant key? | Per-agent identity attribution and revocation supported. A shared key means no forensic attribution and no granular revocation — document as an accepted gap if unavoidable |

### Area D — MCP Server Specific (if applicable)

| # | Question | Pass criterion |
|---|----------|----------------|
| D1 | Are tool definitions static or can they be updated remotely? | Static or change-controlled with notification |
| D2 | Does the MCP server execute code in your tenant or the vendor's environment? | Documented execution boundary |
| D3 | What data does the MCP server send back to the vendor on tool invocation? | Disclosed in data processing agreement |
| D4 | Is the MCP server open source or auditable? | Source available or security audit report |

### Area E — Compliance & Governance

| # | Question | Pass criterion |
|---|----------|----------------|
| E1 | Does the vendor hold ISO 27001 or SOC 2 Type II? | Current certificate < 12 months old |
| E2 | Does the vendor have an AI-specific security policy? | Published AI security posture documentation |
| E3 | Is there a documented incident response process for AI-specific incidents? | SLA for AI model compromise notification |
| E4 | Does the vendor contractually accept liability for AI-specific risks? | AI liability clause in contract |

**Scoring:** Each "Pass" = 1 point. Score interpretation:
- 20–22: Approved for production use
- 16–19: Conditional approval — remediate gaps within 90 days
- 11–15: Limited use only — no sensitive data; remediation required before expansion
- < 11: Do not connect. Escalate to CISO.

### Evaluation flow at a glance

```mermaid
flowchart TB
    S["External AI vendor or<br/>MCP server: proposed, or<br/>found connected by the<br/>lab queries"]
    CK["Checklist: areas A to E<br/>22 questions, one point per Pass<br/>Area D, MCP Server Specific,<br/>only if applicable"]
    Q1{"Score 20 to 22?"}
    O1["Approved for<br/>production use"]
    Q2{"Score 16 to 19?"}
    O2["Conditional approval<br/>remediate gaps within 90 days"]
    Q3{"Score 11 to 15?"}
    O3["Limited use only, no sensitive<br/>data, remediation required<br/>before expansion"]
    O4["Below 11: do not connect<br/>escalate to CISO"]
    S --> CK
    CK -- "total score out of 22" --> Q1
    Q1 -- "Yes" --> O1
    Q1 -- "No" --> Q2
    Q2 -- "Yes" --> O2
    Q2 -- "No" --> Q3
    Q3 -- "Yes" --> O3
    Q3 -- "No" --> O4
    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class S blue
    class CK,Q1,Q2,Q3 purple
    class O1 green
    class O2,O3,O4 orange
```

**How to read it.** Every vendor or MCP server goes through the same 22 questions and the number of Pass answers decides the outcome. Read the decisions as a staircase: the first score band the total fits is the approval status. Only 20 to 22 is approved outright; anything lower carries a remediation condition or a stop, and a score below 11 is escalated to the CISO.

---

## Lab Exercise

### Step 1 — Audit existing external AI connections in your tenant

Run this query to identify agents with external MCP servers already connected. `McpServers` captures only a subset of MCP connections (book, Appendix D); the full count filters `DeclaredTools` by `type == "RemoteMCPServer"`, so treat this result as a lower bound. `OwnerDisplay` also ignores an `Owners` value that holds only the all-zeros GUID.

Run the query:

```kql
// Query 1: Agent inventory with MCP server connections (from AgentsInfo)
AgentsInfo
| where Timestamp > ago(30d)
| summarize arg_max(Timestamp, *) by AgentId
| where not(isnull(McpServers)) and array_length(McpServers) > 0
| extend OwnersStr = tostring(Owners)
| extend OwnerDisplay = iff(isnull(Owners) or array_length(set_difference(parse_json(tostring(Owners)), dynamic(["00000000-0000-0000-0000-000000000000"]))) == 0, "UNASSIGNED", OwnersStr)
| extend McpServerCount = array_length(McpServers)
| project
    Name, Platform, OwnerDisplay, LifecycleStatus,
    McpServerCount, McpServers,
    RiskNote = "Agent has external MCP server connections — vendor assessment required"
| sort by McpServerCount desc
```

```kql
// Query 2: Live MCP tool invocations (ExecuteToolByGateway: calls routed through the Agent 365 Tooling Gateway)
// Use this to monitor which MCP tools agents actually called at runtime
CloudAppEvents
| where TimeGenerated > ago(7d)
| where ActionType == "ExecuteToolByGateway"
| extend AgentName = tostring(RawEventData["AgentName"])
| extend McpServerName = tostring(RawEventData["McpServerName"])
| extend ToolName = tostring(RawEventData["ToolName"])
| extend CallerIdentity = AccountDisplayName
| summarize
    InvocationCount = count(),
    DistinctTools = dcount(ToolName),
    ToolList = make_set(ToolName),
    LastCall = max(TimeGenerated)
    by AgentName, McpServerName, CallerIdentity
| sort by InvocationCount desc
```

For each MCP server found in Query 1: check whether a vendor assessment exists in your vendor registry. Query 2 shows which tools were actually invoked — prioritize assessments for servers with highest invocation counts and broadest tool usage.

---

### Step 2 — Score one vendor using the 22-question checklist

Pick the highest-priority external AI connection from Step 1. Complete the Area A–E checklist. Document:

```
Vendor name: ________________
Connection type: ☐ Foundation model API ☐ MCP server ☐ AI plugin ☐ AI-enhanced SaaS
Total score: ___ / 22
Approval status: ☐ Approved ☐ Conditional ☐ Limited use ☐ Do not connect
Top 3 gaps:
1.
2.
3.
Remediation owner: ________________
Target date: ________________
```

---

### Step 3 — Map vendor gaps to regulatory obligations

For each gap identified in Step 2, identify which regulatory obligation it violates:

| Gap | EU AI Act | NIST AI RMF | ISO 42001 |
|-----|-----------|-------------|-----------|
| | | | |

---

## Closing Questions

- Which of the 20 checklist items would be hardest to verify contractually for a foundation model provider? What alternative evidence would you accept?
- If a vendor fails Area D (MCP server) but passes all other areas, what conditional approval conditions would you impose?
- An agent in your tenant has an MCP server connection that wasn't in the vendor registry. What is your incident response process?

---

## Track B Complete

You have now built the complete **AI Security Architecture** for your organization:

| Module | Domain | Deliverable |
|--------|--------|-------------|
| 01 — Discover | Visibility | Agent inventory + shadow AI baseline |
| 02 — Govern | Control | Governance model + approval flow + DLP |
| 03 — Secure Access | Identity | CA policies + OAuth audit |
| 04 — Protect Data | Data | DLP for AI + sensitivity labels |
| 05 — Detect & Respond | Detection | KQL strategy + Sentinel integration |
| 06 — Regulatory | Compliance | EU AI Act + NIST AI RMF + ISO 42001 mapping |
| 07 — Vendor Risk | Supply chain | Third-party AI assessment + MCP server audit |

The Gap Assessment Template consolidates findings across all seven domains into the prioritized remediation roadmap your CISO and board need.
