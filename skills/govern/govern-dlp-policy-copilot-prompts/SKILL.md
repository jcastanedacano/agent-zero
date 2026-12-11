---
name: govern-dlp-policy-copilot-prompts
version: "1.0"
pillar: govern
subdomain: ms-purview-ai
description: >-
  Configures Microsoft Purview DLP for Microsoft 365 Copilot interactions: blocks prompts
  that contain sensitive information types, keeps files and emails with chosen sensitivity
  labels out of Copilot responses, and states what Learn documents for Copilot Studio agents.
tags: [govern, purview, dlp, copilot-studio, data-protection, prompt-security]
atlas_techniques: [AML.T0057, AML.T0086]
d3fend_techniques: [D3-CF, D3-FCR]
nist_ai_rmf: [MEASURE-2.10, MANAGE-1.3]
nist_csf: [PR.DS-01, PR.DS-10]
ms_license: [Microsoft Purview, M365 E5 (restriction of files and emails by label, and web search blocking)]
ms_roles: [Compliance Administrator, DLP Compliance Management]
effort_hours: 6
---

## When to use

- Users with access to customer (PII), financial, or strategic data who work with Microsoft 365 Copilot
- Before enabling Copilot and agents in production environments with real data
- Compliance requirement (data regulations in financial/healthcare sectors)

## Known constraint

DLP policies for Copilot are created in the Microsoft Purview portal. Configuration through the portal is the reliable path for these policies.

## What DLP can do for Copilot (Microsoft Learn)

The policy location is **Microsoft Copilot, Copilot Chat, and Copilot Cowork** (this skill called it "Microsoft 365 Copilot and Copilot Chat", the name Learn used in October 2026). It supports these conditions and actions:

| Condition | Action | Effect |
|---|---|---|
| Content contains > Sensitivity labels | Prevent Copilot from processing content | Copilot does not use the file or email in the response; the item can still appear in the citations |
| Content contains > Sensitive information types | Prevent Copilot from processing content > Processing prompts (preview) | Copilot does not answer a prompt that contains the chosen types, and does not use it for searches |
| Content contains > Sensitive information types | Prevent Copilot from processing content > Performing Web Searches | The prompt is not sent to an external web search provider; Copilot answers from internal sources |
| Email is received from > External users (preview) | Prevent Copilot from processing content | External email is left out of grounding, summarization and citation |

Limits that change the design:
- A rule cannot combine the sensitive information type and the sensitivity label conditions: create one rule per condition
- DLP evaluates prompts and the items Copilot would use. It does not evaluate Copilot's response text, so a rule that "alerts on responses with confidential data" does not exist
- For files, the policy is evaluated when the file opens in Word, Excel or PowerPoint; calendar invites are not supported; emails are covered from January 1, 2025
- The DLP page says the tenant must have an E5 license for the label condition (files and emails) and for the "Performing Web Searches" action. The Purview service description, as read in October 2026, says DLP for prompts is available to all Copilot users, so treat Rule 2 as E5-gated until the two pages agree
- Changes to a policy can take up to four hours to reach Copilot, and files uploaded directly into a prompt are not scanned
- For agents built in Copilot Studio, Learn documents one capability: when the knowledge source is SharePoint, a DLP policy scoped to the Microsoft Copilot, Copilot Chat, and Copilot Cowork location can
  stop them from processing content with a chosen sensitivity label. Learn does not document blocking sensitive information types in prompts for Copilot Studio agents

### Where DLP acts in a Copilot interaction

```mermaid
flowchart TB
    U["User prompt in Microsoft 365 Copilot<br/>or Copilot Chat"]
    P["DLP policy for the location<br/>Microsoft Copilot, Copilot Chat, and Copilot Cowork"]
    R1["Rule 1: sensitive information type in the prompt<br/>Action: Processing prompts (preview)"]
    R2["Rule 2: same types, separate rule<br/>Action: Performing Web Searches"]
    R3["Rule 3: sensitivity label on a file or email<br/>Action: Prevent Copilot from processing content"]
    E1["Copilot does not answer the prompt<br/>and does not use it for searches"]
    E2["Prompt is not sent to a web search provider<br/>Copilot answers from internal sources"]
    E3["File or email is not used in the response<br/>it can still appear in the citations"]
    A["Copilot response"]
    G["DLP does not evaluate the response text:<br/>a rule that alerts on responses does not exist"]
    U --> P
    P --> R1
    P --> R2
    P --> R3
    R1 --> E1
    R2 --> E2
    R3 --> E3
    E2 --> A
    E3 --> A
    A --> G
    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class U,P,A blue
    class R1,R2,R3 purple
    class E1,E2,E3 green
    class G orange
```

**How to read it.** Each rule watches one input: the prompt (Rules 1 and 2) or a labeled item Copilot would use (Rule 3), and the green boxes are the effects. DLP evaluates prompts and those items but never the response text, so nothing can alert on what Copilot writes. Rule 3 is a separate rule because a rule cannot combine a sensitive information type with a sensitivity label. For Copilot Studio agents, Learn documents only the label rule on a SharePoint knowledge source.

## Prerequisites

- Microsoft Purview with DLP for Microsoft 365 Copilot available to the tenant
- Sensitivity labels configured in the tenant (for the label rule)
- DLP Compliance Management permissions
- Access to the Microsoft Purview portal (`purview.microsoft.com`)

## Workflow

### Step 1 — Choose the sensitive information types and labels

Review the built-in and custom sensitive information types for your sector and country. Learn's examples are credit card numbers, passport numbers and Social Security numbers.
Decide which sensitivity labels (for example Highly Confidential) Copilot must not process.

### Step 2 — Create the DLP policy for Copilot

```
Microsoft Purview portal → Data loss prevention → Policies → + Create policy
→ Custom → Custom policy
→ Locations: Microsoft Copilot, Copilot Chat, and Copilot Cowork = On
```

**Rule 1 — Block sensitive prompts:**
- Condition: Content contains > Sensitive information types [chosen types]
- Action: Prevent Copilot from processing content > Processing prompts

**Rule 2 — Keep sensitive data out of web search (separate rule):**
- Condition: Content contains > Sensitive information types [chosen types]
- Action: Prevent Copilot from processing content > Performing Web Searches

**Rule 3 — Exclude labeled files and emails (separate rule):**
- Condition: Content contains > Sensitivity labels [Highly Confidential and any others you chose]
- Action: Prevent Copilot from processing content

Microsoft also creates a default policy, **Default DLP policy - Protect sensitive M365 Copilot interactions**, in simulation mode: it only logs matches until you change its mode.

### Step 3 — Simulation mode first

Run the policy in **simulation mode** for 7 days and review the matches in the Microsoft Purview portal (DSPM for AI activity explorer, **AI activities** tab, **DLP rule match** events).
Tune the types and labels to remove false positives.

### Step 4 — Activate enforcement

Switch the policy to **Turn the policy on immediately**. Turn on **Incident reports** and add the security team as recipients (Microsoft's recommendation).

### Step 5 — Add visibility with DSPM for AI

```
Microsoft Purview portal → DSPM for AI (classic) → Recommendations
→ Detect risky interactions in AI apps  (Insider Risk Management policy)
→ Detect unethical behavior in AI apps  (Communication Compliance policy)
```

See `protect-purview-ai-hub-monitoring`.

### Step 6 — Monitor in Sentinel

```kql
// See queries/sentinel-dlp-agents.kql
```

## Verification

- [ ] Sensitive information types and labels chosen
- [ ] Policy in simulation mode returns matches in the activity explorer
- [ ] False positives reviewed and tuned
- [ ] Policy in active enforcement
- [ ] Incident reports go to the security team
- [ ] DSPM for AI recommendations actioned

## Implementation notes

- DLP rule matches for Exchange, SharePoint and OneDrive reach Sentinel through the Microsoft 365 connector (`OfficeActivity`, operations `DLPRuleMatch` and `DlpRuleMatch`), and Purview DLP alerts through
  `SecurityAlert`. The matches that happen during Copilot interactions are in the DSPM for AI activity explorer, and the Copilot audit record lists the resources a policy restricted in `AccessedResources[].PolicyDetails`
- On the validation workspace Queries 1 to 3 returned rows (DLP matches in Exchange, SharePoint and OneDrive, and DLP alerts grouped by policy), and Query 4 returned none: the `PolicyDetails` key exists and is empty
- To validate the policy without real data: use synthetic credit-card-formatted data in a test prompt and confirm Copilot does not answer
- Removed in this version, because Microsoft Learn (Oct 2026) does not support them: the `MicrosoftDataLossPrevention` table (it does not exist in the validation workspace), a "Microsoft Copilot (preview)"
  location, a rule that alerts on the response text, and the Purview AI Hub settings page
